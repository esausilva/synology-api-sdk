# PROJECT AGENTS

NOTE TO AI: This file is symlinked to CLAUDE.md and GEMINI.md. When modifying this file, preserve all sections, including those intended for other AI tools. Do not overwrite the entire file; only edit relevant sections and specify if the operation is unique to which AI tool.

## Project Overview

.NET SDK for accessing Synology NAS APIs (DiskStation Manager). Published as `Synology.API.SDK` on NuGet. Licensed GPL-3.0. Targets **net10.0** and **net11.0**.

## Build & Test Commands

Use the .NET 11 SDK to build the solution. Running the full test suite also requires the .NET 10 runtime.

```bash
# Build the SDK
dotnet build src/Synology.Api.Sdk/Synology.Api.Sdk.csproj

# Run all tests
dotnet test --project tests/Synology.Api.Sdk.Tests/Synology.Api.Sdk.Tests.csproj

# Run a single test by name
dotnet test --project tests/Synology.Api.Sdk.Tests/Synology.Api.Sdk.Tests.csproj --treenode-filter "/*/*/*/TestMethodName"

# Run the consumer sample (requires configured appsettings.json with Synology NAS connection)
dotnet run --project src/Synology.Api.Sdk.ConsumerSample/Synology.Api.Sdk.ConsumerSample.csproj

# Pack NuGet package
dotnet pack src/Synology.Api.Sdk/Synology.Api.Sdk.csproj -c Release
```

## Architecture

**Request-Response pattern**: Each Synology API endpoint has a sealed Request class (inheriting `RequestBase`) and a sealed Response class (inheriting `ResponseBase`). Requests use `[JsonPropertyName]` attributes for query parameter mapping.

**Core interfaces**:
- `ISynologyApiClient` — The main entry point to access the different Synology APIs (ApiInfo, Auth, FileStation, Foto, FotoTeam).
- `ISynologyApiRequestBuilder` (internal) — Reflects on request objects to build full API URLs with query strings
- `ISynologyApiService` (internal) — Executes HTTP GET requests; `GetAsync<T>` for JSON responses, `GetRawResponseAsync` for file downloads

**DI registration**: `SdkConfigurationExtensions.ConfigureSynologyApiSdkDependencies()` wires up HttpClient with resilience handler, options validation, and configuration binding for `UriBase`.

**Key directories under `src/Synology.Api.Sdk/SynologyApi/`**:
- `Shared/Request/RequestBase.cs` — Base class; all requests set Api, Version, Method, Path in their constructor
- `Shared/Response/` — `ResponseBase`, `RawResponse` (wraps HttpResponseMessage), `ErrorResponse`
- `Auth/`, `FileStation/`, `Foto/`, `FotoTeam/`, `ApiInfo/` — API-specific request/response pairs
- `Helpers/DownloadHelpers.cs` — File download with Content-Disposition parsing

**Constants**: `SynologyApis` holds API endpoint strings, `SynologyApiMethods` holds method name strings.

## Adding a New API Endpoint

1. Add API/method constants to `Constants/SynologyApis.cs` and `Constants/SynologyApiMethods.cs`
2. Create `Request/` and `Response/` classes under a new folder in `SynologyApi/` following existing patterns (sealed class, inherit `RequestBase`/`ResponseBase`, set Api/Version/Method/Path in constructor, use `[JsonPropertyName]` on properties)
3. Add corresponding tests in `tests/Synology.Api.Sdk.Tests/UnitTests/SynologyApiTests/RequestTests/`
4. Document the new API in `Docs/`

## Testing

Uses **TUnit** (not xUnit/NUnit) with **NSubstitute** for mocking. Key differences from xUnit:
- `[Test]` instead of `[Fact]`
- `[Arguments(...)]` instead of `[InlineData]`
- `[Before(Class)]` for class-level setup
- Async assertions: `await Assert.That(value).Contains(...)`

Test base class `RequestTestsBase` provides a pre-configured `SynologyApiRequestBuilder` instance for URL-building tests.

## ConsumerSample

`src/Synology.Api.Sdk.ConsumerSample/` is a console app that exercises the SDK against a real Synology NAS. It demonstrates the full API workflow: query API info, login, perform operations (FileStation search, Foto album browsing, FotoTeam downloads), then logout.

**Configuration**: Requires `appsettings.json` with `UriBase` (ServerIpOrHostname, Port) and `User` (Account, Password) sections. Credentials should be stored via .NET User Secrets (`dotnet user-secrets set "User:Account" "value"` etc.) — the app loads secrets from the assembly's UserSecretsId.

