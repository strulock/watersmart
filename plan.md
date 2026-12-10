# Plan — watersmart

Fork of [wbyoung/watersmart](https://github.com/wbyoung/watersmart), a Home
Assistant integration for WaterSmart utility portals. Workflow changes here
diverge from upstream, so prefer small ones, and offer upstream anything
generally useful.

## CI today

- `pytest.yml` (push and PR to `main`, nightly): tests, coverage validated by
  `.github/validate_coverage.py`; nightly also runs against upgraded
  dependencies.
- `lint.yaml` (push and PR, nightly): `pre-commit run -a`.
- `validate.yml` (hassfest / HACS), `commitlint.yaml`, `pr-lint.yaml`,
  `release-drafter.yaml`, `stale.yaml`.
- `release.yaml` on a published release: sets the manifest version, zips the
  integration and attaches it. It runs no tests.

## CI and repo gates (recommended 2026-12-10)

- [ ] **Gate the release zip.** Add the test and lint steps as a job that the
      release job `needs`, or cut releases only from a green `main`. The ruleset
      below makes that the default.
- [ ] **Update `release.yaml`'s actions.** `actions/checkout@v3` runs on a
      retired Node runtime, `svenstaro/upload-release-action@v1-release` is old,
      and `home-assistant/actions/helpers/version@master` tracks a branch.
      Update them and pin to commit SHAs.
- [ ] **Ruleset on `main`** requiring Pytest, Lint and Validate, with an admin
      bypass (free on a public repo).
- [ ] **Dependabot.** There is no `dependabot.yml`: add `pip` and
      `github-actions`, and turn on Dependabot security updates.
- [ ] **Decide how this fork tracks upstream.** If you sync from
      wbyoung/watersmart, keep CI changes in separate commits so the syncs stay
      clean.
