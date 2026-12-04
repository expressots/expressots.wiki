# Release process

How a change reaches a release, and how a release reaches npm and the documentation.

## Versions

`@expressots/core`, `@expressots/shared`, `@expressots/adapter-express`, `@expressots/micro`, `@expressots/cli`, `@expressots/studio` and `@expressots/studio-agent` form one version group: every release publishes all of them at the same version. `@expressots/boost-ts` has its own version, and `@expressots/mcp-server` is not published.

Versions follow semantic versioning. A minor release adds and does not remove or change a signature; when it changes a default behaviour, the upgrade notes say so first. The only breaking release planned is 5.0 (see the [Roadmap](Roadmap)).

## A change

1. A branch from `main`, the change with its tests, and a [changeset](https://github.com/changesets/changesets) in `.changeset/` that says what a user will see (`pnpm changeset`).
2. `pnpm build`, `pnpm lint` and `pnpm test` over the whole workspace pass.
3. A pull request that says what was wrong, what changed, what does not change, and how it was checked.
4. The checks pass: `build-and-test` on Node 20 and 22 and CodeQL are required; a Windows job runs too, and two jobs run inside workerd, the Cloudflare bindings suite and the `@expressots/micro` suite, each with a bundle-size gate.
5. A maintainer merges it with a merge commit.

A change to the documentation goes to [expresso-site-doc](https://github.com/expressots/expresso-site-doc), where every page lives twice: in `docs/` and in `versioned_docs/version-4.0.0/`, which is what the site serves. A pull request there for a release stays a draft until the release is published, because merging it deploys the site.

## A release

A maintainer runs `pnpm release:report` to see whether `main` is ready; it publishes nothing. Then `pnpm release` in a terminal, which asks before publishing and needs the npm one-time code:

| Stage | What it does |
| --- | --- |
| 1. Preflight | A clean working tree on `main`, up to date with GitHub; npm and `gh` signed in; the templates repository reachable |
| 2. Build, lint, test | The whole workspace |
| 3. Package correctness | Packs every publishable package and checks it with publint and arethetypeswrong |
| 4. Smoke test | Installs the starter example from the packed tarballs, builds it with the packed CLI, and checks that it answers |
| 5. Version | `changeset version`: one version for the group, from the changesets, with the changelogs |
| 6. Publish | `changeset publish` to npm |
| 7. Templates | Copies `templates/` to [expressots/templates](https://github.com/expressots/templates) and tags it with the version, which the new CLI needs to scaffold |
| 8. GitHub release | Tags `vX.Y.Z`, pushes, and publishes the GitHub release with generated notes |

A release interrupted after its version stage is resumed with `pnpm release --publish-only`; running `pnpm release` again would bump the version a second time.

## After a release

1. **Check npm.** Right after a publish, npm can answer 404 for a few minutes, and a new package longer. `npm view @expressots/core@X.Y.Z version --prefer-online` asks the registry again; `latest` moves when every package is there.
2. **Install it.** Install the published packages in an empty project and run a request through them.
3. **Merge the documentation.** Date the release-notes heading, mark the documentation pull request ready and merge it. The site deploys within minutes.
4. **Measure.** Run the [benchmark](Benchmark) on the published version when the release could change its results, and publish the figures here.
