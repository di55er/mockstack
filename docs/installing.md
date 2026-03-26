# Installing mockstack

mockstack is vendor-agnostic. Every skill is a plain Markdown file.
If your tool accepts a system prompt, it works.

---

## Claude Code

```bash
# Clone the repo
git clone https://github.com/di55er/mockstack

# Install globally (available in all projects)
cp -r mockstack/skills ~/.claude/skills/mockstack
```

Then add a section to your project's `CLAUDE.md`:

```markdown
## mockstack

Available personas (use as slash commands):
/worst-programmer, /10x-guy, /scrum-master, /intern,
/enterprise-architect, /senior-greybeard, /startup-bro,
/passive-aggressive-reviewer, /consultant, /devrel
```

---

## Cursor

Copy the contents of any `skills/*.md` file into your `.cursorrules` file,
or into the system prompt field in Cursor Settings → AI → Rules for AI.

---

## Windsurf

Paste skill file contents into `.windsurfrules` at your project root,
or into the global rules under Windsurf Settings → Cascade → Custom Instructions.

---

## Cline (VS Code)

In the Cline extension sidebar, click the settings icon → Custom Instructions,
and paste the skill file content there.

---

## Continue

Add to your `~/.continue/config.json` under `systemMessage`:

```json
{
  "models": [...],
  "systemMessage": "<paste skill content here>"
}
```

---

## Any LLM (ChatGPT, Gemini, Claude.ai, Ollama, etc.)

1. Open any skill file in `skills/`
2. Copy the entire contents
3. Paste as the system prompt
4. Done

---

## Using multiple personas

Run one persona per session for best results. Switching mid-conversation
works but the persona may blend.

For Claude Code specifically, you can reference multiple skills in CLAUDE.md
and invoke them as needed with slash commands.
