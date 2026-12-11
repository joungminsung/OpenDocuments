---
"opendocuments-core": patch
---

Batch LanceDB chunk replacements so each upsert issues one delete instead of a separate delete for every chunk.
