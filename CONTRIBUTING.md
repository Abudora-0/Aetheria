# Contributing to Aetheria

Bug reports and small, focused pull requests are welcome.

## Before you start

The code is not open source. All rights are reserved (see [LICENSE](LICENSE)),
and you may fork and change it only to prepare a pull request here. By sending
one, you agree that the copyright holder may use, change and distribute your
contribution as part of this project under any terms.

For anything bigger than a bug fix, open an issue first so we can agree on it.

## Setup

Follow the setup steps in the [README](README.md).

## Before opening a pull request

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

All of them must pass.

## Style

- Match the code around your change.
- Keep comments short, and only where the reason is not obvious.
- Do not use em dashes or en dashes in code, docs or interface text.
- Commit messages look like `fix: short description` or `feat: short description`.

Please follow the [code of conduct](CODE_OF_CONDUCT.md). Report security
problems as described in [SECURITY.md](SECURITY.md), not in an issue.
