# Architecture Testing

Architecture rules as ordinary `bun test` files, from the `@asenajs/asena/arch` subpath (`@asenajs/asena` 0.13.2+). `loadArchProject()` builds a model of the application — components, their `@Inject` / `@Strategy` / middleware / import dependencies, HTTP routes, source files, methods — and rules written against that model fail the test with the offending file and line. Package rule packs ship from each package's own `/arch` subpath. Bun only (it uses `Bun.Glob` and imports TypeScript directly); it does not need `bun:test`, but the test runner is where it belongs.

## Contents

- Minimal test
- loadArchProject options
- How the model is built (pitfalls)
- Presets
- Selections
- Assertions
- Rule modifiers
- Layered, onion, diagram and module rules
- Custom rules: app.rule
- Package rule packs
- Exports and graph output
- Checklist

## Minimal test

```typescript
// test/architecture.test.ts
import { test } from 'bun:test';
import { loadArchProject, presets } from '@asenajs/asena/arch';

const app = await loadArchProject();

test('architecture', () => {
  app.verify([
    ...presets.recommended(app),
    app
      .layered({
        layers: {
          web: app.entrypoints(),
          service: app.services().except(app.repositories()),
          data: app.repositories(),
        },
        access: { web: ['service'], service: ['data'] },
      })
      .allowEmpty(),
  ]);
});
```

- `loadArchProject()` is **async**; load once per file (top-level `await` or `beforeAll`), then build rules from the returned `app`.
- `app.verify(rules)` evaluates every rule and throws one `ArchRuleError` listing all failures (rule description, `because` reason, `file:line`, message, help). `rule.verify()` does the same for a single rule; `rule.check()` returns the violations (`readonly ArchViolation[]`) without throwing.
- With no options it reads `sourceFolder` and `rootFile` from `asena-config.ts` in `process.cwd()` — run `bun test` from the project root, or pass `root`.
- Rules are immutable values: every modifier (`because`, `allowEmpty`, …) returns a new rule.

## loadArchProject options

`loadArchProject(options?: ArchProjectOptions): Promise<ArchProject>`. An unknown option key fails the load.

| Option | Default | Meaning |
|---|---|---|
| `root` | `process.cwd()` | Project root; every path in the model and every glob is relative to it |
| `sourceFolder` | `sourceFolder` from `<root>/asena-config.ts` | Folder scanned for components |
| `rootFile` | `rootFile` from `<root>/asena-config.ts` | Entry file — **read as text, never imported** |
| `exclude` | `['**/*.test.*', '**/*.spec.*', '**/*.d.ts']` | Globs (relative to `root`) not scanned. Passing `exclude` **replaces** the defaults — repeat them |
| `include` | — | Package component classes the entry registers (`AsenaServerFactory.create({ imports })`); each must carry a component decorator |
| `components` | — | Explicit class list; when given, **no files are scanned** (no file model, no imports) |
| `tags` | — | Custom tags: `{ [tag]: { path?: glob, name?: glob \| RegExp, extends?: Class, metadata?: symbol } }`; all given keys must match |
| `importTimeout` | `10000` | Milliseconds allowed per file import |
| `ignoreEntryComponents` | `false` | `true` stops the load from failing on components declared in the entry file (they stay out of the model) |
| `baselineDir` | `'arch-baseline'` | Folder (relative to `root`) for `freeze()` baselines |

```typescript
import { authComponents } from '@asenajs/asena-auth';
import { loadArchProject } from '@asenajs/asena/arch';

const app = await loadArchProject({
  exclude: ['**/*.test.*', '**/*.spec.*', '**/*.d.ts', 'src/scripts/**'],
  include: [...authComponents], // the same list the entry passes to imports
  tags: { billing: { path: 'src/billing/**' } },
});

app.components().tagged('billing');
```

## How the model is built (pitfalls)

Every load problem is collected and thrown together as an `ArchLoadError` (`issues: { file, line?, message }[]`), so the test file fails before any rule runs.

