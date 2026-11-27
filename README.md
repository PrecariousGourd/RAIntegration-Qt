# RAIntegration Linux prototype

An **unofficial, experimental Linux prototype** based on
[RetroAchievements/RAIntegration](https://github.com/RetroAchievements/RAIntegration),
prepared for public review of an initial native Linux DevKit build and Qt
snapshot editor. This work is not endorsed by the upstream project.

The prototype builds all 38 upstream DevKit source files and uses the existing
DevKit memory context, achievement serializer, and pinned rcheevos runtime. Its
Qt window opens raw RAM dumps, displays memory values, builds and edits raw
achievement definitions, and evaluates manually supplied samples.

**Current scope is offline snapshots.** There is no live PCSX2 connection,
gameplay recorder, authentication, achievement submission, or full RAIntegration
feature parity. The synthetic example contains artificial data, not verified
SSX On Tour game state.

## Review and provenance

### Repository owner's note

> From author: This is an AI-generated boilerplate for RAIntegration tool crosswalk to Linux-ready Qt container. It is relatively close to the current main RAI tool, but it needs to be verified and tested by a human. Depending on maintenance needs, I can maintain, but I have no need for this tool yet myself. Furthermore, I have purposely not publicized this as complete work or shared this with the intention of use. It is simply a boilerplate.

### Technical scope and review

Substantial portions of the Linux changes, new editor, tests, and documentation
were generated with AI assistance. AI agents also ran the documented build and
test commands. Independent human review and validation have not been established.
See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for the degree of assistance and the
limits of those checks.

Public review is welcome, particularly on portability, compatibility with the
existing Windows build, runtime-history handling, thread ownership, and whether
the tests establish the intended behavior. Please include a reproducible case
or a source reference with technical findings. This prototype is not a request
for upstream maintainers to adopt the whole implementation.

| Start here | Contents |
| --- | --- |
| [Linux port guide](LINUX_PORT.md) | Build commands, snapshot workflow, source revisions, architecture, and remaining work |
| [Validation report](LINUX_VALIDATION.md) | Agent-run configurations and results, test coverage, and explicit gaps |
| [AI disclosure](AI_DISCLOSURE.md) | Authorship assistance, verification responsibility, and review expectations |
| [Upstream contribution guide](CONTRIBUTING.md) | Existing contribution process and coding style |
| [PCSX2 recorder proposal](docs/pcsx2-achievement-recorder-proposal.md) | Separate, unimplemented design for tagged gameplay capture and candidate achievement research |

The Linux workflow in `.github/workflows/linux-prototype.yml` is configured to
build the core in Debug and Release and the Qt editor in Debug with offscreen
tests. Adding the workflow is not evidence of a successful hosted CI run; inspect
the Actions results for the revision being reviewed.

Upstream history, source attribution, and [MIT license](LICENSE.md) are retained.
The original Windows build instructions follow below.

## Original RAIntegration Windows build

RAIntegration is the DLL used for interfacing with RetroAchievements.org.

### Prerequisites for Building

- Visual Studio 2022 Community Edition with the following components:
  - MSVC v142 - VS 2019 C++ x64/x86 build tools (v14.29)
  - MSVC v143 - VS 2022 C++ x64/x86 build tools (latest)
  - C++ ATL for latest v143 build tools (x86 & x64)
  - C++ MFC for latest v143 build tools (x86 & x64)
- git for windows: https://git-scm.com/download/win
  Note: the `git` binary must be in the PATH environment variable (select "Use Git from the Windows Command Prompt" on installation).

### Running Unit Tests

Unit tests are written using the Visual Studio testing framework (VSTest) and are automatically built when building the solution. To run them, simply open the Test Explorer window (Tests > Windows > Test Explorer) and click Run All.
