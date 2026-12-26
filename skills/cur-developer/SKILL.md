---
name: cur-developer
description: Author, validate, and publish Casualties Unknown mods, patches, forks, asset packs, translations, and metapacks using CUR v3 declarative recipes. Use for CUR v3 TOML/JSON recipes, install rules, dependency/conflict/replaces declarations, pkgrel revisions, manual sources, local recipe testing, official Cuprum-Store submissions, withdrawals, and third-party CUR v3 static repositories.
---
# CUR developer (v3)

Inspect the upstream release or local project first to determine what files players actually install before drafting a CUR v3 recipe. Read the [CUR v3 specification](references/recipe-v3.md) and [repository policies](references/POLICIES.md) ([中文](references/POLICIES.zh-CN.md)) for the exact rules. Resolve bundled paths relative to this skill directory.

| What the package installs | `package.kind` | Allowed `install[].target` | Starting template |
| --- | --- | --- | --- |
| Original plugin (with optional patchers/config) | `mod` | `plugins`, `patchers`, `config` | [Mod](references/curbuild.example.toml) |
| Separate fix enabled alongside an upstream mod | `patch` | `plugins`, `patchers`, `config` | [Patch](references/curbuild.patch.example.toml) |
| Full edition derived from another project | `fork` | `plugins`, `patchers`, `config` | [Fork](references/curbuild.fork.example.toml) |
| Pure sprites, textures, audio, or data pack | `assets` | `plugins`, `sprites`, `config` | [Assets](references/curbuild.assets.example.toml) |
| Standalone JSON game translation | `localization` | `lang` | [Localization](references/curbuild.localization.example.toml) |
| Pure dependency bundle (no files) | `metapack` | *(none)* | [Metapack](references/curbuild.metapack.example.toml) |

## Core CUR v3 rules

- **Zero scripts, pure file assembly**: CUR v3 never compiles or executes scripts. Declare verified `[[sources]]` (`archive` in `zip`/`7z`/`rar`, or single `file`) and ordered `[[install]]` rules (`strip_prefix`, safe `include`/`exclude` globs with `*` and `**`, `target`, `directory`, `into`, `rename`, `on_conflict`, `policy = "preserve"` for `config`).
- **Package IDs & namespaces**:
  - Official CUR: `cur:<namespace>/<name>`
  - Local recipe testing: `cur:local/<namespace>/<name>` (must omit `[publication]`)
  - Third-party CUR v3 repo: `cur:<repo>/<namespace>/<name>` (`<repo>` cannot be `official` or `local`)
- **Versions & `pkgrel` revisions**: `package.version` is three-part numeric `major.minor.patch`. Use `package.revision` (default `1`) when fixing install rules, dependencies, or metadata without changing the upstream artifact (`1.4.0` → `1.4.0-2`). Never mutate an already published record.
- **Host tiers & Nexus compliance**:
  - Tier 1 HTTPS allowlist: `github.com` (and `release-assets.githubusercontent.com` redirects), `raw.githubusercontent.com`, `thunderstore.io` / `*.thunderstore.io`, `gitlab.com`, `codeberg.org`.
  - Tier 2 public HTTPS hosts require clean HTTPS (no port/query/fragment/credentials), same-host redirects only, and explicit user confirmation in Cuprum's Task Center.
  - **Never** put Nexus CDN or direct-file links (`*.nexus-cdn.com`, `cf-files.nexusmods.com`, `files.nexusmods.com`) in `https` sources. For Nexus Mods or other browser-gated downloads, use `origin = { type = "manual", page_url = "...", filename_hint = "...", note = "..." }` with the exact `sha256` so the user downloads via browser and supplies the file locally.
- **Relations**: `depends` supports CUR IDs, `thunderstore:<Owner>-<Name>`, `bepinex`, `cuprum`, and `cuprum-bridge-protocol` with pacman-style ranges (`>=`, `<`, comma intersection) or exact `@version[-revision]`. Use `optdepends` (`{ requirement, reason }`) for optional add-ons, exact `provides` for compatible forks, `conflicts` (bare ID or range), and `replaces` for explicit replacement.
- **Forks & attribution**: Give an independently published fork its own ID, set `package.fork_of` to the upstream CUR ID or clean HTTPS URL, and honor upstream license and attribution rules.

## Draft and validate locally

1. Pick the matching template and draft a local test recipe using `cur:local/<namespace>/<name>` (omit `[publication]`).
2. Compute the exact lowercase SHA-256 of each source artifact (`sha256sum <file>`). Never invent hashes or rehost third-party mods without permission.
3. Validate with the bundled Python 3.11+ tool:

   ```sh
   python3 /path/to/cur-developer/scripts/recipe.py check my-recipe.toml --local
   ```

4. Test installation directly in Cuprum (**Browse Mods → CUR → Load Local Recipe**) before submitting upstream.

## Submit to official Cuprum-Store

1. Change `package.id` to `cur:<namespace>/<name>` and add `[publication]` with UTC RFC 3339 `published_at`.
2. Place the file at `cur/packages/<namespace>/<name>/<version>.toml` (or `<version>-<revision>.toml` when `revision >= 2`) in a `Cuprum-Store` checkout.
3. From the `Cuprum-Store` root, run:

   ```sh
   python3 cur/snapshot.py check
   ```

4. Stage only the new recipe file for the PR. Keep existing releases and frozen `cur/index.json` untouched. To withdraw a broken version, add a sibling `<version-key>.revoked.json` containing only `{ "revoked_at": "2026-12-20T00:00:00Z" }`. Upload, push, or open a PR only when the user asks.

## Build a third-party CUR v3 repository

Organize recipes under `recipes/<namespace>/<name>/<version-key>.toml` using `cur:<repo>/<namespace>/<name>`, then validate and emit static `catalog.json` + `packages/<namespace>/<name>.json`:

```sh
python3 /path/to/cur-developer/scripts/snapshot.py check --source recipes --repo <repo>
python3 /path/to/cur-developer/scripts/snapshot.py build recipes dist --repo <repo> --revision "$(git rev-parse HEAD)"
```