- **The entry file is read, not imported.** Importing it would start the server. Its imports are parsed for the file graph, but nothing in it is evaluated — a component declared in the entry file fails the load (`Move it to its own module or set ignoreEntryComponents: true`).
- **Every other scanned file IS imported** — top-level code runs. A `process.exit()` during import is caught and reported; a file that takes longer than `importTimeout` fails the load.
- **A scanned file must not import the entry at runtime.** That would start the application, so the load fails with `imports the entry file …`. Move the shared value (a config object, the logger) into its own module.
- **Package components are not scanned.** Whatever the entry hands to `imports` (`authComponents`, a `@Redis` service from a shared package) is invisible until listed in `include` — otherwise `resolveInjections` reports every `@Inject` that targets it, and package rules that look for it (a provider, a `@RedisCache` class) see nothing. A component registered only by the entry belongs in `include`.
- **An empty selection fails the rule** (`matched no items (call .allowEmpty() if an empty selection is expected)`). Call `.allowEmpty()` for optional features — no WebSockets, no repositories yet. It covers the subject selection, a `dependOn` / `beDeclaredIn` target, and empty layers. All presets and package rules already call it.
- A class carrying a core decorator but no runtime metadata fails the load — check `experimentalDecorators` / `emitDecoratorMetadata` and duplicate `@asenajs/asena` copies.
- Two components with the same registered name fail the load (Asena refuses to boot with that too).
- `tagged('x')` throws for a tag that is neither built in nor defined in `tags`.

## Presets

`presets.recommended(app)` and `presets.strict(app)` return `ArchRule[]` — spread them into `app.verify([...])`.

| Preset | Rules |
|---|---|
| `recommended` | entrypoints do not depend on repositories; no DI cycles; every `@Inject` resolves; every component is exported; routes are unique; no project file constructs a component with `new` |
| `strict` | everything in `recommended`, plus: `POST`/`PUT`/`PATCH` routes validate their body; `process.env` / `Bun.env` only in `@Config` files and the entry; no `console`; no file import cycles; every injected field is used |

## Selections

| From `app` | Selects |
|---|---|
| `components()` | Every discovered component |
| `controllers()`, `services()`, `middlewares()`, `websockets()`, `schedules()`, `eventServices()`, `messageControllers()`, `frontendControllers()`, `exceptionHandlers()`, `configs()` | Components by kind |
| `repositories()` | Components extending drizzle's `BaseRepository` — they are also `services()` |
| `validators()` | `@Middleware({ validator: true })` classes |
| `entrypoints()` | Controllers, frontend controllers, WebSockets, message controllers, schedules, event services |
| `routes()` | HTTP routes |
| `files()` | Scanned source files plus the entry file |
| `methods()` | Prototype methods of components |

Built-in tags (for `tagged()`): the kinds (`'controller'`, `'service'`, `'middleware'`, `'websocket'`, `'config'`, `'schedule'`, `'event'`, `'post-processor'`, `'message-controller'`, `'frontend-controller'`, `'exception-handler'`, `'component'`) plus `'entrypoint'`, `'validator'`, `'repository'`.

Filters (each returns a new selection):

| Selection | Filters |
|---|---|
| every selection | `that(description, predicate)`, `and(other)`, `or(other)`, `except(other)`, `toArray()` |
| components | `inFolder(glob)`, `named(glob \| RegExp)`, `tagged(tag)`, `extending(Base)`, `implementing(key)`, `withMetadata(key)` |
| routes | `method(...verbs)` (case-insensitive), `path(glob)`, `of(componentSelection)` |
| files | `inFolder(glob)`, `named(pattern)` (filename, or path when it contains `/`) |
| methods | `of(componentSelection)`, `named(glob \| RegExp)`, `withMetadata(key)` |

`inFolder('src/controllers')` without wildcards matches the folder and everything under it; `inFolder('src/domain/**')` is a glob. String name patterns are globs; a `RegExp` is searched.

## Assertions

`selection.should()` / `selection.shouldNot()` then one assertion → an `ArchRule`.

