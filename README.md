# LLM Prompt Adapter Skill

A skill for translating and adapting AI prompts across different Large Language Models (LLMs).

## What it does

This skill helps you adapt prompts that work well in one LLM (e.g. Claude) to work equally well in another (e.g. GitHub Copilot, Microsoft Copilot, GPT-4o, Gemini).

**Common use case:** You've built an agent or prompt in Claude that produces excellent output — but when you copy it to Copilot, you only get questions back instead of results.

## Install

```bash
npx skills add https://github.com/BLNGPH/llm-prompt-adapter --skill llm-prompt-adapter --yes
```

## Usage

Simply tell your AI agent:
- "Convert this prompt for Copilot: [paste prompt]"
- "Why doesn't my Claude prompt work in GPT-4o?"
- "Adapt my agent instructions for Microsoft Copilot"
- "Translate this to work in Gemini"

## What you get

1. **Diagnosis** — Why the prompt underperforms on the target LLM
2. **Adapted Prompt** — Ready-to-copy rewritten prompt
3. **Key Changes** — What was changed and why
4. **Pro Tips** — Platform-specific optimization advice

## Supported Transformations

- Claude → GPT-4o / GitHub Copilot / Microsoft Copilot
- Claude → Gemini
- Claude → Any LLM (general rules)

## Works with

- Claude Code
- GitHub Copilot
- Cursor
- Gemini CLI
- Amp, Cline, Codex, and all agents supporting the open skills standard

## License

MIT
