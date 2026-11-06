---
name: Git release safety
description: Preserve clean submission history without exporting local checkpoints or private runtime artifacts.
---

Review outgoing commit objects, not just the current working tree, before pushing.
Use an explicit file allowlist for submission releases. Preserve unpublished
checkpoints on a local safety branch when exporting a clean release on top of
the reviewed remote integration tip.

**Why:** Platform checkpoints have included generated workspace asset metadata,
and earlier local-only history contained credentials that were subsequently
rotated. A clean current tree does not make all local ancestry suitable to share.

**How to apply:** Never push all branches or mirror the repository. Keep safety
branches local, avoid force pushing shared history, and leave local main and
teammate branches unchanged. Credential scans must emit booleans or sanitized
findings, never secret values, fragments or reusable hashes.
