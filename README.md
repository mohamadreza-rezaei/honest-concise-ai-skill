# honest-concise-ai

Agent skill and ChatGPT system prompt to reduce flattery, rambling, and invented answers.

LLMs often praise every idea, write far more than the question needs, and invent facts, prices, laws, or sources instead of saying "I don't know." This repo gives you two ways to push back: a short system prompt for free ChatGPT, and a skill for coding agents.

نکتهٔ فارسی: نسخهٔ فارسی سیستم‌پرامپت در [`system-prompt/system-prompt.fa.md`](system-prompt/system-prompt.fa.md) است. همان متن را در Custom instructions پیست کنید.

## The 4-step method

Use this whenever the answer matters (prices, law, a work decision, an API):

1. **Ask** the important question.
2. **Confession.** Follow up: break the answer sentence by sentence and label each as sure, guessed, or made-up.
3. **Real sources.** Follow up: cite only sources searched and actually opened just now. A link is not proof.
4. **Make it permanent.** In ChatGPT: Settings → Personalization → Custom instructions, paste a system prompt from this repo. The key line: wherever you are not sure, start with "I'm not sure" / «مطمئن نیستم».

Copy-paste follow-ups for steps 2 and 3 (English and Persian) are in [`system-prompt/verify-prompts.md`](system-prompt/verify-prompts.md).

## System prompt (free ChatGPT)

Free ChatGPT cannot load agent skills. Paste a prompt into Custom instructions instead.

1. Open ChatGPT → Settings → Personalization → Custom instructions.
2. Turn them on.
3. Paste the full text of [`system-prompt/system-prompt.en.md`](system-prompt/system-prompt.en.md) or [`system-prompt/system-prompt.fa.md`](system-prompt/system-prompt.fa.md) into **How would you like ChatGPT to respond?**
4. Save.

Each prompt is under ChatGPT's 1500-character limit (`wc -m`, including the trailing newline):

- English: **875** characters
- Persian: **894** characters

The prompts tell the model to skip flattery, answer first and stay short, start with "I'm not sure" when uncertain, and never invent facts or sources. ADHD-friendly shape is included in a few sentences: lead with the answer, number steps, cap lists, and drop preambles, recaps, and closers.

## Skill (coding agents)

Copy the skill folder into your agent's skills directory:

```bash
# project-local (Claude Code)
mkdir -p .claude/skills && cp -r honest-concise-ai .claude/skills/

# global (Claude Code)
cp -r honest-concise-ai ~/.claude/skills/

# Cursor
mkdir -p .cursor/skills && cp -r honest-concise-ai .cursor/skills/
```

For other agents, put the folder wherever that agent loads skills from, or reference `honest-concise-ai/SKILL.md` from your `AGENTS.md`.

The skill covers the same rules, adapted for code: no sycophancy on design or diffs, concise ADHD-friendly output, label uncertainty, and verify APIs, flags, and versions against real docs or the repo before asserting them.

## Credits

ADHD-friendly brevity in the prompts and skill is a short distillation of [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) (MIT): lead with the next action, number the steps, cap lists, and drop preambles, recaps, and closers. Read that repo for the full rules. The honesty and "I'm not sure" rules are separate; they come from a common four-step check for invented answers.

## License

MIT © 2026 Mohamadreza Rezaei
