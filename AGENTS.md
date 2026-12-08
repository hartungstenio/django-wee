# Agent instructions

Follow [CONTRIBUTING.md](CONTRIBUTING.md). In addition:

- Leave unrelated changes in the working tree untouched.
- Update `src/django_wee/.agents/skills/django-wee/SKILL.md` whenever a change
  affects how users integrate or use the library, including public APIs,
  configuration, and recommended usage.
- Before finishing, run `hatch test --all` and every check in CONTRIBUTING.md, and
  report any failure instead of declaring the work done.
- Prefix commit messages with the emoji for the type of change, e.g.
  `🐛 prevent expired short URLs from resolving`:

  | Emoji | Type |
  |:--|:--|
  | ✨ | feat |
  | 🐛 | fix |
  | 📝 | docs |
  | 🎨 | style |
  | ♻️ | refactor |
  | ⚡ | perf |
  | ✅ | test |
  | 📦 | build |
  | 👷 | ci |
  | 🔧 | chore |
