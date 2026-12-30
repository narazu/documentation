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

- **[Deployed](#deployment)**, to one [environment](#environment).
- **[Roadblocked](#roadblock)**.
- **[Promoted](#promote)**: final.

### Environment

A place your workflow deploys to, such as `dev` or `staging`. Environments are declared in the configuration file, and each backend maps them to something of its own (a Linear release stage, for example). Deploying to an environment that isn't declared fails.

Environments aren't ordered: Narazu records where a release is, and your workflows decide what deploys where. Production isn't an environment. The only way to production is to [promote](#promote) a release.

### Deployment

A record that your workflow deployed a commit of a release to an environment. Narazu doesn't deploy anything: your workflow deploys the way it already does, and the [`narazu/action/deploy`](#actions) action records it.

A deployment from an origin with no tip opens a new release. Otherwise, it updates the tip: its commit, its [projected version](#projected-version) and its environment.

### Roadblock

A problem raised against an unpromoted release, usually by a person, with a reason and optionally linked issues. It's recorded in the ledger, so it can be raised from the ledger itself (Linear's UI, for example) or with the `narazu/action/roadblock` action. One raised in the ledger's UI may have no reason, such as a Linear release moved to the roadblocked stage by hand.

Each roadblock has a number: its place among the release's roadblocks, starting at 1. Roadblocks are never removed, so the number doesn't change, and `narazu/action/roadblock` dismisses a roadblock by its number.

A roadblocked release can't be promoted. Deployments aren't blocked: they're how a fix gets in.

A roadblock is **cleared** in one of two ways, and the release's history keeps which:

- **Resolved** by a [fix](#fix).
- **Dismissed** by a person, with an optional note, in the ledger or with the `narazu/action/roadblock` action.

A release is roadblocked while any of its roadblocks isn't cleared. Once they all are, it's back in the environment of its last deployment. If a fix cleared the last one, that's the environment the fix was deployed to.

### Fix

A deployment that resolves a roadblock. Which roadblocks a deployment fixes depends on their linked issues:

- A roadblock with linked issues is resolved by a deployment that brings in a commit referencing one of them, in its message or through its pull request. The [issue tracker](#issue-tracker) finds the references.
- A roadblock with no linked issues is resolved by any deployment.

A fix isn't a kind of commit. If it didn't fix the problem, raise the roadblock again.

### Promote

To finalize a release and take it to production. Promoting:

1. Checks whether the release's commit already has a Git tag. If it does, an earlier run got past the point of no return, and this run picks up at step 5.
2. Checks that the release has no roadblock that isn't cleared.
3. Takes the [snapshot](#snapshot) and fixes the [final version](#final-version).
4. Creates the [Git tag](#git-tag). This is the **point of no return**: once the tag is created, the release is promoted and the version is taken. If another release took the version first, creating the tag fails, nothing is left behind, and running `narazu/action/promote` again works out a new final version.
5. Marks the release promoted in the [ledger](#ledger), with its snapshot.
6. Sends the snapshot to each [publisher](#publisher).

Running `narazu/action/promote` again is idempotent. While the release is still the origin's tip, step 1 finds the tag, and the run finishes what's missing. Once it's marked promoted, the origin has no tip, and the run sends the latest promoted release in the workflow's history to the publishers it hasn't reached. Either way, it retries only the publications that failed, with the snapshot in the ledger. The action fails while any publication has failed.

A release is promoted only from a workflow, with the `narazu/action/promote` action. Marking it promoted in the ledger directly is an inconsistency, which Narazu reports and doesn't act on.

There's no separate deployment record for production: promoting means production.

## Versions

Versions follow [Semantic Versioning](https://semver.org). All origins share one version line.

For now, Narazu only produces plain `MAJOR.MINOR.PATCH` versions. Versions with prerelease or build suffixes (`1.3.0-beta.1`, `1.3.0+5`) are still valid SemVer, and Narazu orders them by SemVer's precedence rules, but only plain versions count as promoted versions.

### Bump

The change a commit makes to the version, read from its [Conventional Commits](https://www.conventionalcommits.org) type. The configuration file's bump rules say which types bump what, and default to:

- `fix`: patch.
- `feat`: minor.
- Other types (`chore`, `docs`, ...): no bump.

The bump rules can map other types too (`deps` to patch, for example). These rules apply whatever the configuration says:

- `!` or `BREAKING CHANGE`: major. While the major version is 0, minor.
- A revert is a commit with the `This reverts commit <SHA>.` line that `git revert` writes, which says which commit it reverts. A revert of a commit in the same release cancels that commit's bump. A revert of a commit in a promoted release is a patch.
- A release with no bumping commits at all is a patch, so every promoted release has a new version.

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

The tag `narazu/action/promote` creates for a promoted release: the tag prefix and the final version, such as `v1.3.0`. The prefix is set in the configuration file, and is `v` by default. It's an annotated tag on the release's commit, created through GitHub's API with the action's `token` input, so its tagger is that token's identity: github-actions[bot] for the workflow's own token, or your GitHub App's bot for the App's token.

Tags in this format are Narazu's history of promoted versions, including ones from before Narazu was set up. Narazu ignores other tags, so changing the prefix hides every earlier tag from it. To carry on from the last version under the old prefix, set `initial-version` to it. If the tag of the base version isn't an ancestor of a deployed commit, history was rewritten and Narazu fails.

## Backends

### Backend

An external system Narazu writes releases to, such as Linear or GitHub Releases. Each backend writes its own changelog from the same [release record](#release-record): GitHub as a list of commits, Linear in terms of issues and prose. A backend has one or more roles: [ledger](#ledger), [publisher](#publisher) and [issue tracker](#issue-tracker).

### Ledger

The one backend that's the source of truth: it holds the unpromoted releases, with their origins, stages, environments, roadblocks and projected versions. Narazu reads the state from the ledger, and keeps none of its own between runs.

Being a ledger is a capability a backend declares. Of the backends that declare it, the configuration picks exactly one.

### Publisher

Every other backend. A publisher receives only promoted releases, and writes each one once. A backend can be the ledger and a publisher at once: Linear, for example.

### Publication

The result of sending a promoted release to one publisher: succeeded or failed. The ledger keeps each publisher's latest publication of the release, with when it was and the workflow run that sent it. Failed publications are retried by running `narazu/action/promote` again.

### Issue tracker

The backend that holds the issues roadblocks link to, such as Linear. It finds the issues a deployment ships: those its commits name, and those linked to its pull requests. That's how Narazu tells which roadblocks a deployment [fixes](#fix).

The configuration names at most one. Without one, a deployment resolves only roadblocks with no linked issues.

### Release record

The backend-neutral data Narazu gives every backend about a release:

- **Identity**: its origin and the ledger's ID for it.
- **Versions**: the projected or final version, and the base version.
- **Commits**: from the base to the release's commit, each with its SHA, message, author and bump.
- **Deployments**: environment, commit, time and workflow run.
- **Roadblocks**: number, reason, linked issues, when raised and by which workflow run, and whether resolved (by which fix) or dismissed (when, with what note, and by which run). A roadblock raised or dismissed in the ledger's UI has no run.
- **Issues**: the issues it ships, as the issue tracker found them.
- **Promotion**: time, final commit, Git tag and workflow run.

Narazu doesn't find issue IDs or write prose: finding them is the issue tracker's job, and each backend writes its own prose. The Linear backend finds Linear issue IDs, for example, both for its changelog and to tell which roadblocks a deployment fixes.

### Snapshot

The release record, frozen once by `narazu/action/promote` and stored in the ledger. Every publisher gets the same snapshot, including on retries. If the ledger lost it, the retry rebuilds what it can from the Git tag.

## Setup

### Actions

The steps you call from your own workflows. They're one script with separate entry points, each in a folder of the [`narazu/action`](https://github.com/narazu/action) repository, so a workflow uses them as `uses: narazu/action/deploy@v1`:

| Action | What it does |
|---|---|
| `narazu/action/version` | Prints the [projected version](#projected-version) for the current commit and origin, so a build can stamp it before deploying. Writes nothing. |
| `narazu/action/deploy` | Records a [deployment](#deployment), opening or updating the tip, and resolves the roadblocks it [fixes](#fix). |
| `narazu/action/roadblock` | Raises or dismisses a [roadblock](#roadblock) on an origin's tip. |
| `narazu/action/promote` | [Promotes](#promote) the tip. |

### Configuration file

`.github/narazu.yaml` in your repository, shared by every action call. It declares the origins, the environments and how each backend maps them, the backends, which one is the ledger and which one is the issue tracker, the bump rules, the tag prefix and the initial version. Action inputs carry only what changes per call and credentials. Credentials never go in the file.

### Credentials

The tokens actions use, given as inputs from your secrets: a Linear API key, a GitHub token and so on. A tag created with the workflow's own `GITHUB_TOKEN` doesn't start other workflows. To run a workflow on the tag, pass `narazu/action/promote` a token from your own GitHub App as its `token` input.

## Out of scope

Ideas we've decided on not doing for now, so they don't creep back in under the words above:

- **Beta release**: a publisher getting an unpromoted release, for libraries that give power users early access. If it comes, it's how Narazu would start producing versions with prerelease suffixes.
- **A Narazu GitHub App**: a hosted service that reacts to events, such as promoting from the ledger's UI. Narazu is actions only.
- **Deploying**: Narazu records deployments, and never makes them.
