---
name: unignore
description: Use this skill whenever the user wants Zest to stop ignoring, re-include, unmute, or resume collecting Codex activity for the current folder or a specific folder.
metadata:
  short-description: Unignore a Codex folder
---

Run the `unignore` MCP tool. It takes the folder off the ignore list of every Zest plugin on this computer.

If the user gave a folder path, pass it as `folderPath`. Otherwise let the tool resolve the active Codex folder.

Respond in this dashboard format:

```md
**Zest: Unignore**

Status: Unignored | Still ignored | Blocked

- Folder: ...
- Ignored folders: ...
- Collection: ...
- Reason: ...        # Include only when blocked.
- Next step: ...     # Include only when there is an action to take.
```

If the result still says `ignored: true`, a folder above it is on the list, or `notice` names a file that can't be changed: say which. Otherwise summarize which folder is no longer ignored and mention the current ignored folder count.
