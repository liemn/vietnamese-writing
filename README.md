# Vietnamese Writing skill

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that makes AI write Vietnamese like a native speaker instead of a translator: right register, consistent pronouns, no "văn dịch", Vietnamese number and date conventions.

Built from the failure patterns seen in the [Vietnamese AI Benchmark](https://byliem.com/en/ai-models/vietnamese) ([data](https://huggingface.co/datasets/liemnguyendl/vietnamese-ai-benchmark)) and the [Native Expressions](https://byliem.com/native-expressions) collection.

**Tiếng Việt:** Skill giúp Claude (và các AI khác) viết tiếng Việt tự nhiên như người Việt viết: chọn đúng giọng, xưng hô nhất quán, bỏ văn dịch, đúng quy ước số, ngày, tiêu đề. Có bản rút gọn để dán vào ChatGPT và Gemini.

## What is inside

```
vietnamese-writing/
├── SKILL.md                      4 steps: register, pronouns, writing rules, conventions + self-check
└── references/
    ├── translationese.md         45+ before/after pairs, incl. real benchmark answers with scores
    ├── registers.md              5 registers with word choices
    └── conventions.md            numbers, money, dates, capitalisation, punctuation
PROMPT.md                         short version (< 1,500 characters) for ChatGPT / Gemini / any system prompt
```

## Install

**Claude Code**

```bash
git clone https://github.com/liemn/vietnamese-writing
cp -r vietnamese-writing/vietnamese-writing ~/.claude/skills/
```

**Claude.ai / Claude Desktop:** zip the `vietnamese-writing` folder and upload it in Settings > Capabilities > Skills.

**ChatGPT, Gemini, others:** paste the block in [PROMPT.md](PROMPT.md) into Custom Instructions or the system prompt.

## Does it work?

The skill is evaluated on the Vietnamese AI Benchmark: same models, same items, with and without the skill, judged blind. Results will be posted here and on byliem.com.

## License

MIT for the skill text. Benchmark examples quoted in `translationese.md` come from the Vietnamese AI Benchmark dataset (CC BY 4.0).

Made by Liam at [byliem.com](https://byliem.com).
