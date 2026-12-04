# ExpressoTS wiki

ExpressoTS is a TypeScript framework for building server-side applications, and it is being shaped into the framework coding agents work with best: errors that say what to change, an application an agent can check and inspect without starting it, and measurements that show whether a release helped.

This wiki holds what the [documentation](https://doc.expresso-ts.com) does not: where the project is going, how it is built, how it is released, and how it measures itself. To learn to use the framework, start with the documentation.

**Latest release: 4.5.0** (4 December 2026). It adds [`@expressots/micro`](https://doc.expresso-ts.com/docs/guides/micro-runtime), a runtime built on the Fetch API: tested on Node and Cloudflare Workers, and written for any runtime that has the Fetch API, such as Vercel Edge, Deno and Bun. See the [release notes](https://doc.expresso-ts.com/docs/prologue/release).

## Pages

| Page | What it covers |
| --- | --- |
| [Roadmap](Roadmap) | 4.4 to 5.0: what each release is for, what has shipped, the decisions still open, and the benchmark gate before 5.0 |
| [Architecture](Architecture) | The packages and how they fit, the three ways to write an application, errors and their codes, the tools for agents and CI, Studio |
| [Benchmark](Benchmark) | How a coding agent fares on each release, and how fast ExpressoTS answers requests next to Fastify, Express and NestJS |
| [Release process](Release-process) | Changesets, the checks a change must pass, what `pnpm release` does, and what happens after a release |

The same list is in the sidebar of every page and in the [Table of Contents](Table-of-Contents).

## Elsewhere

| Where | What |
| --- | --- |
| [doc.expresso-ts.com](https://doc.expresso-ts.com) | The documentation: guides, the CLI, error codes, upgrade notes |
| [expressots/expressots](https://github.com/expressots/expressots) | The framework: every package, the templates, the examples |
| [expressots/benchmark](https://github.com/expressots/benchmark) | The agent benchmark and the HTTP comparison, with every recorded run |
| [expressots/expresso-site-doc](https://github.com/expressots/expresso-site-doc) | The documentation's source |
| [expressots/templates](https://github.com/expressots/templates) | The project templates `expressots new` downloads, tagged per release |
| [Issues](https://github.com/expressots/expressots/issues) and [Discussions](https://github.com/expressots/expressots/discussions) | Bugs, proposals and questions |

To contribute, read [CONTRIBUTING.md](https://github.com/expressots/expressots/blob/main/CONTRIBUTING.md) and the [Release process](Release-process) page.
