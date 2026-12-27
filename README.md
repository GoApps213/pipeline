# Pipeline

The AI development pipeline for the GoApps213 iOS apps. A request filed from GoBuild becomes a GitHub issue labelled `ai-request`. The self-hosted runner on the Mac then runs a coding agent on it, verifies the build and tests, opens a pull request, has a second agent session review it, and builds the merged change to TestFlight. Each ticket's state is kept in `ai:*` labels and a status comment that GoBuild reads.

This repo holds the shared parts. Each app repo calls them, and supplies what only it knows.

## What a project has

| File | What it does |
| --- | --- |
| `.github/workflows/agent.yml` | Decides which labels and comments start the agent, then calls `agent.yml` here. Its `workflow_dispatch` trigger, with the pull request's number, is how housekeeping starts a run to resolve conflicts |
| `.github/workflows/housekeeping.yml` | Calls `housekeeping.yml` here daily and when issues or pull requests close. After a merge, it checks the other open pull requests for conflicts with `main` (`scripts/conflicts.sh`): an agent pull request gets an agent run that merges `main` and resolves them; any other gets a comment. Daily, it marks released any ticket still "building" or "merged" whose merge is already on TestFlight (`scripts/released.sh`) |
| `.github/workflows/release.yml` | Calls `release.yml` here on pushes to `main` and on demand. A newer push cancels a build under way; the build that replaces it covers its merges, and marks their tickets released through `scripts/released.sh`. A merge whose message has `[skip testflight]` makes no build (below) |
| `.agent/project.json` | What to build and what to protect; see below |
| `scripts/verify.sh` | Builds and runs the tests. Given test names, runs only those and refuses anything else. `templates/verify.sh` does this from `project.json`; an app that needs more, such as GoTask's Firebase emulators, writes its own |
| `CLAUDE.md` | The agent's instructions for this app, including its test targets and example test names |

The caller workflows are in `templates/workflows/`, and a `project.json` to start from is in `templates/`. The project's `.gitignore` needs `.agent/run/` and `.build-number`.

### `.agent/project.json`

| Key | Meaning |
| --- | --- |
| `xcodeproj`, `scheme` | What the release lane builds |
| `bundle_id`, `team_id` | The app's identity, and the profile match fetches from `ios-certs` |
| `extra_bundle_ids` | Optional. The bundle IDs of the app's extensions, such as a widget, whose profiles match also fetches |
| `unit_tests`, `ui_tests` | The test targets, for `templates/verify.sh` |
| `attachments_repo` | The repo holding ticket images, in the same organization. Optional; the default is `<repo>-attachments` |
| `protected` | Files the agent may not change, beyond the shared list (`scripts/`, `fastlane/`, `.github/`, `.claude/`, `.agent/project.json`, `CLAUDE.md`, `.mcp.json`). List the Xcode project file and anything else that runs code at build time |
| `certificates_repo` | Optional; the default is `https://github.com/GoApps213/ios-certs.git` |

### Repo settings and secrets

- **Repo variable `PIPELINE_OWNER`:** the person asked to review each pull request. Anyone with access to the repo can start the agent: labels and starting the workflow by hand already need access, and a comment counts when its author owns the repo, is in the organization or is a collaborator (on a private repo, that includes read-only collaborators).
- **Repo secret `ATTACHMENTS_TOKEN`:** contents read and write on the attachments repos. Without it, runs work but the agent doesn't get the ticket's images.

Both are set on each repo, not on the organization: on GitHub Free, organization variables and secrets don't reach private repos' workflows, although the API lists them for those repos.
- **`release` environment, limited to `main`:** `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_CONTENT`, `MATCH_PASSWORD`, `MATCH_GIT_BASIC_AUTHORIZATION`, and `TICKETKIT_GITHUB_TOKEN` for an app that files requests.
- **Labels:** the pipeline's labels (`ai-request`, `ai-approved`, `ai-skip-review`, `ai-skip-ui-tests`, `ai-skip-build`, `ai-plan`, the `ai-model:*` labels and the `ai:*` states).
- **Merges:** squash only, with the PR title and body as the message.

## Merging without a build

