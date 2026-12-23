# Upstream skill sources

This repository includes selected skills copied from upstream repositories. Review upstream changes and licenses before redistributing.

| Skill | Upstream source |
|---|---|
| grill-me | https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me |
| grilling | https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling |
| brainstorming | https://github.com/obra/superpowers/tree/main/skills/brainstorming |
| writing-plans | https://github.com/obra/superpowers/tree/main/skills/writing-plans |
| executing-plans | https://github.com/obra/superpowers/tree/main/skills/executing-plans |
| systematic-debugging | https://github.com/obra/superpowers/tree/main/skills/systematic-debugging |
| test-driven-development | https://github.com/obra/superpowers/tree/main/skills/test-driven-development |
| verification-before-completion | https://github.com/obra/superpowers/tree/main/skills/verification-before-completion |
| requesting-code-review | https://github.com/obra/superpowers/tree/main/skills/requesting-code-review |
| receiving-code-review | https://github.com/obra/superpowers/tree/main/skills/receiving-code-review |
| subagent-driven-development | https://github.com/obra/superpowers/tree/main/skills/subagent-driven-development |
| dispatching-parallel-agents | https://github.com/obra/superpowers/tree/main/skills/dispatching-parallel-agents |
| using-git-worktrees | https://github.com/obra/superpowers/tree/main/skills/using-git-worktrees |
| writing-skills | https://github.com/obra/superpowers/tree/main/skills/writing-skills |

## Runtime notes

- These files are project-scoped Codex skills under `.agents/skills/`. Pull the repository locally and open the repository root in Codex.
- A skill is instructions, not a runtime. The macOS computer-use skill does not itself grant screen, mouse, keyboard, or browser access.
- To use desktop control, enable the supported Computer Use capability/plugin in the ChatGPT desktop app and grant macOS Screen Recording and Accessibility permissions when prompted. Review allowed apps and require confirmation before sending, publishing, purchasing, deleting, or submitting anything.
- Browser automation likewise needs a browser runtime/tool (for example the built-in browser capability or a configured Playwright/MCP runtime). A browser skill alone does not install that runtime.