| Selection | `should()` | `shouldNot()` |
|---|---|---|
| components | `dependOn(target, { via?, transitive? })`, `onlyDependOn(target)`, `onlyBeDependedOnBy(allowed)`, `beDependedOn()`, `importPackage(glob)`, `beFreeOfCycles()`, `resolveInjections()`, `beExported()`, `useEveryInjection()`, `haveNameMatching(p)`, `resideIn(glob)`, `haveScope('singleton' \| 'prototype')`, `extend(Base)`, `implement(key)`, `haveAtMostDependencies(max)`, `satisfy(description, predicate)` | `dependOn(target, opts?)`, `beDependedOn()`, `importPackage(glob)`, `beExported()`, `haveNameMatching(p)`, `resideIn(glob)`, `haveScope(s)`, `extend(Base)`, `implement(key)`, `satisfy(d, p)` |
| routes | `haveMiddleware(ClassOrName)`, `beProtected()`, `declareAccess()`, `validateBody()`, `beUnique()`, `havePathMatching(p)`, `satisfy(d, p)` | `haveMiddleware(m)`, `beProtected()`, `declareAccess()`, `validateBody()`, `havePathMatching(p)`, `satisfy(d, p)` |
| files | `dependOn(files)`, `onlyDependOn(files)`, `importPackage(glob)`, `beFreeOfCycles()`, `reference(name)`, `constructComponents()`, `haveAtMostLines(max)`, `satisfy(d, p)` | `dependOn(files)`, `importPackage(glob)`, `reference(name)`, `constructComponents()`, `satisfy(d, p)` |
| methods | `beDeclaredIn(components)`, `haveNameMatching(p)`, `satisfy(d, p)` | `beDeclaredIn(components)`, `haveNameMatching(p)`, `satisfy(d, p)` |

- `dependOn` `via` restricts the dependency kind: `'inject' | 'strategy' | 'middleware' | 'import'` (or an array); `transitive: true` follows chains.
- `onlyDependOn` ignores packages; use `importPackage` for those.
- `reference(name)` matches a token sequence (`'process.env'`, `'console'`) outside comments and strings.
- `beProtected` / `declareAccess` read the `@Protected` / `@Public` / `@Roles` marks — the marks, not whether an auth guard is installed.

```typescript
const rules = [
  app.controllers().shouldNot().dependOn(app.repositories()).because('controllers stay thin').allowEmpty(),
  app.services().except(app.repositories()).should().haveNameMatching('*Service').allowEmpty(),
  app.files().inFolder('src/domain').shouldNot().importPackage('@asenajs/*').allowEmpty(),
  app.routes().path('/admin/**').should().beProtected().allowEmpty(),
];

app.verify(rules);
```

## Rule modifiers

| Modifier | Effect |
|---|---|
| `.because(reason)` | Rationale printed with the failure |
| `.as(description)` | Replaces the rule's display description |
| `.ignoring(subject, reason)` | Suppresses violations whose subject matches; **an entry that matches nothing fails the rule** (stale exception) |
| `.allowEmpty()` | An empty subject, target or layer passes instead of failing |
| `.freeze(id)` | Accepts the violations recorded in `<root>/<baselineDir>/<id>.json`; only new ones fail |

`ignoring` subjects: a component's registered name (`'LegacyController'`), a route as `'GET /users/:id (UserController.getUser)'`, a file path (`'src/legacy/old.ts'`), a method as `'UserService.save'` (`rule.check()` returns each violation's `subject`; `@Post('/')` under `@Controller('/users')` is `POST /users/`). A string containing `*`, `?` or `{` is a glob, otherwise it must match exactly; a `RegExp` is searched.

```typescript
app.files()
  .shouldNot()
  .reference('console')
  .ignoring('src/scripts/**', 'one-off CLI scripts print to stdout')
  .freeze('no-console')
  .verify();
```

Add an `ignoring` entry only for a violation the project actually has — here, files under `src/scripts/` that use `console`. An entry that matches nothing fails the rule (`unmatched ignoring(...) entry`), so a speculative or copied exception breaks the test; remove the entry once its violation is gone.

`freeze(id)` — for adopting a rule in a codebase that already breaks it. `id` must match `/^[a-z0-9-]+$/`.

- Create or extend the baseline: `ASENA_ARCH_UPDATE_BASELINE=1 bun test test/architecture.test.ts`, then commit `arch-baseline/<id>.json`.
- A missing baseline fails (even with zero violations); a violation not in the baseline fails with an update hint.
- Fixed violations shrink the file automatically on a local run. With `CI` set nothing is ever written: a baseline holding resolved entries fails as stale.
- The baseline stores line-independent keys, so moving code does not break it.

## Layered, onion, diagram and module rules

```typescript
app.layered({
  layers: {
    web: app.entrypoints(),
    service: app.services().except(app.repositories()),
    data: app.repositories(),
  },
  access: { web: ['service'], service: ['data'] },
  exhaustive: false,
}).allowEmpty().verify();
```

