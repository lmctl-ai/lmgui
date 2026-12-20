# lmgui agent guide

## Relationships

```repo-map
repo: lmctl-ai/lmgui
dependents: lmctl-ai/lminstall
```

Distribution-only repo for lmgui (formerly guiauto): the public README and the release builds (`lmgui-*` and the
old `guiauto-*` archive names, `SHA256SUMS`), copied from the private lmctlhq/lmgui by cloudop's release mirror.
Closed source: no code here; public use is a free preview. It contains only `README.md`, `LICENSE` (the proprietary preview license, owner 2026-12-20; do not change it) and this file; no build or tests. No THIRD_PARTY_NOTICES.md: the builds bundle no third-party code (Windows: MSVC with the static runtime and system libraries only; Linux: system libraries linked dynamically). Add one if a build starts bundling any.

- Do not commit binaries or secrets; artifacts go in GitHub releases (the mirror publishes them; do not upload by hand).
- The old names (guiauto, lmctl-ai/guiauto-dist, guiauto-* assets) keep working until the owner retires them: do not
  remove them from the README.
- No force-push. Docs-only commits carry `[skip ci]`.
