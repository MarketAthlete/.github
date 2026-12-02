# Contributing

> **Joined the organisation?** Start with [`ONBOARDING.md`](./ONBOARDING.md): two-factor sign-in, bringing your AI helper, and how the work is done.

This is the default contributing guide for every repository under `MarketAthlete` that has no `CONTRIBUTING.md` of its own.

## Before you contribute

This home was set up for Erkan as a gift, by a friend in Erkan's community, who looks after it until Erkan wants the
keys. Erkan publishes as Market Athlete. Erkan decides what stays. Please:

- **Only Erkan's own published words.** Anything said about Erkan quotes Erkan's own public pages (the YouTube channel,
  X, Instagram), in Erkan's wording, with the page and the date it was read. Nothing rounded up, nothing guessed,
  nothing promised.
- **A figure or a trading claim never stands alone.** A plain risk note sits beside it.
- **What Erkan trades by is named, never written up.** Point to where Erkan teaches it.
- **Nothing private.** No direct messages, nothing from a stream, nothing from inside a Discord server, and nobody's
  personal, family, health, legal or money matters. No email address or phone number. Link to Erkan's own pages
  instead.
- **Erkan by name, and no pronoun.** Write "Erkan", in the third person: no pronoun has been stated. "Market Athlete"
  (two words) is the name Erkan publishes under; `MarketAthlete` is only this organisation's address.
- **A place that waits for Erkan's own words is kept, and says so.** Never fill one in.
- **A picture of Erkan's** comes only from Erkan's own pages, at web size, with a row in that repository's
  `PROVENANCE.md`. All rights stay Erkan's.
- Never put a password, a sign-in code or a key anywhere. Nobody here will ask for one.
- When you're unsure whether wording is right, open an issue and ask first. Erkan decides what is said in Erkan's name.

## How to contribute

1. A small fix (a typo, a broken link) can go straight to a pull request into `main`.
2. For anything larger, open an issue first so it can be talked through.
3. A person with the role merges, **with a merge commit, never a squash**, so every author's credit survives. Helpers
   (AI assistants) open pull requests; they never merge.
4. Public rooms (`*-public`) are written by their syncs only. Change the private source instead.

## Commit messages: Gitmoji

Every commit subject starts with **one gitmoji in its colon form**, then a type, an optional scope, and the subject:

```text
:sparkles: feat(profile): the three words, quoted from the banner
:bug: fix(sop): SOP-IT-002 points at the right team
:memo: docs(readme): the reading room explained in plain words
```

The twelve the fleet uses, and why the colon form, are in
[GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md). It is warn-only: a commit that doesn't
follow it still lands, with a one-line hint. Run `sh scripts/install-hooks.sh` once per clone for that hint and for the
secret scan. If an AI helped, credit it with one `Co-Authored-By:` line
([the spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)).

## Reporting problems

Security issues go through [`SECURITY.md`](./SECURITY.md), not a public issue. Anything else is welcome as an issue.