- `access` lists the layers each layer may reach; access within a layer is always allowed; a layer missing from `access` may reach no other layer.
- Components outside every layer are unconstrained unless `exhaustive: true`, which reports them (`does not belong to any layer`).
- A component in two layers throws when the rule is built — hence `services().except(repositories())`, since repositories are services. Layers are all component selections or all file selections, never mixed.
- An empty layer fails unless `.allowEmpty()`.

```typescript
const onion = app.onion({
  domain: app.files().inFolder('src/domain/**'),
  application: app.files().inFolder('src/application/**'),
  adapters: {
    web: app.files().inFolder('src/adapters/web/**'),
    persistence: app.files().inFolder('src/adapters/persistence/**'),
  },
});

const diagram = app.adhereToDiagram(
  'flowchart LR\n  Web --> Service\n  Service --> Data',
  {
    Web: app.controllers(),
    Service: app.services().except(app.repositories()),
    Data: app.repositories(),
  },
).allowEmpty();

const modules = app.modules('src/modules/*', {
  publicApi: ['index.ts'],
  allow: { orders: ['catalog'] },
});

app.verify([onion, diagram, ...modules.rules()]);
```

- An empty layer, ring or diagram node fails unless the rule gets `.allowEmpty()` — keep it on any layer built from an optional feature (`app.repositories()` in a project without Drizzle). `modules()` rules fail when the glob matches no folder.
- `onion`: domain depends on nothing outer, application only on domain, adapters not on each other; `exhaustive` as in `layered`.
- `adhereToDiagram`: only the Mermaid edges drawn are allowed; an unparsable line throws.
- `modules(glob, { publicApi?, allow? })` treats each matching folder as a module: `beFreeOfCycles()`, `onlyUsePublicApi()` (cross-module imports and injections hit only `publicApi`, default `['index.ts']`), `onlyUseAllowed()` (the `allow` map), `beIndependent()`; `rules()` returns the first two plus `onlyUseAllowed()` when `allow` is set. `metrics()` gives afferent / efferent / instability per module; `toMermaid()` draws the module graph.

## Custom rules: app.rule

For a condition no built-in assertion covers. `app.rule(description, selection, check)` runs `check` once per subject; return `null`/`undefined` when the subject is fine, or one finding / an array of findings. The check must be synchronous.

```typescript
import type { ArchComponent } from '@asenajs/asena/arch';

const routeCount = (controller: ArchComponent) =>
  app.routes().toArray().filter((route) => route.controller === controller).length;

app
  .rule('controllers declare at most 10 routes', app.controllers(), (controller) => {
    const count = routeCount(controller);

    return count <= 10
      ? null
      : { message: `${controller.name} declares ${count} routes; split it`, key: 'too-many-routes' };
  })
  .because('a large controller hides several resources')
  .allowEmpty()
  .verify();
```

`ArchFinding`: `{ message, file?, line?, key?, help? }`. `file` / `line` default to the subject's location. `key` identifies the finding inside a frozen baseline and defaults to `message` — set it whenever the message contains a count, a line number or other text that changes. The result is an ordinary `ArchRule`: `because`, `ignoring`, `allowEmpty`, `freeze` all apply, and an empty selection fails unless `.allowEmpty()`.

Subjects carry what a rule needs: `ArchComponent` (`name`, `className`, `Class`, `kind`, `tags`, `scope`, `interfaces`, `file`, `line`, `exported`, `external`, `dependencies`, `metadata(key)`), `ArchRoute` (`controller`, `handler`, `httpMethod`, `path`, `middlewares`, `validator`, `contract`, `hasBodySchema`, `guard`, `line`), `ArchFile` (`path`, `lines`, `imports`, `components`), `ArchMethod` (`component`, `name`, `line`, `metadata(key)`). Import the types from `@asenajs/asena/arch`.

## Package rule packs

Each pack is a `/arch` subpath of its package and needs `@asenajs/asena` >= 0.13.2 (the core `/arch` subpath) even where the package's peer range accepts older cores. Every rule is a function `(app) => ArchRule`; each pack's `recommended(app)` returns its default set.

