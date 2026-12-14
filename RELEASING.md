# Releasing rc

This page is for maintainers. To build rc or open a pull request, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Make a release

A release starts from a tag on `main`. The tag must be `vMAJOR.MINOR.PATCH`, for example
`v0.7.0`; other tags, such as `v0.7.0-rc.1`, do not make a release.

```bash
git checkout main && git pull
git tag -a v0.7.0 -m "rc v0.7.0"
git push origin v0.7.0
```

The tag starts `.github/workflows/release.yml`. It:

1. builds rc with `scripts/release-package.py` for Linux and macOS, on amd64 and arm64. It makes
   a `.tar.gz` archive for each, `.deb` and `.rpm` packages for Linux, the Homebrew formula
   `rc-cli.rb`, and `SHA256SUMS`;
2. publishes a GitHub release for the tag with these files and notes generated from the merged
   pull requests;
3. sends a `rc-cli-release-published` event to
   [homebrew-tools](https://github.com/runtimeconditions/homebrew-tools) and
   [packages](https://github.com/runtimeconditions/packages), which then publish the new version
   for Homebrew and for apt, dnf and yum.

Step 3 runs in the `package-distribution` environment and needs its
`HOMEBREW_REPO_DISPATCH_TOKEN` secret. If that step fails, the GitHub release is already out:
re-run the failed job from the Actions tab.

If a tag has no release, for example because the build failed, run `release.yml` by hand on
that tag (**Actions → Release → Run workflow**, then pick the tag). It stops if the tag already
has a release.

## Go profiler updates

rc links the Go profiler, so a new go-rc-profiler release reaches users only through a new rc
release. This is automated, and starts only when go-rc-profiler publishes a release: merges to
its main branch alone change nothing here.

1. When go-rc-profiler publishes a stable release, its release workflow sends a
   `go-profiler-release-published` repository_dispatch event to this repository, and that
   starts `bump-go-profiler.yml`. Nothing polls for releases. The workflow always moves to the
   newest release (the highest `vMAJOR.MINOR.PATCH`; prereleases are ignored), so a patch to
   an older line is proposed only when the workflow is run by hand with its tag. It can also be
   run by hand without a tag. A run that fails is not tried again by itself: re-run it from the
   Actions tab, or run the workflow by hand.
2. It checks the release archives against the release's `checksums.txt`, updates `go.mod`,
   `go.sum` and `distribution/components.lock.yaml`, opens a pull request from the
   `automation/bump-go-profiler` branch, and starts CI on it. There is only ever one such pull
   request: a newer release replaces its commit. If rc needs changes for the new profiler, push
   them to that branch; the workflow then stops changing it.
3. When that pull request merges, `tag-go-profiler-bump.yml` tags the merge commit with the next
   patch version and starts `release.yml` on the tag. The release includes everything merged to
   main since the last one, so if main has changes that need a minor or major version, release
   those by hand first or hold the pull request.

To skip a release, close its pull request without merging; the next release opens a new one, and
running the workflow by hand with the tag proposes the skipped one again. A release built against
another core profile schema is not bumped automatically, because rc's core schema version changes
with it; the workflow fails and says so.

The workflows here use only the default `GITHUB_TOKEN`, so they need no secret of their own. The
event comes from go-rc-profiler, which needs a token that may send it (see its README.md); if
that token is missing, no pull request opens until someone runs `bump-go-profiler.yml` by hand.
The event starts only a workflow that is on `main`, so after this workflow first lands on `main`,
run it once by hand to pick up any release published before.
Two things follow from using `GITHUB_TOKEN` here:

- **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**
  must be on, or the pull request cannot be opened.
- A push or tag made with `GITHUB_TOKEN` does not start other workflows, so the workflows start
  `ci.yml` and `release.yml` themselves. To run CI on the bump branch again, use
  **Actions → CI → Run workflow** on it. If a merged bump was not tagged, run
  `tag-go-profiler-bump.yml` by hand; if a tag has no release, run `release.yml` by hand on the
  tag.
