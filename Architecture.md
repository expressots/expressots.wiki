# Architecture

How ExpressoTS is built, as of 4.5. The [documentation](https://doc.expresso-ts.com) explains how to use each part; this page explains how the parts fit.

## Packages

Everything lives in one repository, [expressots/expressots](https://github.com/expressots/expressots), a pnpm workspace built with Turborepo. The first seven packages below share one version and are released together.

| Package | What it is |
| --- | --- |
| `@expressots/core` | The framework core: the dependency injection container, providers, modules, the application lifecycle, the error model (problem documents and codes), the validation registry (class-validator, zod, yup), the logger, and the test helpers in `@expressots/core/testing`. It ships `llms.txt`, the guidance an agent reads |
| `@expressots/adapter-express` | ExpressoTS on Express: the application class `AppExpress`, controllers and their decorators, the middleware service, the functional `micro()` API, and the serverless adapters `cloudflareAdapter`, `awsLambdaAdapter` and `vercelAdapter` |
| `@expressots/micro` | The fetch-native runtime, new in 4.5: a router whose handlers take the Fetch `Request` and return the response. It imports nothing from Node outside `@expressots/micro/node`; `@expressots/micro/cloudflare` has typed Worker bindings |
| `@expressots/shared` | Types and configuration shared by the packages, such as `ExpressoConfig` |
| `@expressots/cli` | `expressots` (and `ex`): `new`, `generate`, `dev`, `build`, `prod`, `check`, `inspect`, `llms`, `openapi`, the provider commands, the DevOps generators, and `studio` |
| `@expressots/studio` | ExpressoTS Studio, a local UI for a running application |
| `@expressots/studio-agent` | The part of Studio that runs inside the application in development |

Also in the repository: `@expressots/boost-ts`, standalone TypeScript utilities with their own version; `@expressots/mcp-server`, an MCP server for AI tools that is not published (see decision D5 in the [Roadmap](Roadmap#decisions)); the four project templates; and fifteen example applications.

## Three ways to write an application

| | Application class | `micro()` | `@expressots/micro` |
| --- | --- | --- | --- |
| Package | `@expressots/adapter-express` | `@expressots/adapter-express` | `@expressots/micro` |
| Style | Classes: controllers, providers, modules, decorators, dependency injection | One file of functions, `app.get(path, (req, res) => ...)` | One file of functions, `app.get(path, (request, ctx) => ...)` |
| Request and response | Express's | Express's | The Fetch API's `Request` and `Response` |
| Runs on | Node | Node; Workers and Lambda through an adapter that imitates Node's request | Node and Cloudflare Workers, where its suite runs; any runtime with the Fetch API, such as Vercel Edge, Deno and Bun |
| Express middleware, Studio, `check`, `inspect` | Yes | Yes | No |
| Template | `application`, `application-with-events` | `micro` | `micro --target cloudflare` |

An application class suits an application with many routes and services. `micro()` suits a small service on Node. `@expressots/micro` suits code that has to run on an edge runtime, or anywhere without Node; it is the base of the v5 API planned for 4.6 (see the [Roadmap](Roadmap)).

### How an application class answers a request

1. Express receives the request and runs the middleware set up in `configureServices()`.
2. The router matches a route of a controller that a module given to `configContainer()` lists. Only those controllers are served; a loaded controller in no module stops the start with `EXP4002`.
3. A container scope and a controller instance are made for the request, and the controller's dependencies are resolved.
4. The parameters are read and converted with the types the method declares, and a body named in `@validatedBody(schema)` is validated.
5. The handler runs. What it returns is sent: a GET answers 200, a POST 201, and a PUT, PATCH or DELETE 204 unless the route declares another status with `@Http(code)` (a value returned with a 204 is not sent).
6. An error is answered by the error handler: a problem document, as described below.

Step 3 is most of what keeps the controller path behind Express and NestJS in the [HTTP comparison](Benchmark#http-comparison-2026); changing it belongs to the v5 API.

## Errors

**One shape.** Errors are answered with an RFC 9457 problem document (`application/problem+json`): `type`, `title`, `status`, `detail`, `instance`, and `errorCode` for a framework error. An application class gets it with `this.Middleware.setErrorHandler({ problemJson: true })`, a `micro()` application with `app.setErrorHandler({ problemJson: true })`, and `@expressots/micro` by default.

**Codes.** Framework errors and development warnings end with a code, and each code has a [page](https://doc.expresso-ts.com/docs/errors) that says what to change:

| Range | Area | Codes today |
| --- | --- | --- |
| `EXP1xxx` | Dependency injection | `EXP1001` nothing provides a dependency, `EXP1002` a parameter has no `@inject` |
| `EXP2xxx` | HTTP and routing | `EXP2001` a body was not parsed, `EXP2002` an uncaught error, `EXP2003` no route matches, `EXP2004` an unaccepted content type |
| `EXP3xxx` | Validation | `EXP3001` to `EXP3004`: a type the runtime cannot see, a missing validation package, a broken rule, an unusable schema |
| `EXP4xxx` | Configuration and start | `EXP4001` the port is in use, `EXP4002` a controller no module lists |

**What an error tells.** In production a problem document for an unexpected error says "An unexpected error occurred."; elsewhere it carries the error's message, and a 404 lists the closest routes. Production is `NODE_ENV=production`. When `NODE_ENV` is not set, it is development, except on Cloudflare Workers and AWS Lambda, which do not set it: there it is production (`isProductionEnvironment()` in core, since 4.5). `@expressots/micro` follows the same rule on Workers.

## Tools for agents and CI

| Tool | What it does |
| --- | --- |
| `expressots check` | Starts the application up to the point of listening and exits 0 or 1, with `--json` for the result. No port is opened. For CI and for an agent's edit loop |
| `expressots inspect` | Routes, controllers, providers, middleware, modules and dependencies, read from source, as text or JSON. Reads `micro()` applications too |
| `expressots llms` | Prints the guidance of the installed framework version: `llms.txt` from `@expressots/core`, with the error codes and the common mistakes |
| `AGENTS.md` | Ships with every template; the first file a coding agent reads in a new project |
| `EXPRESSOTS_LOG=json` | One JSON object per log line, in any environment |
| Development warnings | A body that was not parsed, a body type the runtime cannot see, a missing validation package. Once each, never in production; `EXPRESSOTS_DEV_WARNINGS=off` silences them |
| `expressots openapi` | An OpenAPI 3.1 document from the project's routes |

## Studio

`expressots studio` opens ExpressoTS Studio, a local UI for a running application: its routes, the requests it answered, its logs and traces. The data comes from `@expressots/studio-agent`, which an application starts in development when the package is installed, and never in production. Studio does not run on Workers.

## Repositories

| Repository | What it holds |
| --- | --- |
| [expressots/expressots](https://github.com/expressots/expressots) | The framework, the templates (source of truth), the examples, this wiki |
| [expressots/templates](https://github.com/expressots/templates) | A copy of the templates, synced and tagged by each release. `expressots new` downloads the tag of its own version, so CLI 4.5.0 scaffolds from templates `v4.5.0` |
| [expressots/expresso-site-doc](https://github.com/expressots/expresso-site-doc) | The documentation site, [doc.expresso-ts.com](https://doc.expresso-ts.com) |
| [expressots/benchmark](https://github.com/expressots/benchmark) | The agent benchmark and the HTTP comparison (see [Benchmark](Benchmark)) |
