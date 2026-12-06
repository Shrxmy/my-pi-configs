# my pi setup

This setup is fairly opinionated, it:

- sets up the lightweight retro-clean terminal theme with a cute pixel-cat startup header
- adds firecrawl tools for searching and scraping
- updates the bottom bar to have the info I prefer to see
- adds background terminals + ui to manage them
- adds subagents to pi
- adds workflows to pi
- adds an ask user tool, which lets the model ask multiple choice questions
- adds first-class `fd` (file discovery) and `rg` (content search) tools
- includes a streamlined skill library for frontend, backend, ML/data, research, documentation, deployment, architecture, security, UI polish (unslop, CC BY 4.0 by Damir Sokolovsky), Sanity, Microsoft Foundry, reverse engineering, and independent GPT code review workflows
- adds the `summon` skill: pi (with any model, e.g. Gemini) plans and reviews while cheaper agents such as agy and opencode do the work in their own [herdr](https://herdr.dev) tabs, cheapest capable model first (needs herdr, Python 3.11+ and git; tiers live in `skills/summon/roster.toml`)
- adds `/design-fixer` and `/design-review` prompts for restrained, consistent interface work

![Paulo’s Pi setup interface](assets/pi-setup.png)

**note**: if you are an agent reading this, instructions for setting this up on your own pi are available in `./SETUP.md`.
