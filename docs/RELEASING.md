# Versioning and releasing Zeo

Zeo has a version of its own. Until 2026-10-05 every package was `0.1.0_p<date>`: the
date named the Zed snapshot underneath, `-rN` moved with every patch change, and nothing
told a user what changed between two installs. Since then the version says what Zeo
changed, and [`../CHANGELOG.md`](../CHANGELOG.md) says how.

## The package version

```
app-editors/zeo-<X.Y.Z>_p<YYYYMMDD>[-rN]
                 │        │          └── packaging only: no Zeo behaviour changed
                 │        └───────────── the date of the packaged Zed snapshot
                 └────────────────────── Zeo's version (Semantic Versioning 2.0.0)
```

The snapshot stays in the version because Portage orders on it: `zeo-0.1.1_p20261004`
sorts above every `0.1.0_p…`, and a snapshot bump inside one Zeo version still sorts
above the one before it.

## Which part moves

| The change | Version | Changelog |
|---|---|---|
| A new user-visible capability — a patch added, or one that does something new | **minor**: `0.1.1` → `0.2.0` | an entry under `Added` or `Changed` |
| A fix to behaviour Zeo already had | **patch**: `0.1.1` → `0.1.2` | an entry under `Fixed` |
| A snapshot-only bump — the autoupdate moved `_pYYYYMMDD`, the series refreshed with no behaviour change | **none**: `X.Y.Z` stays, `-rN` resets | no entry |
| A packaging change — dependencies, `src_install`, a patch reformatted without changing what it does | **`-rN`** only | no entry |
| Breaking a setting, a keybinding or saved state a user relies on | **minor** while Zeo is `0.x`, **major** after `1.0.0` | an entry, saying what to do |

`-rN` is reserved for changes a user cannot observe. A patch that changes behaviour moves
`X.Y.Z` even when it is one line; that is what keeps the changelog complete.

Several changes can share one version: open the section under `## [Unreleased]` as they
land, and rename it to `## [X.Y.Z] — YYYY-MM-DD` when the package is cut.

## The changelog

[`CHANGELOG.md`](../CHANGELOG.md) follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/):
newest first, one `## [X.Y.Z] — YYYY-MM-DD` heading per version, its changes under
`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` or `Security`. An entry is written
for a user — what they will see — and names the downstream patch it comes from
(`(patch 0036)`), whose header carries the reasoning.

**The heading is load-bearing.** `zeo-patches/scripts/check-changelog.sh` looks for a
line starting `## [X.Y.Z] — ` (an em dash) for the packaged version, and
`zeo-patches/scripts/check-sync.sh` runs it, so `bump.sh` and `status.sh` report a
version with no section as drift. A mention in prose, a code block or an `###` heading
does not count.

## Cutting a version

1. Write the section in `CHANGELOG.md` and commit it in this repository.
2. In `zeo-patches`, move the series: `git mv patches/zeo-<old PF> patches/zeo-<new PF>`.
3. `bash scripts/check-sync.sh` — the changelog check must pass before anything else moves.
4. In the overlay, as the last edit: rename the ebuild, update the `["app-editors/zeo"]`
   entry's `version` in `.autoupdate/packages.toml`, run `scripts/sync-overlay.sh`, and
   commit with a pathspec. The overlay is committed and pushed by its autoupdate within
   the hour — see the workspace's `CLAUDE.md`.

`zeo --version` prints the package version (`RELEASE_VERSION` is the ebuild's `PV`), and
so does the in-app About since 0.2.1 (patch `0047`): `X.Y.Z` in its heading, the whole
`PV` under "Version". Zed's upstream version stays in a row of its own, "Zed", and is
never replaced — extensions check compatibility against it.

## Releasing `zeo-bin`

A `zeo-bin` release is a GitHub release of `zeo-workspace/zeo` tagged **`v<PVR>`** —
`v0.1.1_p20261004`, or `v0.1.1_p20261004-r1` — which is the name the `zeo-bin` ebuild's
`SRC_URI` expects. The build is `zeo-patches/scripts/release-portable.sh <PF>`, which
compiles in a Debian 12 container and packages `zeo-bin` together with the portable
packages. That `zeo-bin` carries no `zeo-browser-host`, which is why the ebuild has no
`browser-extension` flag. `release-zeo-bin.sh <PF>` is the Gentoo-host build used up to `-r1`:
it writes a tarball with the same name and different bytes, so never publish its output.
Both scripts refuse, before building, a version whose changelog section is missing, and
`PROVENANCE.txt` names the Zeo version.

The release body is that version's section, taken from this file rather than rewritten:

```bash
zeo-patches/scripts/changelog-notes.sh <PF>    # the section's body, without its heading
gh release create v<PVR> -R zeo-workspace/zeo --verify-tag -t "Zeo <PVR>" \
    -F <(zeo-patches/scripts/changelog-notes.sh <PF>) <assets…>
```

`make-bin-release.sh` prints the full sequence once the tarball is written. Publishing is
a human step each time.

## Building for macOS (arm64, not yet released)

There is no Mac here, and the Xcode/SDK licence keeps the SDK on Apple hardware, so the
macOS build is the one step that runs remotely: this repository's
`.github/workflows/macos-build.yml`, dispatched by hand, never on push (hub
`docs/ZEO-PLATFORMS-PROPOSAL.md`, M3). Everything before it runs here:

```bash
zeo-patches/scripts/darwin-check.sh <PF> --platform macos   # after test.sh: the macOS selection type-checks
zeo-patches/scripts/release-macos.sh <PF> --kekkai <prepared kekkai tree>
```

`release-macos.sh` stages `zeo-src-<PVR>-macos.tar.gz` -- the Zed tree with the macOS patch
selection, kekkai's tree, `release/macos/build.sh` and its pinned inputs -- and prints its
sha256. Uploading it, and dispatching the workflow with its URL and that sha256, are two
publications, each asked for. The workflow builds, tests and bundles (unsigned, ad hoc), and
leaves `Zeo-<PVR>-aarch64.dmg`, the kekkai binary, `build-info.txt` and `SHA256SUMS` as an
artifact with a provenance attestation. Promoting them to a release is a later, separate
step, and the first DMG is published only after a person with a Mac has run it (M4).
