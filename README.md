# pi-tether-grep

A Pi-first package for the `tether-grep` skill: evidence-first local repository research, precise file-backed answers, and grounded local workspace implementation when needed.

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
- Use when you need grounded local codebase research, file-backed explanations, feature tracing, implementation-vs-doc comparison, or local workspace implementation and verification.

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

This package intentionally has no runtime dependencies. The skill is self-contained and follows Pi's Agent Skills-compatible `SKILL.md` format.

Use `npm run validate` as the primary local check, with `npm run validate:manifest`, `npm run validate:skill-meta`, `npm run validate:content`, and `npm run validate:pack` as focused sub-checks. The pack check enforces the intentionally minimal published surface: `LICENSE`, `README.md`, `package.json`, and `skills/tether-grep/SKILL.md`.

```bash
npm run validate
npm run validate:manifest
npm run validate:skill-meta
npm run validate:content
npm run validate:pack
```

## License

MIT
