# pi-tether-grep

A Pi-first package for the `tether-grep` skill: evidence-first local repository research, precise file-backed answers, and verified Python writing/execution.

Tether Grep keeps the agent anchored to the real workspace before it explains behavior or changes code.

## Install

```bash
pi install git:github.com/zakstak/pi-tether-grep
```

Or try it for one run without installing:

```bash
pi -e git:github.com/zakstak/pi-tether-grep
```

## Skill

- Name: `tether-grep`
- Path: `skills/tether-grep/SKILL.md`
- Use when you need grounded local codebase research, file-backed explanations, feature tracing, implementation-vs-doc comparison, or verified Python code writing/execution.

Pi discovers the skill through the package manifest:

```json
{
  "pi": {
    "skills": ["./skills"]
  }
}
```

## Direct local use

From a clone of this repository:

```bash
pi --skill ./skills/tether-grep/SKILL.md
```

## Development

This package intentionally has no runtime dependencies or helper scripts. The skill is self-contained and follows Pi's Agent Skills-compatible `SKILL.md` format.

Validate the package shape manually:

```bash
find skills -name SKILL.md -print
node -e 'const p=require("./package.json"); if(!p.pi?.skills?.length) process.exit(1)'
```

## License

MIT
