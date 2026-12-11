# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

BDTest is a code-only BDD testing and reporting framework for .NET (an alternative to SpecFlow, no Gherkin or generated code). Tests are written as `Given(...).When(...).Then(...).BDTestAsync()` chains; step/scenario/story text comes from `[StepText]`, `[ScenarioText]`, `[Story]` attributes or is humanized from method names. Usage docs live in the Docusaurus site under `docs/` (published to https://bdtest.tomlonghurst.dev/).

## Commands

SDK: .NET 10 (CI uses `10.0.402`), plus .NET 11 (`11.0.100`) for `BDTest.Pipeline` and `BDTest.Pipeline.Tests`. Solution: `BDTest.sln`.

```bash
dotnet build BDTest.sln

# NUnit / MSTest test projects (VSTest-based)
dotnet test BDTest.NUnit.Tests/BDTest.NUnit.Tests.csproj
dotnet test BDTest.NUnit.Tests/BDTest.NUnit.Tests.csproj --filter "FullyQualifiedName~SomeTestName"

# xUnit and TUnit suites use Microsoft.Testing.Platform (dotnet run)
dotnet run --project BDTest.Tests
dotnet run --project BDTest.Tests -- --treenode-filter "/*/*/RetryTests/*"
dotnet run --project BDTest.xUnit.Tests
dotnet run --project BDTest.xUnit.Tests -- --filter-class "*LifecycleTests"
dotnet run --project BDTest.TUnit.Tests
dotnet run --project BDTest.Pipeline.Tests
dotnet run --project BDTest.ReportGenerator.Tests
dotnet run --project BDTest.TUnit.Tests -- --treenode-filter "/*/*/TUnitScenarioTests/*"

# Documentation site (Docusaurus, Node 24)
cd docs && npm ci && npm run build   # build fails on broken links
cd docs && npm start                 # local preview

# Full CI pipeline (tests, version, pack, publish) — ModularPipelines
cd BDTest.Pipeline && dotnet run -c Release
```

`clean.cmd` deletes all `bin`/`obj` dirs. Use the pipeline above to build and pack all package projects. Set `DOTNET_ENVIRONMENT=Development` for local runs; `Production` can publish packages to NuGet.

## Architecture

**Core library (`BDTest/`, netstandard2.0;net8.0, strong-named)**
- `Test/BDTestBase` exposes `Given/When/Then` builders (`Test/Steps/*`) that produce a `BuildableTest`, which becomes a `Scenario` of `Step`s when `BDTestAsync()` runs.
- `Test/AbstractContextBDTestBase<TContext>` adds a per-test `Context` object, keyed by the framework's execution ID (`BDTestExecutionId`). Context is recreated on retry.
- `Engine/ScenarioExecutor` runs scenarios (skip checks, step execution, exception classification, retries via `ScenarioRetryManager`).
- `BDTestRun` owns `Maps/TestRunStore`, the executor, output and report ID. `BDTestUtil` requires the owning run to read or clear scenarios.
- `Output/` captures console output per test (`ConsoleOutputInterceptor`, `TestOutputData`, keyed by `FrameworkExecutionId`).
- `BDTestOptions` configures exception types, rules, converters and hooks; each run freezes its registrations at startup. There is no global settings object or default run.
- `BDTestReportServer.SendDataAndGetReportUriAsync` POSTs the selected run's collected scenarios (`BDTestOutputModel`) to a report server at `bdtest/data`.

**Framework adapters** (`BDTest.NUnit`, `BDTest.xUnit`, `BDTest.MSTest`, `BDTest.TUnit`): each is one thin base class (e.g. `TUnitBDTestBase<TContext>`) deriving from `AbstractContextBDTestBase<TContext>`. Each one:
1. Supplies `BDTestExecutionId` from the framework's test context.
2. Registers framework outcomes in the configured assembly run's `BDTestOptions`.
3. Calls `BeginTest(frameworkTestId)` before async setup and `EndTest()` after the test. xUnit buffers constructor output and binds the execution during initialization. Existing lifecycle overrides remain supported as compatibility shims.

Core and Razor reports grant `InternalsVisibleTo` only to `BDTest.Tests`, using SDK items and the single `BDTestPublicKey` in `Directory.Build.props`. Official and third-party adapters use the documented protected lifecycle, constructor-output and assertion-scope API; do not add adapter friend grants. Signing is centralized in `Directory.Build.props`: shipped runtime packages and the friend test assembly use the existing `StrongNameKeyPair.snk`; compiler extensions (`BDTest.SourceGenerator`, `BDTest.Analyzers`), pipeline, samples, report host and other tests stay unsigned. See `BUILDING.md` for verification.

**Reporting**
- `BDTest.Razor.Reports`: ASP.NET Core MVC controllers/views. Hosts add it with `AddBDTestReports(...)` + `UseBDTestReportServer()`. Storage is pluggable through interfaces in `Interfaces/`.
- `BDTest.ReportGenerator.RazorServer`: deployable report server using that library, with an Azure Blob data store and Azure AD auth. Not packed.

**Tests / samples**
- `BDTest.Tests`, `BDTest.Pipeline.Tests` and `BDTest.ReportGenerator.Tests` use TUnit and Microsoft.Testing.Platform.
- `BDTest.Example`: sample NUnit tests, referenced by `BDTest.NUnit.Tests`.
- `BDTest.Tests`: core and report behavior coverage using TUnit assertions, per-test fixture instances and explicit runs. It retains the sole signed test friend grant and compiler-generator coverage.
- `BDTest.NUnit.Tests`: unsigned NUnit adapter, lifecycle, runner outcomes, shared conformance and sample integration coverage.
- `BDTest.xUnit.Tests`, `BDTest.MSTest.Tests`, `BDTest.TUnit.Tests`: coverage on each adapter's native framework, including unique-ID/context isolation under parallel execution.

**Pipeline (`BDTest.Pipeline/`)**: ModularPipelines app driven by GitHub Actions (`.github/workflows/dotnet.yml`).
- `RunUnitTestsModule` finds every `*.csproj` path containing "Tests". It evaluates Release package references and `UseMicrosoftTestingPlatformRunner`, using `dotnet run` for TUnit and opted-in xUnit v3 projects and `dotnet test` for the rest. Both paths write TRX results under `artifacts/test-results/<project>`.
- `PackProjectsModule` evaluates each csproj's `IsPackable` with MSBuild in Release configuration and packs only projects that evaluate to `true`. `Directory.Build.props` defaults it to `false`; new shipped packages must explicitly opt in with `<IsPackable>true</IsPackable>` and supply their package metadata. Update `BDTest.Pipeline.Tests/PackageSelectionTests.cs` and the package fixtures and count assertions in `BDTest.Pipeline.Tests/PackageArtifactVerificationTests.cs` when adding a package. `scripts/Test-PackageArtifacts.ps1` discovers packages automatically; change it only when new verification requirements need coverage. Run `dotnet run --project BDTest.Pipeline.Tests -c Release -- --treenode-filter "/*/*/PackageSelectionTests/*"` to verify selection and metadata; see [package selection and naming](BUILDING.md#package-selection-and-naming-858) for the maintained policy.
- Development env pushes to a local NuGet folder. Production pushes to nuget.org only on a published GitHub release (`GITHUB_EVENT_NAME=release`, with `PUBLISH_PACKAGES`), stamped with `RELEASE_VERSION` from the release tag. Releases come from the draft `release-draft.yml` keeps for `main`; see [releasing](BUILDING.md#releasing).

## Conventions

- `Directory.Build.props` sets `LangVersion=latest` and `ImplicitUsings=enable` for all projects.
- `Nullable=enable` and `TreatWarningsAsErrors=true` apply to every project through `Directory.Build.props`; see `BUILDING.md` for nullable contract and validation guidance.
- Package metadata comes from csproj properties and `PackageReference`s. `Directory.Build.props` imports `build/PackageMetadata.targets` through `BeforeMicrosoftNETSdkTargets`; that file applies shared metadata, the packed icon, and SourceLink/symbol settings to evaluated packable projects. Each package supplies its ID, title, description, and tags. Preserve each project's actual `TargetFramework`/`TargetFrameworks`; see [contributor packaging guidance](docs/docs/contributing.md#repository-layout) and [supported targets](docs/docs/getting-started/installation.md#supported-targets).
- Keep the docs in sync with the library. Any change to how BDTest is used (public API, attributes, settings, adapter behavior, report formats, report server options or endpoints, package names or targets) must update the matching pages in `docs/docs/` in the same PR. Add new pages to `docs/sidebars.js`. Run `npm run build` in `docs/` to check links. `.github/workflows/docs.yml` builds the site on ready PRs and deploys it to GitHub Pages from `main`.
- Dependency updates arrive via Renovate/Dependabot PRs and are auto-merged by workflow.
- Bundle open issues that overlap or touch similar functionality into one PR instead of opening one PR per issue, as long as the diff stays coherent and reviewable. Before starting an issue, search for such companions. Deliver each bundled issue in full, with its own tests and its own `Closes #<N>` line. Keep unrelated work in separate PRs. Details: [Related issues](.claude/skills/issue-pr-loop/SKILL.md#related-issues).
- Changes that only edit documentation (including agent instructions and skills), code comments, or both can be pushed straight to `main` without a PR or review cycle, including when that bypasses the PR and status-check rules on `main`. Read the full diff first: every changed line must be documentation text or a comment. Comments that tools act on (such as `// @ts-ignore` or `// ReSharper disable`), docs-site code, configuration and dependencies, and workflow files are not included. Run the checks that cover the changed files first (for example the docs build, or a compile for XML doc comments), rebase on the latest `origin/main`, and never force-push. A change that also touches anything else goes through a PR.
- Every agent-created PR follows branch → draft PR (`gh pr create --draft`) → review approvals → ready → auto-merge, inside or outside `/issue-pr-loop`. Follow the `issue-pr-loop` skill's draft review lifecycle without starting the queue: mark ready only after every required reviewer (Codex and Greptile; see its repository guidance) approves the current head and every finding is dispositioned, then immediately arm auto-merge with `pwsh scripts/Enable-AutoMerge.ps1 -Pr <N>` without waiting for CI. Never arm a draft, and never call `gh pr merge --auto` directly. Build and test workflows skip drafts, so CI runs once, on the approved head; the `main` ruleset's required `CI Passed` check holds the merge until it passes.
- Every review cycle, check both review threads (`pulls/<N>/reviews`, `pulls/<N>/comments`, GraphQL `reviewThreads`) and PR conversation comments (`issues/<N>/comments`). Reviewers differ: Claude often posts its review as a conversation comment, while other agents use review threads. A finding on either surface needs a disposition before merge.

## Autonomous self-improvement

Treat every problem you notice as work to act on, whether you find it while testing, developing, reading code, reviewing, or doing anything else. Examples include bugs, flaky or failing tests, incorrect docs, misleading comments, broken tooling, and gaps in these instructions.

- If the fix is trivial and low-risk, fix it as part of the current work and mention it in the PR description.
- If the fix is out of scope for the current work, raise a GitHub issue at the point you discover it so it can be fixed later. Include what you saw, where you saw it (file and line, command, or CI run), how to reproduce it, and the expected behavior. Search existing issues first, and add to a matching issue instead of opening a duplicate. Write it as [Writing issues](#writing-issues) describes.
- Do not ignore a problem because it existed before your change or is unrelated to it.

### Writing issues

Every issue must be understood by a reader who has never seen BDTest, from its title and first paragraph alone. This matters most in another project's repository: its maintainers do not know our code, terms or constraints, and an issue they cannot follow gets ignored or closed.

- **Title:** the observed problem or the requested capability in that project's own API terms, for example "`BasicPublishAsync` rejects `ReadOnlyMemory<byte>` header values". No BDTest names or shorthand.
- **Summary first:** open with two or three plain sentences: what happens, what you expected, and why a user of that project would care. Details come after.
- **Their vocabulary, not ours:** do not use BDTest's internal type, component or decision names, or our own targets and budgets; say what the code does instead. Use the project's issue template when it has one.
- **Short sections:** Summary, Reproduction, Expected and actual, Environment (exact versions); for a feature, Proposal instead of Expected and actual. The reproduction is minimal and self-contained, never needs BDTest, and source links are pinned to the tag you checked.
- **One ask, stated once:** one problem per issue. End with a direct question or request, not a menu of options.
- **Cut what the maintainer does not need to act:** investigation narrative, hedging, our workarounds, local paths, worktree names, internal CI details. Mention BDTest once, at the end, with a link to the tracking issue.
- **Check before filing:** search the project's open and closed issues, and its `main` branch and unreleased release notes, not only the version we use.
- **Reread as the maintainer:** could they tell within 30 seconds what is wrong and what you are asking? If a maintainer says an issue is unclear, rewrite the body in place, then reply with a short plain summary.

When a parked intermittent failure recurs, link the failing run on its issue and remove `on-hold` so the [issue/PR loop](.claude/skills/issue-pr-loop/SKILL.md) can pick it up again.
