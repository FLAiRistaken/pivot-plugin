# CHECKPOINT: pivot-plugin

**Updated:** 2026-11-28 (state read from git and gh on this date, not from a build run).
**Released:** `v0.9.0` (GitHub Release, 2026-10-18) = `d1abcbd` on `main`. `pom.xml` is `0.2.0-SNAPSHOT`; `release-tag.yml` overwrites it from the tag.
**`develop`:** `c0759bf` (2026-11-09), 8 commits ahead of `main`, unreleased. Tooling and CI only, no plugin source change: PR CI (`mvn verify` on Java 8, fixed 5 test errors), SECURITY.md, `.gitleaksignore`, token-savior config. Chunk profiling, batch ids and bounded shutdown are already in v0.9.0.
**Open PRs:** none. **Other remote branches:** none beyond `main` and `develop`.
**Gate seen:** none this session (docs-only change; `mvn` was not run).

## Open issues (all labelled `phase:QA-1` unless noted)

- #144 audit what TPS_SAMPLE, SERVER_INFO and TICK_PROFILE send against the McStats metric set
- #143 plugin ready for public marketplaces (no-key start, quiet failure, off switch, no upsell)
- #138 Folia support (feature); #137 route scheduling through one helper (Folia-ready)
- #136 `plugin.yml` `api-version: '1.20'` likely blocks loading on 1.13 to 1.19 (bug)
- #133 act on the plugin modernisation findings

## Next

Decide from Joe's look. `develop` has no plugin changes since v0.9.0, so there is nothing to release yet.

## Not confirmed

- Whether `develop` builds and passes today: not run here.
- Whether the plugin has been run on a real server since v0.9.0.
- Which of the open issues Joe still wants; the list is from `gh issue list`, not from him.
