# Roadmap: 4.4 to 5.0

ExpressoTS goes from 4.3 to 5.0 in four releases. The first three change nothing an existing application compiles against; 5.0 is the only breaking release, and it starts only if a benchmark result says the new API is worth it.

## The claim

The claim 5.0 has to earn, and that a [benchmark](Benchmark) tests:

> A wrong ExpressoTS program does not compile, and a failing one tells the agent how to fix it.

"Efficient for an agent" means three numbers, measured on a fixed set of tasks with real agents and scored by compiling and running tests, never by a model's opinion: how often the task's hidden checks pass, the tokens spent until they pass, and the turns taken until they pass.

Research outside this project points the same way: agents spend far more tokens in languages they know less well, mostly by thrashing against an unfamiliar compiler, and compressed syntax saves tokens only with a translation layer back to normal code. So the lever is not less abstraction or new syntax. It is familiar shapes, one declaration per fact, and failures that explain themselves.

## The releases

| Release | Theme | What users write | Status |
| --- | --- | --- | --- |
| 4.4.0 | Agent-ready v4 | Unchanged | Released 3 Dec 2026; 4.4.1 on 4 Dec |
| 4.5.0 | Fetch-native runtime | Unchanged; a new, optional package | Released 4 Dec 2026 |
| 4.6.0 | v5 preview | Unchanged; the new API is opt-in | Planned |
| 5.0.0 | The default flips | The new API by default; the v4 style from a compatibility package | Planned |

## 4.4.0: agent-ready v4, released

