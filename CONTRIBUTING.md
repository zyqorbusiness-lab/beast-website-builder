# Contributing

Thanks for helping improve this toolkit. This file tells you how to add or
fix something so it passes the repo's own gates.

## Ground rules

- **Everything ships with evidence.** A change is done when `npm run validate`
  and `npm test` pass, not before.
- **No copied work without a licence.** Third-party code, fonts, models and
  text must keep their own licence and credit. If you add any, update NOTICE
  and CREDITS.md in the same change, and make sure
  `node tools/credits-check.mjs` passes.
- **No fake claims.** Docs describe what the code actually does. If a feature
  is not tested, say so instead of implying it works.
- **Node >= 22, ES modules, no new runtime dependencies** without a strong
  reason. Components stay plain HTML/CSS/JS with no build step.

## Ways to contribute

- **Fix a bug in a skill, component or tool.** Small, focused pull requests
  are easiest to review.
- **Add a component.** Follow the shape of an existing one in `components/`:
  its own folder, plain HTML/CSS/JS, keyboard and touch support,
  reduced-motion handling, its own README and credits.
- **Add or improve a skill.** Follow `skills/` convention: a folder with
  `SKILL.md` (rules, numbers, reasons), runnable scripts where useful, a
  working example and a pre-ship checklist.
- **Improve docs.** Typos, unclear steps and stale numbers are real bugs here.

## Before you open a pull request

```bash
npm run validate   # repo self-check
npm test           # node:test smoke + regression tests, offline
```

Both must pass. If your change touches vendored guidance, run
`npm run update-guidance` and commit the result separately.

## Pull requests

- Describe what changed, why, and how you verified it (command output, not
  "looks good").
- One concern per pull request.
- By contributing you agree your contribution is licensed under the MIT
  licence (see LICENSE), and that you have the right to contribute it.

## Questions

Open a Discussion for questions and ideas, an Issue for bugs and concrete
feature requests.
