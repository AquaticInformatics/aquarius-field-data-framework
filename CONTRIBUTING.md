# CONTRIBUTING

Contributions are always welcome, no matter how large or small. Before contributing,
please read the [code of conduct](CODE_OF_CONDUCT.md).

## Releases

GitHub Actions builds and tests pull requests and pushes to `master` without
publishing. These builds produce `0.0.0-ci.<run-number>` packages and the release
assets as workflow artifacts.

To release, push an unused `vMAJOR.MINOR.PATCH` tag on a commit already merged
to upstream `master`. Here, `origin` is your personal fork and `upstream` is
`https://github.com/AquaticInformatics/aquarius-field-data-framework.git`. For example:

```powershell
git fetch upstream master
git tag v26.3.4 <commit-sha>
git push upstream v26.3.4
```

The tag is the only release version source. For a new quarter, choose a tag such
as `v26.4.0`, followed next quarter by `v27.1.0`. No version file or bump job is
needed. Each tag builds and tests before publishing. Release tags must be pushed
to `upstream`, not your fork.

Before the first release, configure a NuGet trusted publishing policy for owner
`AquaticInformatics`, repository `aquarius-field-data-framework`, workflow filename
`build.yml`, and environment `nuget`. Scope it to `Aquarius.FieldDataFramework`.
The policy must belong to an account or organization that owns the package.
The workflow uses NuGet user `OpenSourceAquatics`; set the GitHub Actions variable
`NUGET_USER` if the policy uses a different username.

Create the GitHub environment `nuget` and restrict its deployment tags to `v*`.
Disable both old AppVeyor projects and replace any required AppVeyor status checks
with the GitHub Actions `build` check before merging this migration. Revoke the
old publishing API key in NuGet; deleting the AppVeyor configuration does not
revoke it.

The workflow publishes the package using short-lived OIDC credentials and creates a GitHub
release containing the package, framework library, tools, service, and both
.NET Framework and .NET 10 plugins. No stored NuGet API key or additional GitHub
token is required. If publishing fails after tagging, rerun the failed jobs to
retry the same version rather than moving the tag.

## Pull Requests

We actively welcome your pull requests.

1. Fork the repo, with your fork as `origin` and the official repository as `upstream`.
2. Create your branch from `upstream/master` and push it to `origin`.
3. Raise a pull request from your fork to upstream `master`.

## License

By contributing to the Aquarius Examples repo, you agree that your contributions will be licensed
under its [Apache 2.0 license](LICENSE.txt).
