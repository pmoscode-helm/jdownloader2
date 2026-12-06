---
name: version-bump
description: Bump the jdownloader2 Helm chart to a new jlesage/jdownloader-2 image tag, including a check of the upstream release notes for breaking changes and needed chart adaptations, and prepare the release (Chart.yaml, README, CHANGELOG with release sections). Use when the "Helm chart image tag check" CI fails, a new jDownloader image is out, or the user asks for a version bump.
---

# Version bump for the jdownloader2 chart

The scheduled workflow "Helm chart image tag check" (`.github/workflows/update-check.yml`) fails
as soon as Docker Hub has a newer `jlesage/jdownloader-2` tag than `appVersion`. A bump fixes it.

## 1. Find the new image tag

```bash
gh run list --workflow update-check.yml --limit 3
gh run view <run-id> --log-failed | grep "Converting v"
```

The first `Converting vYY.MM.N` line is the newest tag (the log lists tags newest first).
If no run failed, ask the user for the tag instead of guessing.

## 2. Check the image for breaking changes

Read the upstream release notes of **every** release between the current `appVersion` and the new
tag, not just the newest one:

```bash
gh release list -R jlesage/docker-jdownloader-2 --limit 10
gh release view <tag> -R jlesage/docker-jdownloader-2
```

The notes also mention changes of the base image (`jlesage/baseimage-gui`). If a note says
"updated baseimage to vX", check its release notes too:
`gh release list -R jlesage/docker-baseimage-gui` / `gh release view <tag> -R jlesage/docker-baseimage-gui`.

Compare every change with the places where the chart depends on the image:

| Image aspect | Where the chart uses it |
|---|---|
| Environment variables (`MYJDOWNLOADER_*`, `WEB_FILE_MANAGER*`, …) | `templates/deployment.yaml`, `templates/secret.yaml`, `values.yaml` (`myjd`, `webFileManager`) |
| Ports 5800 (web), 5900 (VNC), 3129 (MyJD) | `templates/deployment.yaml` (`containerPort`), `templates/service-*.yaml`, `templates/ingress-web.yaml`, `values.yaml` (`service.*`) |
| Volumes `/config`, `/output` | `templates/deployment.yaml` (`mountPath`), `templates/pvc.yaml`, `values.yaml` (`persistence`) |
| User/permissions (`USER_ID`, `GROUP_ID`, root/non-root, capabilities) | `values.yaml` (`podSecurityContext`, `securityContext`) |
| Health/readiness endpoint on the web port | probes in `templates/deployment.yaml` |
| Supported platforms (architectures) | `Chart.yaml` annotation `artifacthub.io/images` → `platforms` |

Classify the result:
- **Nothing relevant** (only app/dependency updates): continue with a minor bump.
- **New optional feature** worth exposing (e.g. a new env var): may be added to the chart as a
  new value with a default that keeps the current behavior. Propose it, don't add it unasked.
- **Breaking** (env var renamed/removed, port or path changed, new required setting, changed
  user/permissions, data migration): **stop and report to the user** with the relevant release note
  lines and the affected chart files, and propose the adaptation. Don't bump until the user decides.

If the chart needs adaptations:
- Make them in their own commit(s) before the bump commit (`feat:` for new values, `fix:` for
  required adaptations, `feat!:`/`BREAKING CHANGE:` footer if users must change their values).
- Add or adjust tests in `tests/` and document new values in `values.yaml` with `# --` comments
  (helm-docs picks them up).
- Breaking changes for chart users (renamed/removed values, required manual steps) → **major**
  chart version, and describe the migration in the final report so the user can add it to the release.

## 3. Bump the chart

In `Chart.yaml`:
- `version`: new **minor** version (1.12.0 → 1.13.0) for a new image; patch only for chart-only
  fixes; **major** if step 2 found breaking changes for chart users.
- `appVersion`: the new tag, with leading `v` (e.g. `v26.12.1`).
- `annotations.artifacthub.io/images`: same tag in `image: jlesage/jdownloader-2:<tag>`.

Then:

```bash
helm-docs          # regenerates README.md (version badge)
helm unittest .    # all tests must pass
grep -rn "<old-tag>" --exclude-dir=.git --exclude-dir=.cr-release-packages .   # only CHANGELOG may still mention it
```

## 4. Commit the bump (without CHANGELOG)

```bash
git add Chart.yaml README.md
git commit -m "feat: update version to <chart-version> and bump appVersion to <tag>"
```

Keep exactly this message format: the changelog lists it under "Features".

## 5. Generate the CHANGELOG in a separate commit

```bash
task changelog
git diff CHANGELOG.md
git add CHANGELOG.md
git commit -m "docs: update changelog for <chart-version>"
```

Rules learned the hard way:
- **Never amend the changelog into the bump commit.** Amending changes the hash, and the changelog
  entry would then link to a commit that no longer exists. Always use a separate `docs:` commit.
- **The changelog is grouped by release** (`## [jdownloader2-X.Y.Z](...) - date`). Never rewrite it
  into the old flat "Unreleased" list or edit it by hand. `task changelog` passes
  `-B jdownloader2-<version from Chart.yaml>`, so unreleased commits already show up under the
  upcoming release.
- `task changelog` runs `scripts/fix-changelog.py`, which drops duplicate commits (`DROP`) and moves
  entries listed under the wrong release (`MOVE`). Check the diff: the only change should be the new
  release section with the bump commit. If an older entry shows up twice or under the wrong release,
  add its hash to `DROP`/`MOVE` in the script instead of editing `CHANGELOG.md`.
- The release tags must exist locally, otherwise there are no release sections: run
  `git fetch --tags` first.

## 6. Push, then release

- Ask the user before pushing to `main`.
- **Push before releasing.** `task publish` (`cr upload`) creates the tag `jdownloader2-<version>`
  on the remote `main` HEAD. If the bump isn't pushed yet, the tag points to a commit before the
  bump, and later changelogs list the bump under the wrong release (that happened for 1.10.0 and
  1.11.0).
- The user runs `task publish` themselves (it needs the tokens from `.env`). Don't run it.
- Verify CI: `gh workflow run update-check.yml`, then `gh run list --workflow update-check.yml --limit 1`.

## 7. After the release

`task publish` regenerates `CHANGELOG.md` locally. Then:

```bash
git fetch --tags
git rev-parse --short jdownloader2-<version>^{commit}   # should be the docs: commit (or later)
git status --short CHANGELOG.md
```

`CHANGELOG.md` should be unchanged. If it shows changes, run `git diff`. Discard it only if the
committed version is correct; ask the user before discarding uncommitted changes.
