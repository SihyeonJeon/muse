# Muse Creative Briefs

Muse is a skills-only plugin for Claude that turns a rough idea into three distinct creative directions and a concrete brief for a short video, image, or campaign. It does not generate media, use external APIs, store data, or require credentials.

## Use it

Install the plugin through Claude's directory if it is listed, then try `/muse:brief` in Claude Code or ask Claude: “Give me three treatments for a 15-second video for a bookshop. One actor, one location, no voiceover. Turn your recommendation into a production brief.”

Each direction includes a hook, opening image, progression, and production tradeoff. The selected direction becomes a brief with constraints, assets, and a definition of done. You can also supply an existing direction and ask for just the brief.

## Source and testing

`.claude-plugin/plugin.json` defines the plugin. `skills/brief/SKILL.md` contains its single skill. Claude Code can load the checkout locally with `claude --plugin-dir .`.

This independent creative-brief plugin is not affiliated with Meta or Anthropic. MIT licensed.

