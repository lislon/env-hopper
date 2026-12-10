---
'@env-hopper/mcp': patch
---

`get_url` names the other apps when `app` matched only through an alias and another app has a page that takes the same params, so an agent that guessed a generic alias (such as one shared word for two similar UIs) sees that a second app could answer. Picks by slug or name, and alias picks with no rival, still return no options.
