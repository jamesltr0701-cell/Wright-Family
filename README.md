# Wright Family

<p align="center"><img src="docs/assets/wright-family-hero-banner.png" alt="Wright Family — seven filmmaking skills" width="100%"></p>

[简体中文](README.zh-CN.md)

> A film crew, built for the age of AI. **You direct.**

A guest hands back a key. The night clerk sees **407** and keeps folding a towel. The guest realizes she knows that room. When should the audience see the number?

That one choice shapes the dialogue, the camera position, a cuff, the turn of a key tag and the cut. Start wherever the scene needs work. Each skill installs independently.

## One scene, seven departments

| Skill | Department | In this scene | Package |
|---|---|---|---|
| **[Playwright](https://github.com/jamesltr0701-cell/Playwright)** | Screenwriting | Write the check-out scene. The clerk recognizes the number and carries on folding a towel. Let the guest notice. No explanatory dialogue. | [`$playwright`](https://github.com/jamesltr0701-cell/Playwright/tree/main/skill/playwright) |
| **[Castwright](https://github.com/jamesltr0701-cell/Castwright)** | Casting, wardrobe and character boards | Explore the night clerk. I want to recognize her from her rolled cuff before I see her face. Give me a Compact study and a separate portrait as prompts only. | [`$castwright`](https://github.com/jamesltr0701-cell/Castwright/tree/main/skill/castwright) |
| **[Scoutwright](https://github.com/jamesltr0701-cell/Scoutwright)** | Locations and camera positions | Can we see the guest at the door, shoot both sides of the exchange and keep the number out of the mirror? Check the selected lobby photo first. | [`$scoutwright`](https://github.com/jamesltr0701-cell/Scoutwright/tree/main/skill/scoutwright) |
| **[Propwright](https://github.com/jamesltr0701-cell/Propwright)** | Props, hands and mechanisms | The guest offers the key with 407 facing the clerk. What can we read over the guest’s shoulder? Check the thumb and the reverse angle. | [`$propwright`](https://github.com/jamesltr0701-cell/Propwright/tree/main/skill/propwright) |
| **[Framewright](https://github.com/jamesltr0701-cell/Framewright)** | Shot design and prompt compilation | Plan the handoff in three shots. Keep 407 hidden until the clerk turns the tag. Show me the cut points before writing video prompts. | [`$framewright`](https://github.com/jamesltr0701-cell/Framewright/tree/main/skill/framewright) |
| **[Slatewright](https://github.com/jamesltr0701-cell/Slatewright)** | Production coordination and preflight | Compare the approved lobby and key tag with the actual inputs for shot two. Report missing references or a model mismatch. Do not submit. | [`$production-orchestrator`](https://github.com/jamesltr0701-cell/Slatewright/tree/main/skill/production-orchestrator) |
| **[Cutwright](https://github.com/jamesltr0701-cell/Cutwright)** | Footage review, selects and rough cuts | The tag flips too early in take two, but the clerk’s glance is perfect. Can we keep the glance? Show the usable range and where the sound can bridge. | [`$cutwright`](https://github.com/jamesltr0701-cell/Cutwright/tree/main/skill/cutwright) |

## Try one skill

For example, install Castwright in Codex. Both Character Board layouts are included.

```text
$skill-installer install the skill from https://github.com/jamesltr0701-cell/Castwright/tree/main/skill/castwright
```

Open a new conversation and try this.

```text
$castwright Explore the night clerk. I want to recognize her from her rolled cuff before I see her face. Give me a Compact study and a separate portrait as prompts only.
```

## What stays with the director

Pass on the selected version and what it controls. Choosing a cuff leaves casting open. If the lobby mirror suggests a better reveal, change the blocking and revisit the affected shots. Generation, spending and publication each need authorization.

Slatewright keeps the command `$production-orchestrator`. The legacy `$character-board` and `$character-board-classic` installs live in Castwright.

© 2026 Tairan Li · [License](LICENSE) · [Notice](NOTICE) · See each repository for its own terms.
