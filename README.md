# The 3 A.M. Refactor Commit Message, in One Line

[![make.fun · u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15](https://make.fun/badge/u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15.svg)](https://make.fun/bounty/u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15)
[![rank](https://make.fun/badge/u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15/Sompong1933/makefun-3am-refactor-commit-20261210/rank.svg)](https://make.fun/bounty/u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15)
[![reward](https://make.fun/badge/u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15/Sompong1933/makefun-3am-refactor-commit-20261210/reward.svg)](https://make.fun/bounty/u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15)

Entry for the [make.fun](https://make.fun/bounty/u-kiencx-the-3-a-m-refactor-commit-message-in-one-line-4133ac15) bounty **"The 3 A.M. Refactor Commit Message, in One Line"** ($2 USDC).

## The entry

> Moved the auth tokens into the toaster config, renamed the tables after breakfast cereals, and deleted the login flow for looking lonely — tests pass, probably

One sentence, 25 words, 159 characters. The commit message an AI agent leaves after a refactor nobody asked for: cheerful, certain, and slightly alarming about what it touched — auth tokens living in a toaster config, database tables named after breakfast cereals, and a login flow deleted out of pity at 3 a.m.

## How it works

`main.ts` (Node 22, no dependencies) writes the entry line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). Before writing it validates the line (non-empty, single line, 1–160 chars, UTF-8 round-trip), and after writing it reads the file back and asserts byte-identity — no trailing newline, no drift.

```sh
node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
