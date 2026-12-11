---
name: cur-developer
description: Prepare and validate Cuprum User Repo v1 packages, build manifests and ZIPs, generate index entries, and prepare fork or withdrawal submissions for Casualties Unknown mods.
---
# CUR developer

Use this skill when packaging or maintaining a mod for Cuprum User Repo (CUR). Read [Manifest v1](references/manifest-v1.md) and [repository policies](references/POLICIES.md) before editing. All relative paths in this skill resolve from the directory containing SKILL.md, not the mod project's current directory.

## Workflow

1. Inspect the mod project and establish its stable CUR ID, version, category, source and redistribution license. Copy [the manifest example](references/cuprum.example.toml) to the project root as cuprum.toml, adapting fields to the project. Ask if ownership or redistribution rights are unclear.
2. Build using the project's existing build system. Stage the compiled plugin and resources in BepInEx/plugins/ inside the ZIP; include permitted license files and an optional matching manifest. Do not include game binaries or secrets.
3. Use the bundled Python 3.11+ script scripts/entry.py to validate the manifest and ZIP and calculate SHA-256. Run it with absolute paths where necessary. Example (substitute actual paths and publication details):

   ```sh
   python /path/to/cur-developer/scripts/entry.py cuprum.toml package.zip \
     https://github.com/OWNER/REPO/releases/download/TAG/package.zip 2026-12-08T00:00:00Z
   ```

   The script prints JSON. It neither uploads files nor edits the index. Before publication, an intended URL and timestamp can be used for a local validation run; regenerate with real details after upload.
4. To prepare a submission, obtain a current checkout of https://github.com/Cuprum-Unknown/Cuprum-Store and read cur/README.md and cur/manifest-v1.md. Prefer its current entry.py and check_index.py if the bundled snapshot differs. Verify actual hosted bytes and publication time. Append the generated object to releases in cur/index.json without changing existing records. Validate with the Store tool against the original index. Prepare a PR; do not publish or merge without authorization.
5. For a fork, use an independent ID, upstream CUR ID or HTTPS source URL in fork_of, and preserve attribution. Declare exact provides only when tested compatible; declare conflicts by actual unversioned ID when coexistence is unsafe. Independent patches may depend on the original. Neither category nor fork_of automatically creates dependencies.
6. To withdraw, prepare a change adding publication.revoked_at, using an RFC 3339 timestamp no earlier than publication. Do not delete records, alter other metadata, or claim withdrawal uninstalls existing packages.

For package dependencies, prefer an exact `cur:namespace/name@x.y.z` if only one version was tested. Use the [manifest reference](references/manifest-v1.md#dependency-versions) for tested ranges and the reserved Cuprum and Bridge protocol dependencies. Before submitting anything using the new syntax, verify the compatible client rollout and current Store validation; older clients reject an entire index that contains a range.

Do not invent support for Lua CLI, Developer Mode, development package storage, preloaded patchers, default configuration merging or .pacnew, or local installation from a manifest. Do not claim automatic registry upload or release creation by entry.py.
