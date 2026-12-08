# Agent instructions

Follow [CONTRIBUTING.md](CONTRIBUTING.md). In addition:

- Leave unrelated changes in the working tree untouched.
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