**Typical call flow** (shown in `Program.cs`):
1. `ApiInfoRequest` → discover available API versions
2. `LoginRequest` → authenticate, receive `SynoToken`/`Sid`
3. API calls using `SynoToken` for auth (FileStation, Foto, FotoTeam)
4. `LogoutRequest` → end session

For file downloads, use methods returning `RawResponse` (like `DownloadAsync` or `ThumbnailAsync` on the respective clients) + `DownloadHelpers.DownloadImageOrZipFromFotoApi` or `DownloadHelpers.DownloadImageOrZipFromFileStationApi` instead of the typed endpoints returning JSON.

## Commit Messages

- Start with a concise, imperative subject that describes the change. Use a plain subject such as `Add support for browsing shared photo albums`.
- For multi-part changes, leave a blank line after the subject and summarize the key changes in a `-` bullet list. A subject alone is enough for a simple change.
- Omit all Git trailers, including `Co-Authored-By` and `Signed-off-by`.

## CI/CD

GitHub Actions (`ci.yml`) triggers on version tags (`v*.*.*`). Builds the test project with the .NET 11 SDK and runs tests on .NET 10 and .NET 11, then builds and publishes the NuGet package. Sensitive config uses .NET User Secrets (IDs in csproj files).

## Release Tags

Use a `vMAJOR.MINOR.PATCH` tag. Bump the patch version for fixes, the minor version for backward-compatible features, or the major version for breaking changes.

From this repo, fetch the existing tags and confirm that `origin/main` points to the commit you want to release.

```bash
git fetch --tags origin
git tag --list 'v*.*.*' --sort=-version:refname
git log -1 --oneline origin/main
```

Review the commits from the preceding release tag through `origin/main`. Write an emoji-free plain-text annotation in `tag-message.txt`. Start with `Release vX.Y.Z - Short Release Summary`, add a brief overview, then list the changes in dash bullets under `Key Features & Highlights:`.

```text
Release v2.3.4 - Short Release Summary

Briefly summarize what shipped in this release.

Key Features & Highlights:
- Feature or fix: Describe the change and its impact.
- Dependencies or maintenance: Summarize related updates if applicable.
```

Replace the example version with the selected version in both the annotation and the commands. Create the annotated tag from the message file and review its contents before pushing.

```bash
release_tag=v2.3.4
git tag -a "$release_tag" origin/main -F tag-message.txt
git tag --list --format='%(contents)' "$release_tag"
git push origin "refs/tags/$release_tag"
```

Pushing a tag matching `v*.*.*` starts the workflow that tests, builds, and publishes `Synology.API.SDK` to NuGet.org. Check that the run succeeds in GitHub Actions before publishing the [GitHub release notes](#github-release-notes). [Workflow configuration](.github/workflows/ci.yml)

## GitHub Release Notes

Use the latest pushed release tag as the target and the preceding release tag on the same history as the comparison base. Review the full commit range and inspect the diff so the notes cover all changes that shipped, including fixes, features, dependencies, target frameworks, and documentation. Replace both example tags with the actual tags.

```bash
git fetch --tags origin
previous_tag=v2.3.3
release_tag=v2.3.4
git log --format='%h %s%n%b' "${previous_tag}..${release_tag}"
git diff --stat "$previous_tag" "$release_tag"
```

Use a title in the form `vX.Y.Z - Short Release Summary`. Keep the title and body emoji-free. Use the headings and bold bullet labels in the template and group related changes. Use the package version without the leading `v` in the install command.

When a release contains breaking changes, include `## Breaking Changes` immediately after `## Overview`. Explain what users must change when upgrading, such as target frameworks, configuration keys, or API calls.

````markdown
## Overview

Summarize the release in a short paragraph.

## Breaking Changes

Include this section only when the release contains breaking changes. Describe the impact and the steps to upgrade.

## Key Capabilities

* **Change summary**: Describe the change and its impact.

## NuGet Package

Install this version from NuGet.org.

```bash
dotnet add package Synology.API.SDK --version 2.3.4
```
````

After the NuGet publish workflow succeeds, save the reviewed notes to a Markdown file and publish them using the existing tag. Replace the example title and file path as needed.

```bash
release_title="$release_tag - Short Release Summary"
gh release create "$release_tag" --verify-tag --title "$release_title" --notes-file release-notes.md
```
