# CUR v1 manifest reference

Root `cuprum.toml` contains only `[package]` and optional `[package.relations]`.
Unknown fields are rejected. Required strings:

| Field | Rule |
| --- | --- |
| id | `cur:namespace/name`; each part 1–48 lowercase ASCII letters/digits, internal hyphens allowed. |
| version | Three decimal u32 components, no leading zeros, prefixes, prerelease or build suffix. |
| name, license | Nonempty trimmed strings, at most 128 UTF-8 bytes; no controls. |
| category | mod, patch or fork. |
| source | HTTPS source URL, without credentials, explicit non-default port, query or fragment. |
| fork_of | Optional except for fork; upstream CUR ID distinct from own ID, or HTTPS source URL. |
| description | Optional CommonMark text, at most 16 KiB UTF-8, no control characters except CR/LF/tab. |

Use headings, lists, emphasis, quotations, code, HTTPS links and Markdown images.
Raw HTML is literal text, not active markup; scripts and CSS are not supported.
Images currently load only on click from raw.githubusercontent.com as PNG, at most 2 MiB and 2048×2048 pixels; a full 64-file cache refuses new entries. Other images retain their alt text.
Descriptions are untrusted display metadata, not installation instructions.
Omit description for old packages; schema_version remains 1.

## Dependency versions

`dependencies` accepts a valid CUR ID (`cur:namespace/name`) or an exact reserved
name (`cuprum` or `cuprum-bridge-protocol`), followed by one of:

- Nothing: any version, such as `cur:alice/inventory-api`.
- `@x.y.z`: an exact version, such as `cur:alice/inventory-api@1.0.0`.
- One or more comparators, such as `cur:alice/inventory-api>=1.0.0,<2.0.0`.

Use `=`, `<`, `<=`, `>` or `>=` with the same numeric version syntax as `version` above.
Commas mean AND. No whitespace, wildcards, `^`, `~` or `||`. RESOLVO intersects all
requirements for each target. Cuprum records actual selected package versions,
not the range expressions.

`cuprum` is the running app’s numeric release triplet; `cuprum-bridge-protocol`
is the compiled Bridge protocol version expressed as `major.minor.0`. These are
virtual dependencies, not packages, and the versions do not come from profiles,
the Store index or actions configuration. For example, a Bridge release may use:

```toml
dependencies = [
  "cuprum>=0.1.0,<0.2.0",
  "cuprum-bridge-protocol>=1.0.0,<2.0.0",
]
```

Adjust the bounds to the app releases and protocol versions actually supported.
Compare against the protocol supported by the target Cuprum client, not the Bridge
DLL package version. These declarations do not replace DLL/layout validation or
runtime protocol checks.

`provides` still accepts only exact `cur:namespace/name@version` aliases;
`conflicts` still accepts only unversioned actual CUR IDs. Each array has at most
64 distinct entries. A package may not provide or conflict with itself.
Explicit installation always selects the real identity; only enabled or explicitly
requested providers can satisfy aliases. A fork has a separate identity and may
provide and conflict with its upstream.

## Index and publishing

The index object contains schema_version (1) and releases (array). Each release
has package (the manifest table) and publication (artifact, sha256, published_at,
optional revoked_at). Artifact is an HTTPS public GitHub Release ZIP URL.
SHA-256 is 64 lowercase hexadecimal digits. Timestamps are RFC 3339; entry.py
accepts UTC timestamps with second precision. Revocation cannot predate publication.
The pair (id, version) is unique, immutable; only adding revoked_at is allowed.

ZIP: BepInEx/plugins/ with at least one DLL, optional root cuprum.toml matching
the source manifest, README.md, LICENSE or LICENSE.txt. No config defaults,
patchers, scripts outside the supported layout, symlinks or traversal.
ZIP ≤1 GiB, ≤4096 members, ≤2 GiB total expanded, ≤512 MiB per file.
The legacy two-DLL CuprumBridge layout is reserved for that package.
No local CUR manifest installation, Lua CLI or developer mode.

Compatibility direction: updated clients read old v1 indexes. Older clients
with strict unknown-field rejection cannot read entries containing description.
Older clients with exact-only dependency parsing also reject the entire index if
any entry contains a range. Do not add entries using the new dependency syntax
to the public index before compatible clients have rolled out. Continue using
actual CUR IDs with `@` exact versions if old clients must read the index. Do not
add descriptions until clients that support them are ready either.
PR CI validates base immutability and fetches new public ZIPs to verify hash
and supported layout; reviewers must still assess licensing and code safety.

For moderation and submission requirements, see the [repository policies](POLICIES.md) ([简体中文](POLICIES.zh-CN.md)).
