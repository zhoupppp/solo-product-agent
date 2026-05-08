# Contributing to Solo Product Agent

Thank you for your interest in contributing.

## What to Contribute

### Improve Agent Prompts
The most valuable contributions are improvements based on real usage. If an agent gave you a bad recommendation, produced an unhelpful output, or missed an important check — open an issue or PR with the specific case.

### Add Examples
Real-world examples in `examples/` help new users understand what to expect. Add a new file following the existing format.

### Fix Issues
Check the [issue tracker](https://github.com/zhoupppp/solo-product-agent/issues) for open bugs or improvement requests.

### Translate
The README is available in English and Chinese. Translations to other languages are welcome — add `README-[lang].md` and link it from the main README.

## How to Contribute

1. Fork the repository
2. Create a branch: `git checkout -b fix/agent-name-issue`
3. Make your changes
4. Open a pull request with a clear description of what changed and why

## Agent Prompt Guidelines

When editing a SKILL.md:
- Keep the `name` and `description` frontmatter accurate — Claude uses these to decide when to invoke the skill
- Don't remove anti-drift rules — they exist because real usage showed they're needed
- Don't add steps that require team coordination — this tool is for solo founders
- Test your changes with a real product scenario before submitting

## Reporting Issues

Include:
- Which agent was invoked
- What input you gave
- What output you got
- What you expected instead
