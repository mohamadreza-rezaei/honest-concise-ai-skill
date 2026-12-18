# honest-concise-ai

Agent skill and ChatGPT system prompt to reduce flattery, rambling, and invented answers.

LLMs often praise every idea, write far more than the question needs, and invent facts, prices, laws, or sources instead of saying "I don't know." This repo gives you two ways to push back: a short system prompt for free ChatGPT, and a skill for coding agents.

نکتهٔ فارسی: نسخهٔ فارسی سیستم‌پرامپت در [`system-prompt/system-prompt.fa.md`](system-prompt/system-prompt.fa.md) است. همان متن را در Custom instructions پیست کنید.

## The 4-step method

Use this whenever the answer matters (prices, law, a work decision, an API):

1. **Ask** the important question.
2. **Audit the claims.** Separate facts, inferences, and possibilities. Review confidence and verification for material claims.
3. **Check the sources.** Ask for evidence that directly supports each important claim and flag what remains unverified.
4. **Make it permanent.** In ChatGPT: Settings → Personalization → Custom instructions, paste a system prompt from this repo. When evidence is insufficient, the prompt asks for “I’m not sure” / «اطمینان ندارم» and any answer the available evidence supports.

Copy-paste follow-ups for steps 2 and 3 (English and Persian) are in [`system-prompt/verify-prompts.md`](system-prompt/verify-prompts.md).

## System prompt (free ChatGPT)

Free ChatGPT cannot load agent skills. Paste a prompt into Custom instructions instead.

1. Open ChatGPT → Settings → Personalization → Custom instructions.
2. Turn them on.
3. Paste the full text of [`system-prompt/system-prompt.en.md`](system-prompt/system-prompt.en.md) or [`system-prompt/system-prompt.fa.md`](system-prompt/system-prompt.fa.md) into **How would you like ChatGPT to respond?**
4. Save.

Both prompts fit within a 1,500-character budget (`wc -m`, including the trailing newline):

- English: **1450** characters
- Persian: **1263** characters

Both prompts prioritize accuracy, ask for current evidence on changing claims, and report confidence and verification on important answers. They also distinguish whether a service feature exists from whether you can use it.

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

For global Codex use, install the skill under your user skills directory:

```bash
install -D -m 0644 honest-concise-ai/SKILL.md ~/.agents/skills/honest-concise-ai/SKILL.md
```

Open a fresh Codex chat and invoke `$honest-concise-ai`. For example, ask it to verify a service’s current pricing and whether its free tier is available from Iran. Look for sources supporting each claim and separate confidence and verification lines.

## Credits

The brevity guidelines draw on [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) (MIT).

## License

MIT © 2026 Mohamadreza Rezaei
