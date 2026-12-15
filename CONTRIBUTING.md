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

## Pull Requests

We actively welcome your pull requests.

1. Fork the repo, with your fork as `origin` and the official repository as `upstream`.
2. Create your branch from `upstream/master` and push it to `origin`.
3. Raise a pull request from your fork to upstream `master`.

## License

By contributing to the Aquarius Examples repo, you agree that your contributions will be licensed
under its [Apache 2.0 license](LICENSE.txt).