A request labelled `ai-skip-build` gets the line `[skip testflight]` in its pull request. The squash merge keeps it in the commit message, and the project's `release.yml` then skips its job. The ticket is `ai:merged` until a later build includes it. That is the next merge without the line, or the Release workflow started by hand from the Actions tab.

- The line decides, not the label. Take it out of the pull request before merging to get a build, or add it to any other pull request to skip one. Any message that contains the text skips its build, so don't quote it in a pull request that should build.
- Skipped runs end as "skipped", so they don't count as the last successful build that `scripts/build-contents.sh` starts from, and they don't cancel a build under way.
- `main` isn't compiled after a skipped merge. A problem that only shows in the merged code or a release build comes up in the next build.

## Adding a project

```sh
scripts/onboard.sh GoApps213/<repo> ~/dev/<repo>
```

It creates the labels, sets the Actions and merge settings, the `release` environment and `PIPELINE_OWNER`, and copies the templates into the checkout for any project files missing. It then lists what's left. A person still has to:

- create the App Store Connect app record and run `fastlane match appstore --git_url https://github.com/GoApps213/ios-certs.git --app_identifier <bundle ID>`;
- set the secrets;
- add the repo to the app's GitHub token, after which GoBuild lists it as a project.

## Planning runs

Each project can have a plan: Markdown files in `docs/Tasks/` (a README linking every phase and task, a test plan, the phases and the tasks), with `docs/Changelog.md` and `docs/UserGuide.md`. Anyone with access to the repo talks it over with the agent in GoBuild's Plan screen, through one open issue titled "Plan" and labelled `ai-plan`. The comment format and the app's side are in `docs/plan.md` in `GoApps213/gobuild`.

- **What starts one:** adding `ai-plan` to an open issue, or a member commenting on one that has it: someone who owns the repo, is in the organization or is a collaborator. The reusable `agent.yml` runs `scripts/plan-run.sh` instead of `agent-run.sh` for that issue.
- **What it does:** it merges the plan pull request a member approved, if it is still at the commit they approved. Then the agent (`agent/prompt-plan.md`) takes members' new messages into the plan on one open pull request from `ai/plan`, and posts its concerns. Only a member's approval merges it.
- **What it may change:** only the plan's files. Any other change fails the run before anything is pushed. Nothing is verified or built, and `release.yml` ignores `docs/**`.
- **Its states:** `ai:running` while it works, `ai:idle` between runs, `ai:failed` after a failure. The status comment keeps the newest comment it handled, so the next member's comment after a failure takes up what was missed.
- **Templates:** the plan follows the templates in `agent/plan-templates/`, a copy of `docs/templates/` in `GoApps213/gobuild`. Change both together.
- **The request agent:** it adds to the changelog and the user guide with every change, and ticks off a task it implemented in the plan.

## How a run stays contained

- **Scripts come from a pinned copy.** Each workflow downloads this repo at the tag it was called with, into the runner's temp folder, outside the project's checkout. `scripts/agent-run.sh` then copies what it runs into a fresh temp folder before the agent starts. This includes the project's `scripts/verify.sh` and `.agent/project.json`, taken from `main`.
- **The agent's settings are built per run.** `agent/settings.json` gets an `Edit(...)` deny rule for each of the project's protected files.
- **Protected files fail the run.** A run fails if any protected file changed, checked after the agent and again after verification.
- **More detail:** the reasons and the probe that checks this containment are in `docs/pipeline-setup.md` in `GoApps213/gotask`, where the pipeline was built.

## On the Mac

| Command | What it does |
| --- | --- |
| `scripts/pipeline.sh` | Starts the runner, keeps the Mac awake, and watches every repo's runs. Ctrl-C stops it all |
| `scripts/watch.sh` | The watcher on its own |
| `scripts/model.sh` | Shows or chooses the agent's model; kept in `~/.config/agent-pipeline/model`. A request or plan issue labelled `ai-model:<id>` (an id in `agent/models.json`) runs with that model instead. Every run uses medium effort, set in `agent/settings.json` |

## Versions

Projects call `@v1`, and each reusable workflow downloads the scripts at its `pipeline-ref` input, which defaults to `v1`. A fix moves the `v1` tag:

```sh
git tag -f v1 && git push -f origin v1
```

A change that needs projects to change makes `v2`. Update the `pipeline-ref` defaults and the projects' `uses:` lines together.