Eighteen changes that make a failure say what to change, with no change to the syntax an application uses ([release notes](https://doc.expresso-ts.com/docs/prologue/release)).

- **Errors that name the fix**, with stable codes from `EXP1001` to `EXP4002` and a documentation page for each.
- **`expressots check`**: whether the application would start, without opening a port. **`expressots inspect`**: routes, providers, middleware and modules, as text or JSON.
- **One error shape**: RFC 9457 problem documents, for application classes and `micro()` alike.
- **Quiet output** when the reader is not a person at a terminal, and JSON logs with `EXPRESSOTS_LOG=json`.
- **Guidance that carries the codes**: templates, generators, `llms.txt` and `AGENTS.md`.
- **One breaking change**: an application serves the controllers its modules list, and only those (`EXP4002`).

Measured: a coding agent solved the same tasks on 4.4.0 in half the model turns and a third of the tokens it needed on 4.3.1 (see [Benchmark](Benchmark)).

## 4.5.0: fetch-native runtime, released

`micro()` reached Cloudflare Workers and AWS Lambda through an imitation of Node's request and response, which cost a Worker about 200 KiB and the `nodejs_compat` flag, made streaming impossible, and caused a series of bugs. 4.5.0 adds the runtime proposed in [#947](https://github.com/expressots/expressots/issues/947), next to it:

- **[`@expressots/micro`](https://doc.expresso-ts.com/docs/guides/micro-runtime)**: handlers take the Fetch `Request` and return the response, so one application runs on Node and Workers, where it is tested, and on any runtime with the Fetch API. A Worker is about 6 KiB gzipped and needs no `nodejs_compat`. Errors are problem documents with the framework's codes, and the route table is available as data.
- **New Workers start on it**: `expressots new --target cloudflare` generates a Worker on `@expressots/micro`.
- **Production errors on Workers and Lambda**: neither runtime sets `NODE_ENV`, so a deployed application answered errors as in development. An unset `NODE_ENV` now means production there.

`micro()` and the serverless adapters in `@expressots/adapter-express` are unchanged; the Express-based path to Workers and Lambda retires in 5.0. Carried forward from 4.5.0's plan: `inspect` reading `@expressots/micro` applications through their route table, the Fastify adapter designed on the same routing core ([#940](https://github.com/expressots/expressots/issues/940)), and micro tasks in the benchmark.

## 4.6.0: v5 preview, planned

The v5 API under an opt-in entry point (working name `@expressots/core/next`), built on the 4.5.0 runtime. Applications written in the v4 style are untouched.

```ts
export const createUser = route.post("/users", {
  body: z.object({ email: z.email(), name: z.string() }),
  handler: ({ body, deps }) => deps.users.create(body),
});

export const app = createApp({
  prefix: "/api",
  routes: [createUser],
  deps: { users },
});
```

- **Routes are values**: a method, a path, schemas and a handler whose argument types come from the schemas. Schemas go through the existing validation registry, so zod, yup and class-validator keep working.
- **The application is a value**: what is mounted is what was passed, and two applications in one process share nothing.
- **Explicit dependencies**: typed values passed in, with start and stop hooks. A missing dependency is a compile error.
- **Derived artefacts**: OpenAPI, a typed test client and `inspect` output come from the route values.
- **A bridge**: `fromControllers([...])` mounts v4 controllers inside a v5 application, so an application moves one route at a time.
- **Toolchain and size**: an ESM preview template with no decorators that runs under Node's own type stripping, and subpath entry points for the parts of core that 5.0 splits off.

**The gate.** The threshold is fixed before the run. On the benchmark, with documentation access, the preview must match or beat 4.4 on pass rate and use at least 15% fewer tokens to green (the 15% is a proposed bar). If it does not, the API is revised and 4.6.x runs again; 5.0 does not start until it passes. Before that the benchmark needs tasks agents can fail and comparisons against other frameworks: so far every agent run has passed, so it separates versions by effort only.

## 5.0.0: the default flips, planned

- The 4.6 API becomes the main entry of `@expressots/core`.
- Classes, decorators, the container and `AppExpress` move to `@expressots/compat`, which runs v4 applications through the bridge and is supported for all of 5.x.
- Every removed name stays as a compile-time error that names its replacement, and `expressots upgrade` rewrites imports and reports what it could not change.
- The logger, the in-memory database, the render engines, the service mesh and the queue consumer become separate packages.
- Templates and generators write the new style; `--compat` keeps the v4 style.
- The Express-based path to Workers and Lambda is replaced by `@expressots/micro`.
- The launch is the benchmark: method, tasks, raw runs and the comparison with other frameworks, published with the harness.

## Decisions

| | Decision | State |
| --- | --- | --- |
| D1 | What v5 is: functional-first, or decorator-first as [#944](https://github.com/expressots/expressots/issues/944) proposes | **Open**, needed before 4.6.0. Recommendation: functional-first, with #944 rescoped to the compatibility package |
| D2 | The fetch-native runtime ([#947](https://github.com/expressots/expressots/issues/947)) as a 4.x minor | **Decided**: approved; shipped in 4.5.0 |
| D3 | The answer to an error when no error handler is registered | **Decided**: a problem document outside production since 4.4; production changes in 5.0 |
| D4 | The benchmark: public or private | **Decided**: public, in [expressots/benchmark](https://github.com/expressots/benchmark), scored only by compiling and tests |
| D5 | Publishing the MCP server | **Decided for now**: not published until the benchmark shows it saves an agent work |
| D6 | Where the CLI's DevOps generators go | **Open**. Recommendation: an optional `@expressots/cli-devops` plugin in 5.0 |
| D7 | The order against the open backlog | **Open**. Recommendation: Fastify waits for the routing core; provider packages proceed |
| D8 | Support for 4.x after 5.0 | **Open**. Recommendation: security and critical fixes for twelve months, stated at launch |

## Principles

Seven rules decide every item in the plan. They describe where the framework is going, not v4 as it is.

1. **One declaration per fact.** A route is a schema and a handler; types, validation, OpenAPI and test fixtures derive from it.
2. **The application is a value.** What is mounted is what was passed. No process-wide registries.
3. **Standard TypeScript only.** Nothing in core depends on legacy decorators or `reflect-metadata`, so every toolchain runs the same program the same way.
4. **Errors are an API.** One shape, stable codes, and a stated fix.
5. **Inform, do not generate.** Tooling tells an agent what the running application is; the agent writes the code.
6. **A small core.** Every export is one more thing a model must choose among.
7. **Stay guessable.** Prefer shapes models already know, and leave a pointer behind every removed name.

Out of scope: a new language or token-compressed syntax, removing dependency injection as a concept, model calls inside the framework, and code-generation tools for agents.