| Package (version) | Import | `recommended` | Opt-in (NOT in `recommended`) |
|---|---|---|---|
| `@asenajs/asena-drizzle` 4.2.0 | `drizzleRules` from `@asenajs/asena-drizzle/arch` | `transactionsOnlyInServices`, `repositoriesOnlyInjectedIntoServices`, `noDrizzleOrmInWebComponents` | — |
| `@asenajs/asena-redis` 4.2.0 | `redisRules` from `@asenajs/asena-redis/arch` | `noCacheableWithCachePut`, `redisCacheDeclared`, `singleRedisCache`, `cacheServiceResolves`, `cachedComponentsOutsidePostProcessors` | `noCachedRouteHandlers` — no `@Cacheable` / `@CachePut` on route handlers; adopt it when handlers answer with `context.send()` |
| `@asenajs/asena-auth` 1.1.0 | `authRules` from `@asenajs/asena-auth/arch` | `guardMarksOnlyOnControllers`, `protectedRoutesHaveProvider` | `routesDeclareAccess` — every route carries `@Protected`, `@Roles` or `@Public` (there is no protected-by-default mode) |
| `@asenajs/asena-openapi` 3.3.0 | `openApiRules` from `@asenajs/asena-openapi/arch` | `hiddenOnlyOnControllers`, `hiddenOnlyOnRouteHandlers` | `documentedRoutesDeclareInput` — every published `POST`/`PUT`/`PATCH` route has a contract or validator |
| `@asenajs/asena-kafka` 4.1.0 | `kafkaRules` from `@asenajs/asena-kafka/arch` | `kafkaServicesInjectedOnlyIntoServices` | — |

```typescript
import { test } from 'bun:test';
import { loadArchProject, presets } from '@asenajs/asena/arch';
import { drizzleRules } from '@asenajs/asena-drizzle/arch';
import { redisRules } from '@asenajs/asena-redis/arch';
import { authRules, routesDeclareAccess } from '@asenajs/asena-auth/arch';
import { openApiRules, documentedRoutesDeclareInput } from '@asenajs/asena-openapi/arch';

const app = await loadArchProject();

test('architecture', () => {
  app.verify([
    ...presets.recommended(app),
    ...drizzleRules.recommended(app),
    ...redisRules.recommended(app),
    ...authRules.recommended(app),
    routesDeclareAccess(app),
    ...openApiRules.recommended(app),
    documentedRoutesDeclareInput(app),
  ]);
});
```

Only when your project has that exact finding — say a `POST /auth/logout` route that takes no input and is reported by `documentedRoutesDeclareInput` — replace the `documentedRoutesDeclareInput(app)` entry in the array with the rule carrying the exception (rules are immutable: `ignoring` returns a new rule, so a standalone statement changes nothing):

```typescript
app.verify([
  ...openApiRules.recommended(app),
  documentedRoutesDeclareInput(app).ignoring(/^POST \/auth\/logout /, 'takes no input'),
]);
```

An `ignoring` entry that matches no violation fails the rule (`unmatched ignoring(...) entry`), so never copy one into a project that does not produce that violation.

- Every package rule already calls `.allowEmpty()`: an app that does not use the feature passes.
- Rules that look for package components (`protectedRoutesHaveProvider`, `redisCacheDeclared`, `cacheServiceResolves`) see only the model — a provider, `@RedisCache` class or `@Redis` service registered by the entry file belongs in `include`.
- Import each rule from the `/arch` subpath; drizzle, redis, openapi and kafka publish an `exports` map (`.`, `./arch`, `./package.json`), so a deep import into `dist/...` does not resolve.

## Exports and graph output

`app.toMermaid()` (Mermaid flowchart of the component graph), `app.toDot()` (Graphviz), `app.toJSON()` (deterministic `ArchProjectJSON` of components and routes) — useful for snapshots or docs, not needed for rules.

## Checklist

1. `bun test` file outside the scanned set (`test/`, or any `*.test.ts` — excluded by default).
2. `await loadArchProject()` from the project root, `include` for every package component the entry registers.
3. Entry file stays component-free, and no scanned file imports it.
4. Start from `presets.recommended(app)` plus the packs of the packages in use; add opt-in rules deliberately.
5. `.allowEmpty()` on hand-written rules over optional features; `.because()` on every hand-written rule.
6. Existing violations: `.freeze(id)` and commit the baseline, or `.ignoring(subject, reason)` for deliberate exceptions — never loosen the rule itself.
