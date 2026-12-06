# Glossary

The words Narazu uses, and what each one means. Other pages use these terms with exactly these meanings.

Linear and GitHub appear here as examples only. Narazu's core doesn't depend on either: they're [backends](#backends).

## The name

**Narazu** (不成, "not promoted") is a shogi term for a piece that could promote but hasn't. In Narazu, it's a release that's been deployed but not yet [promoted](#promote): an [unpromoted release](#unpromoted-release).

## Releases

### Release

One version of the software, on its way to production. A release comes from one [origin](#origin), collects [deployments](#deployment) while it's open, and ends when it's [promoted](#promote). After that, it's frozen: Narazu never changes it again.

A release isn't a Git tag or a GitHub release. Those are only created when it's promoted.

### Unpromoted release

A release that hasn't been promoted yet: it's open, and new deployments from its origin update it. An origin has at most one unpromoted release at a time, its [tip](#tip). Only the [ledger](#ledger) knows about unpromoted releases.

### Tip

The role of an origin's unpromoted release: the one that the next deployment from that origin updates. The tip isn't a separate object, and it exists only in the ledger. When the tip is promoted, the origin has no tip until its next deployment opens a new release.

### Origin

A named source of releases, declared in the [configuration file](#configuration-file) and tied to a branch (`main`) or a branch pattern (`hotfix/*`). Origins keep releases from different lines of work, such as features and hotfixes, from overlapping.

- An origin has at most one unpromoted release. Every branch that matches its pattern shares it. For two hotfixes at once, declare two origins.
- An action finds its origin by matching the workflow's branch against the origins' patterns. An `origin` input overrides this. A branch that matches no origin can't be deployed.

## Stages

### Stage

Where a release is in its life. A release is in exactly one stage at a time:

- **Deployed**, to one [environment](#environment).
- **[Roadblocked](#roadblock)**.
- **Promoted**: final.

### Environment

A place your workflow deploys to, such as `dev` or `staging`. Environments are declared in the configuration file, and each backend maps them to something of its own (a Linear release stage, for example). Deploying to an environment that isn't declared fails.

Environments aren't ordered: Narazu records where a release is, and your workflows decide what deploys where. Production isn't an environment. The only way to production is to [promote](#promote) a release.

### Deployment

A record that your workflow deployed a commit of a release to an environment. Narazu doesn't deploy anything: your workflow deploys the way it already does, and the [`deploy`](#actions) action records it.

A deployment from an origin with no tip opens a new release. Otherwise, it updates the tip: its commit, its [projected version](#projected-version) and its environment.

### Roadblock

A problem raised against an unpromoted release, usually by a person, with a reason and optionally linked issues. It's recorded in the ledger, so it can be raised from the ledger itself (Linear's UI, for example) or with the `roadblock` action.

A roadblocked release can't be promoted. Deployments aren't blocked: they're how a fix gets in.

A roadblock is **cleared** in one of two ways, and the release's history keeps which:

- **Resolved** by a [fix](#fix).
- **Dismissed** by a person, with an optional note, in the ledger or with the `roadblock` action.

### Fix

The deployment that resolves a roadblock: any deployment to a roadblocked release. A fix isn't a kind of commit. If it didn't fix the problem, raise the roadblock again.

### Promote

To finalize a release and take it to production. Promoting:

1. Checks that the release isn't roadblocked or already promoted.
2. Takes the [snapshot](#snapshot) and fixes the [final version](#final-version).
3. Creates and pushes the [Git tag](#git-tag). This is the **point of no return**: once the tag is pushed, the release is promoted and the version is taken.
4. Marks the release promoted in the ledger, with its snapshot.
5. Sends the snapshot to each [publisher](#publisher).

Running `promote` again is idempotent: it finds the tag, finishes what's missing and retries only the publications that failed. The action fails while any publication has failed.

A release is promoted only from a workflow, with the `promote` action. Marking it promoted in the ledger directly is an inconsistency, which Narazu reports and doesn't act on.

There's no separate deployment record for production: promoting means production.

## Versions

Versions follow [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`, with no prerelease or build suffixes. All origins share one version line.

### Bump

The change a commit makes to the version, read from its [Conventional Commits](https://www.conventionalcommits.org) type:

- `fix`: patch.
- `feat`: minor.
- `!` or `BREAKING CHANGE`: major. While the major version is 0, minor.
- A revert of a commit in the same release cancels that commit's bump. A revert of a commit in a promoted release is a patch.
- Other types (`chore`, `docs`, ...) don't bump. A release with no bumping commits at all is a patch, so every promoted release has a new version.

A release's bump is the largest of its commits' bumps.

### Base version

The version a release's bump applies to: the highest promoted version across all origins. Its commits are the ones since the nearest promoted tag that's an ancestor of the release's commit.

If there's no promoted tag yet, the base version is `0.0.0`, or the configuration's `initial-version`.

### Projected version

The version a release would get if it were promoted now: its base version with its bump applied. It's recalculated from scratch on every deployment, so it can go up (a `feat` lands) or down (that `feat` is reverted).

Two unpromoted releases may project the same version. The first one promoted takes it, and the other's projection moves on.

### Final version

The projected version at the moment of promotion. It's frozen, and becomes the Git tag.

### Git tag

The tag `promote` pushes for a promoted release: the tag prefix and the final version, such as `v1.3.0`. The prefix is set in the configuration file, and is `v` by default.

Tags in this format are Narazu's history of promoted versions, including ones from before Narazu was set up. Narazu ignores other tags. If the tag of the base version isn't an ancestor of a deployed commit, history was rewritten and Narazu fails.

## Backends

### Backend

An external system Narazu writes releases to, such as Linear or GitHub Releases. Each backend writes its own changelog from the same [release record](#release-record): GitHub as a list of commits, Linear in terms of issues and prose. A backend has one or more roles: [ledger](#ledger) and [publisher](#publisher).

### Ledger

The one backend that's the source of truth: it holds the unpromoted releases, with their origins, stages, environments, roadblocks and projected versions. Narazu reads the state from the ledger, and keeps none of its own between runs.

Being a ledger is a capability a backend declares. Of the backends that declare it, the configuration picks exactly one.

### Publisher

Every other backend. A publisher receives only promoted releases, and writes each one once. Linear can be the ledger and a publisher at once.

### Publication

The result of sending a promoted release to one publisher: succeeded or failed. Failed publications are retried by running `promote` again.

### Release record

The backend-neutral data Narazu gives every backend about a release:

- **Identity**: its origin and the ledger's ID for it.
- **Versions**: the projected or final version, and the base version.
- **Commits**: from the base to the release's commit, each with its SHA, message, author and bump.
- **Deployments**: environment, commit, time and workflow run.
- **Roadblocks**: reason, linked issues, when raised, and whether resolved (by which fix) or dismissed.
- **Promotion**: time, final commit, Git tag and workflow run.

Narazu doesn't find issue IDs or write prose: that's the job of the backend that understands them. The Linear backend finds Linear issue IDs, for example.

### Snapshot

The release record, frozen once by `promote` and stored in the ledger. Every publisher gets the same snapshot, including on retries. If the ledger lost it, the retry rebuilds what it can from the Git tag.

## Setup

### Actions

The steps you call from your own workflows. They're one script with separate entry points:

| Action | What it does |
|---|---|
| `version` | Prints the projected version for the current commit and origin, so a build can stamp it before deploying. Writes nothing. |
| `deploy` | Records a [deployment](#deployment), opening or updating the tip, and resolves a roadblock as a fix. |
| `roadblock` | Raises or dismisses a roadblock on an origin's tip. |
| `promote` | [Promotes](#promote) the tip. |

### Configuration file

`.github/narazu.yaml` in your repository, shared by every action call. It declares the origins, the environments and how each backend maps them, the backends and which one is the ledger, the tag prefix and the initial version. Action inputs carry only what changes per call and credentials. Credentials never go in the file.

### Credentials

The tokens actions use, given as inputs from your secrets: a Linear API key, a GitHub token and so on. A tag pushed with the workflow's own `GITHUB_TOKEN` doesn't start other workflows. To run a workflow on the tag, use a token from your own GitHub App.

## Out of scope

Ideas we've decided on not doing for now, so they don't creep back in under the words above:

- **Beta release**: a publisher getting an unpromoted release, for libraries that give power users early access. If it comes, it'll likely use SemVer prerelease suffixes.
- **A Narazu GitHub App**: a hosted service that reacts to events, such as promoting from the ledger's UI. Narazu is actions only.
- **Deploying**: Narazu records deployments, and never makes them.
