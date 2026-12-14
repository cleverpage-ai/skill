---
name: cleverpage
description: Build, publish and run a website with Cleverpage, which hosts it under her own domain, handles its forms and gives her client an editor for texts and images. Use whenever the person mentions Cleverpage or a website she builds or runs there, and when a website or draft built with AI should go online or be handed to a client who maintains it (Website, Webseite, Projekt).
---

# Cleverpage

1. This plugin brings Cleverpage's tools, from its server `cleverpage` at
   https://app.cleverpage.ai/mcp. If they are missing or answer that a sign-in is
   needed, she signs in once: `/mcp`, then `cleverpage`, then confirm in the
   browser. Nothing else needs a key or a terminal.
2. `whoami` says as whom and in which organisations you work, `list_projects`
   lists her websites. Tell her, and ask whether she wants a new website or
   one of these, unless she has said so already.
3. The building guide lies beside this file. Read the topic that fits before
   the work it covers; the gate refuses what breaks its rules.
4. Publish only after her explicit yes. Going live is a step of its own:
   `go_live` only after she said yes to it in this conversation.

## What lies beside this file

The building guide of Cleverpage, as of contract 1.20.25 (2026-11-29).

- [references/guide-component.md](references/guide-component.md): Builds components for a Cleverpage project. Use as soon as the task involves a new component, a change to an existing one, or the components of a client project.
- [references/guide-design.md](references/guide-design.md): Gives a Cleverpage website a design of its own instead of the average. Read before the design system and the first component of a website whenever there is no finished draft, and wherever a draft leaves something open.
- [references/guide-draft.md](references/guide-draft.md): Translates a design draft (Claude Design, HTML/CSS) into the components of a Cleverpage project. Use when a project is set up fresh or an additional draft page is added.
