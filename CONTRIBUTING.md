# Contributing to Lootless

Thanks for helping. Lootless is a security project, so a few rules matter more here than elsewhere.

## Security problems

Do not open a public issue or pull request for a vulnerability. Report it privately: **Security → Advisories → Report a vulnerability** on the repository. [SECURITY.md](https://github.com/lootless/lootless/blob/main/SECURITY.md) lists what is in scope.

## Before you start

For anything larger than a small fix, open an issue or a discussion first, so we can agree on the approach before you write it.

## Setting up

Lootless needs Node 22.19 or later (or Node 24 or later) and has no npm dependencies.

```bash
git clone https://github.com/lootless/lootless.git
cd lootless
npm test            # the whole suite
npm run check       # lootless-check on Lootless itself
```

Other suites run in CI on every pull request; run them when your change touches what they cover:

- `test/compat`: common libraries under each protection layer (`cd test/compat && npm ci && npm test`)
- `test/types`: the TypeScript declarations in `types/`
- `npm run test:os`: the attack suite against a network-less sandbox host (Docker)

## What a pull request needs

- **Tests.** A bug fix comes with a test that fails without the fix. A security fix comes with a regression test that reproduces the attack.
- **No new runtime dependencies.** Lootless has none, on purpose: every dependency is supply-chain risk for everyone who installs it.
- **Docs that stay true.** The README makes specific claims; if your change affects one, update it in the same pull request. Say what a protection does not cover as plainly as what it does.
- **Small and focused.** One change per pull request. Pull requests are squash-merged, so the title becomes the commit message: write it as one (imperative, under about 70 characters).
- **Passing CI.** All required checks must pass before merging.

Public text (code comments, docs, commit messages, pull requests) is in English.

## Code of conduct

Be respectful and assume good faith. Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md); report conduct problems to the address it gives.
