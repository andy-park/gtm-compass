# Quickstart

Start with the [interactive GTM Compass website](https://andy-park.github.io/compass/) if you are not sure which skill to use.

## Option 1: Copy a prompt

1. Select your stage and copy the prompt from the website.
2. Paste it into a new conversation with your preferred AI assistant.
3. Ask the assistant to confirm which files it actually accessed. Some AI assistants cannot open external repositories or follow links.
4. If it cannot access the files, use Option 2 instead.

You can also start with this general prompt:

> Use GTM Compass as a GTM reference: https://github.com/andy-park/gtm-compass. Read AGENTS.md and INDEX.md. Confirm which files you actually accessed. If you cannot access them, ask me to attach them. Interview me about my business, assess my evidence, and challenge my plan. Recommend three actions with trade-offs and validation criteria. Adapt the framework to my circumstances.

## Option 2: Import the files manually

1. In the [toolkit repository](https://github.com/andy-park/gtm-compass), select **Code → Download ZIP** and extract the ZIP.
2. Attach `AGENTS.md`, `INDEX.md`, and the relevant `skills/<name>/SKILL.md` file to your AI conversation, where supported.
3. Include the relevant guide, diagnostic, or template as requested. Use the [index](INDEX.md) to find them.
4. If attachments are not supported, paste the relevant Markdown text directly.

No coding or installation is required. Slash commands in [COMMANDS.md](COMMANDS.md) are prompt conventions, not executable software.

## What should I choose?

- New plan: use [/gtm-assess](skills/assess/SKILL.md) to assess readiness or [/gtm-discover](skills/discover/SKILL.md) to explore the problem.
- Existing plan: use [/gtm-audit](skills/audit/SKILL.md) in challenge mode with a sanitized version of the plan.
- Specific decision: choose the relevant skill from [INDEX.md](INDEX.md).

Use approved AI tools, minimize sensitive information, and never commit confidential material to this repository. See [PRIVACY.md](PRIVACY.md).
