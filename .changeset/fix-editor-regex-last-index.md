---
'playwriter': patch
---

Reset `lastIndex` before testing regexes in `Editor.list` and `Editor.grep` so reused global or sticky `RegExp` instances do not skip the first match.
