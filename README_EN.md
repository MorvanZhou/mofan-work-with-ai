# mofan-work-with-ai

[中文文档](README.md)

Turn the workflow from [Beyond Prompt Engineering: Long-Term Collaboration with AI](https://mofanx.com/tutorials/work-with-ai) into an actionable, zero-dependency AI Agent Skill.

Instead of reciting tutorial theory, `mofan-work-with-ai` acts as a hands-on collaboration partner: invoke it whenever you hit friction in real work or study, and your AI routes directly to the matching tactic and executes it with you.

## Install

```bash
npx skills add morvanzhou/mofan-work-with-ai
```

For web-only AI chats without local Skill installation, copy `skills/mofan-work-with-ai/SKILL.md` together with the matching file under `references/` into your chat or project knowledge.

## Real-World Usage

Usually you are already mid-conversation with existing context. When you hit friction, no long prompt is needed — just invoke `/mofan-work-with-ai` with a few words and your AI picks up directly from the current context:

1. **Vague idea or messy context** *(just shared a rough thought or a pile of files)*
   - `"/mofan-work-with-ai interview me"`
   - `"/mofan-work-with-ai which files?"`
   - Stops premature full plans, restates your goal, asks 3 crisp multiple-choice questions, and narrows context to the exact files/snippets needed.
2. **Long, hard-to-read AI proposal** *(AI just proposed a plan you want to verify)*
   - `"/mofan-work-with-ai check assumptions"`
   - `"/mofan-work-with-ai acceptance check"`
   - `"/mofan-work-with-ai blind review"` (dispatches a clean zero-history subagent when supported, or outputs a ready-to-paste blind-review prompt block for a fresh chat)
   - `"/mofan-work-with-ai minimal demo"`
3. **Long-running project forgetting rules or drifting** *(in an active project or right after hitting a pitfall)*
   - `"/mofan-work-with-ai create AGENTS.md"` (capped at 30-60 lines, project-specific rules only, followed by a clean-chat verification prompt)
   - `"/mofan-work-with-ai add this pitfall to AGENTS.md"` (appends concise rule with a brief reason)
   - `"/mofan-work-with-ai trim AGENTS.md"` (prunes stale rules, splits long specs into sub-files)
4. **Compounding repeated workflows into Skills** *(right after a workflow clicks or a reusable lesson surfaces)*
   - `"/mofan-work-with-ai distill into project Skill"`
   - `"/mofan-work-with-ai scale this Skill"` (expands into `references/` / `scripts/` / `assets/` only when needed)
   - `"/mofan-work-with-ai generalize to global Skill"` (strips project-specific paths/details and adds a pointer in your new project's `AGENTS.md` to avoid missed triggers)
   - `"/mofan-work-with-ai backport to global Skill"` (feeds universal lessons back without polluting with project specifics)

If you only type `/mofan-work-with-ai`, the skill inspects recent context to suggest the best next move, or presents a 10-second 4-option triage menu.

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
