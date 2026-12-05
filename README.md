# Claude Code Skills (Public)

Reusable skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Each folder contains a `SKILL.md` that Claude Code can use as a slash command.

## Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| [architecture-diagram](architecture-diagram/) | `/architecture-diagram` | Generate Mermaid architecture diagrams by analyzing any codebase |
| [criteria-mockup](criteria-mockup/) | `/criteria-mockup` | Acceptance criteria beside a clickable mockup with comment pins, before any UI build |
| [decision-crucible](decision-crucible/) | `/decide` | Multi-framework decision-making with adversarial reasoning passes |
| [first-principles](first-principles/) | `/first-principles` | First principles deconstructor for decisions, problems, and stuck situations |
| [security-audit](security-audit/) | `/security-audit` | Comprehensive security audit for any codebase (OWASP, deps, secrets, AI code) |
| [VC-Due-Dil](VC-Due-Dil/) | `/VC-Due-Dil` | Angel investor due diligence for early-stage startup evaluation |

## Usage

To install one skill, clone the repo once and link the skill folder into your Claude Code skills folder:

```
git clone https://github.com/henryjrobinson/claude-skills-public.git ~/claude-skills-public
mkdir -p ~/.claude/skills
ln -s ~/claude-skills-public/criteria-mockup ~/.claude/skills/criteria-mockup
```

Start a new Claude Code session, then type the skill's trigger (for example `/criteria-mockup`). To update later, run `git -C ~/claude-skills-public pull`.

## License

MIT
