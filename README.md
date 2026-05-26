# Motion-Primitives Claude Code Skill

A Claude Code skill that helps AI coding agents use the [Motion-Primitives](https://github.com/ibelick/motion-primitives) component library effectively.

## What This Skill Does

- Provides a complete catalog of all 33 animated React components (text effects, interactive elements, layouts, overlays, visual effects)
- Shows correct installation commands via `npx motion-primitives add <component>`
- Includes usage patterns and code examples for common scenarios (hero sections, pricing cards, feature grids, navigation, modals, data displays, scroll storytelling)
- Offers design decision guidance for choosing the right component combinations

## Install

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/godfreya5/motion-primitives-skill.git
cp -r motion-primitives-skill/.claude/skills/motion-primitives ~/.claude/skills/
```

Or copy the skill directly into any project's `.claude/skills/` directory.

## Usage

In Claude Code, use the Skill tool to invoke `motion-primitives`, or trigger it with:

```
/impeccable motion-primitives add accordion
```

The skill auto-activates when you ask Claude to add animations, micro-interactions, or polished motion design to a React project.

## Requirements

- React project with Tailwind CSS
- `motion` (motion/react) — auto-installed by the CLI
- `cn` utility at `@/lib/utils` (use shadcn/ui's or create your own)

## License

MIT
