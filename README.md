# mine

Claude Code skills, vendored into `.claude/skills/` (one folder per skill, so Claude Code discovers them automatically when working in this repo).

| Source | Commit | Skills |
|---|---|---|
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 952435f | `taste-skill` (design-taste-frontend) |
| [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills) | 6e83444 | 19 skills (docx, pdf, pptx, xlsx, frontend-design, skill-creator, mcp-builder, …) |
| [mengto/skills](https://github.com/mengto/skills) | 6876164 | 246 skills (3d, web-design, ui, game-development, illustration, media, video-editing, workflow, codex) |

Licenses for each source are in `licenses/`. Note: Anthropic's docx/pdf/pptx/xlsx skills are source-available, not open source — see their own `LICENSE.txt`.

To use these globally (in every project), copy the folders into `~/.claude/skills/`.
