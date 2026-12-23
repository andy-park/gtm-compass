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

## Make Compass your own

For ongoing support, create a dedicated project or workspace in your AI assistant, if supported, or reuse a conversation.

1. Download and extract the toolkit using Option 2. Add README.md, START-HERE.md, AGENTS.md and INDEX.md as reference files or paste their contents where supported. Keep the index paths intact when possible; otherwise identify files by name and path.
2. Add a short, authorized business context note: product, customers, stage, goals, evidence and constraints. Keep it private and separate from the public toolkit.
3. Use the general prompt above, asking the assistant to act as your ongoing product marketing partner and load only relevant skills and guides. Attach missing files when requested. Confirm actual access before relying on the toolkit.
4. Record meaningful decisions, experiment results and lessons in a short private note. Review and update it as evidence changes; reuse relevant notes in future sessions.

Workspace features, file limits and persistence vary by provider. Compass does not automatically install, remember or update your knowledge. Avoid uploading every skill into every conversation; use the index to select what you need. Follow the privacy guidance below.

## What should I choose?

- New plan: use [/gtm-assess](skills/assess/SKILL.md) to assess readiness or [/gtm-discover](skills/discover/SKILL.md) to explore the problem.
- Existing plan: use [/gtm-audit](skills/audit/SKILL.md) in challenge mode with a sanitized version of the plan.
- Specific decision: choose the relevant skill from [INDEX.md](INDEX.md).

Use approved AI tools, minimize sensitive information, and never commit confidential material to this repository. See [PRIVACY.md](PRIVACY.md).
