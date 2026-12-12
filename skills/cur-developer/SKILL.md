---
name: cur-developer
description: Classify, package and publish Casualties Unknown BepInEx mods, patches and forks for Cuprum User Repo (CUR). Use for cuprum.toml, dependency and compatibility declarations, release ZIP checks, CUR v2 submissions and withdrawals.
---
# CUR developer

Inspect the project and identify what players install before creating a manifest. Read the [manifest reference](references/manifest-v1.md) and [repository policies](references/POLICIES.md) for the applicable rules. Resolve bundled paths relative to this skill directory.

| What the author ships | Category | Starting template |
| --- | --- | --- |
| Their own plugin, possibly using shared libraries | `mod` | [Mod](references/cuprum.example.toml) |
| A separate fix, often enabled alongside the original | `patch` | [Patch](references/cuprum.patch.example.toml) |
| A full edition derived from another project's source | `fork` | [Fork](references/cuprum.fork.example.toml) |

Keep the existing package ID for updates to the author's own release. Give an independently released fork its own ID, set `fork_of` to the original CUR ID or HTTPS source URL, and check redistribution terms and attribution. For a Patch that needs its original, include only the patch and its resources in the ZIP and list the original in `dependencies` if it has a CUR package. Document external prerequisites and tested versions in the description.

Declare the version or range actually tested. Use an exact `provides` entry only when mods requiring that upstream version work with the fork. Declare `conflicts` by unversioned CUR ID when two packages cannot be enabled together.

## Prepare and check the ZIP

1. Adapt the matching template to create `cuprum.toml`. Verify the package ID, version, source, license and compatibility. Remove example relationships that do not apply.
2. Use the project's build system. Put the compiled plugin and necessary resources under `BepInEx/plugins/`. Include required license and attribution files. An optional root `cuprum.toml` must match the project manifest.
3. Run the bundled `scripts/entry.py` with Python 3.11+. Use the actual release URL and UTC publication time for submissions. For a local check before upload, use an example URL and timestamp and regenerate after release.

   ```sh
   python /path/to/cur-developer/scripts/entry.py cuprum.toml bag-search.zip \
     https://github.com/alice/bag-search/releases/download/v1.0.0/bag-search.zip 2026-12-08T00:00:00Z
   ```

## Prepare the submission

Use the current [Cuprum-Store publishing instructions](https://github.com/Cuprum-Unknown/Cuprum-Store/tree/main/cur). Run the Store copy of `cur/entry.py` with the exact uploaded ZIP and `--output-root <scratch directory>`, then copy its `cur/packages/<namespace>/<name>/<version>.json` into the checkout. From the Store root, run `python cur/snapshot.py check`. Stage only the new release record for the PR. Keep existing releases and `cur/index.json` intact. Upload, push or open a PR only when the user requests those actions.

For a correction, prepare a new version. For withdrawal, follow the current Store policies and preserve the release record. Report security or privacy issues privately.
