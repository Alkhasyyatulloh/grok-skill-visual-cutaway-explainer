# Visual Cutaway Explainer Skill for Grok

A visual cutaway explainer skill for Grok that plans an interactive inside-view explanation of how a thing works.

This visual cutaway explainer is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: People ask how something works and a paragraph of text does not make it click.

**Platform:** for Grok  
**Tier:** Basic (Biasa)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A cutaway plan: layers to reveal, labels per layer, step order, and a predict-and-check question.

## Install

To install this visual cutaway explainer: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (thing to explain; audience level; medium: image, video, or interactive page), then ask it to run the visual cutaway explainer workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> How a water pump works.

Output (shortened):

> Layer list, labels, predict question.

See `examples.md` for three worked examples.

## Guardrails

- Diagrams must not misrepresent scale or mechanism without saying so.
- Original drawings only; do not copy textbook figures.

## FAQ

**Is this visual cutaway explainer official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Typed API Client Planner for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-typed-api-client-planner)
- [Demo Prompt Script Builder for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-demo-prompt-script-builder)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
