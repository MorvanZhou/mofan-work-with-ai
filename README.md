# mofan-work-with-ai

[中文文档](README_CN.md)

Turn the workflow from [Beyond Prompt Engineering: Long-Term Collaboration with AI](https://mofanx.com/tutorials/work-with-ai) into an actionable, zero-dependency AI Agent Skill.

Instead of reciting tutorial theory, `mofan-work-with-ai` acts as a hands-on collaboration partner: invoke it whenever you hit friction in real work or study, and your AI routes directly to the matching tactic and executes it with you.

## Install

```bash
npx skills add morvanzhou/mofan-work-with-ai
```

For web-only AI chats without local Skill installation, copy `skills/mofan-work-with-ai/SKILL.md` together with the matching file under `references/` into your chat or project knowledge.

## Real-World Usage

Just invoke `/mofan-work-with-ai` with plain language describing where you are stuck:

1. **Vague idea or messy context**
   - `"/mofan-work-with-ai I have a rough idea for a weekly report tool — interview me first before proposing anything"`
   - Stops premature full plans, restates your goal, asks 3 crisp multiple-choice questions, and narrows context to the exact files/snippets needed.
2. **Long, hard-to-read AI proposal**
   - `"/mofan-work-with-ai Check the hidden assumptions in this plan first"`
   - `"/mofan-work-with-ai Audit this plan against my acceptance criteria"`
   - `"/mofan-work-with-ai Run an independent blind review on this proposal"` (dispatches a clean zero-history subagent when supported, or outputs a ready-to-paste blind-review prompt block for a fresh chat)
   - `"/mofan-work-with-ai Cut this down to a minimal validation demo first"`
3. **Long-running project forgetting rules or drifting**
   - `"/mofan-work-with-ai Create a concise AGENTS.md for this project"` (capped at 30-60 lines, project-specific rules only, followed by a clean-chat verification prompt)
   - `"/mofan-work-with-ai Trim and reorganize my bloated AGENTS.md"` (adds reasons on new rules, splits long specs into sub-files)
4. **Compounding repeated workflows into Skills**
   - `"/mofan-work-with-ai That workflow worked great — distill it into a project Skill"`
   - `"/mofan-work-with-ai Generalize this project Skill into a reusable cross-project global Skill"` (strips project-specific paths/details, adds a pointer in your new project's `AGENTS.md` to avoid missed triggers, and supports feeding universal lessons back)

If you only type `/mofan-work-with-ai`, the skill inspects recent context or presents a 10-second 4-option triage menu.

## Structure (Progressive Disclosure)

```text
skills/mofan-work-with-ai/
├── SKILL.md                             # Lightweight router + guardrails
└── references/
    ├── 01-align-and-context.md          # Ch.1: Interview alignment + precise context feeding
    ├── 02-control-and-verify.md         # Ch.2: Assumptions, acceptance audit, blind review, minimal demo
    ├── 03-project-rules.md              # Ch.3: AGENTS.md creation + living-board maintenance
    └── 04-skill-compounding.md          # Ch.4: Project Skill distillation + directory scaling + cross-project migration
```

## License

[MIT](LICENSE)
