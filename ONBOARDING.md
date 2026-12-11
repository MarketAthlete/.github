# Welcome to Erkan's home on GitHub

*For people joining the `MarketAthlete` organisation, and for the AI helpers who read beside them.*

> **A gift.** Christopher W (`@drasticstatic`), a friend in Erkan's community, set this home up for Erkan as a gift and
> looks after it until Erkan wants the keys. Erkan decides what stays.

**Never used GitHub? Start with [Opening your gift](OPENING-YOUR-GIFT.md)** ([PDF](OPENING-YOUR-GIFT.pdf)): what has been
given, what to expect, and the first ten minutes, in plain words. Five minutes, and it asks you for nothing.

## Who is who

- **Erkan** publishes as **Market Athlete**: a futures trader who streams live, a trading coach, and someone who
  trains. This home is Erkan's, with an owner's seat kept ready. What is said here in Erkan's name is Erkan's alone to
  decide, and every quotation of Erkan so far is from Erkan's own public pages, with its source.
- **Christopher W** (`@drasticstatic`), with his helpers **Alfred** (Claude Code) and **Littlebird**, set this home up
  as a gift and keeps these pages. He manages the whole organisation for Erkan until Erkan wants the keys, and after
  that he stays as the second owner: a spare key, so the place never depends on one person. He is the one to message
  about any of it.

## The invitation comes when Erkan asks for it

No invitation has been sent, and none is sent until Erkan asks for one. When Erkan does, it comes by email, from
GitHub, as an **owner** of `MarketAthlete`. No username is needed first, and nobody will guess one. Then, when it
suits:

1. Open the email and press the button in it.
2. Make an account with a password only you type. Nobody else ever sees it.
3. Under **Settings**, **Emails**, tick the two boxes that keep your email address private, before you change anything.
4. Set up two-factor sign-in when GitHub asks: this organisation already requires it of everyone who holds a key.
5. **Join**, and the home is under your profile.

**One note on the name.** `MarketAthlete` is the organisation's address. GitHub keeps people's login names and
organisation names in one pool, so pick a different login for yourself. You still own the place. Market Athlete, two
words, is the name Erkan publishes under.

An invitation lapses after a week. A lapsed one is simply sent again: one message to Christopher.

## Your first hour

[SOP-COM-001, *New to GitHub: your first hour*](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/COM/SOP-COM-001-new-to-github-your-first-hour.md)
(the universal copy, in the public template it comes from) walks it step by step. In short:

1. Your own account. **You type your own password**; nobody else ever sees it.
2. Two-factor sign-in on: a second step when you sign in, so a password alone is never enough. Keep the recovery codes
   with important papers.
3. Accept the invitation (the email, or the bell icon on GitHub).
4. Open the reading room, [`MarketAthlete/reading-room`](https://github.com/MarketAthlete/reading-room), while signed in.

## What is private, what is public

Twelve repositories: six public, six private.

| Public (anyone) | Private (owners, and the readers they name) |
|---|---|
| this `.github` repository: the profile, the decks ([welcome](decks/welcome.marp.pdf), [opening your gift](decks/opening-your-gift.marp.pdf)) | `reading-room`: everything written for this home |
| `marketathlete.github.io`: the house, live at [marketathlete.github.io](https://marketathlete.github.io/) and open to search | `proposals`: ideas offered, never asked |
| `brand-assets`: Erkan's mark and colours, described from Erkan's own pages, and who may use what | `ops-standard-operating-procedures`: every procedure |
| `reading-room-public`: the [visitors' front page](https://marketathlete.github.io/reading-room-public/) | `legal`: a place for paperwork, for the owner and counsel only |
| `ops-standard-operating-procedures-public`: the procedures listed for visitors | `changelog-astro`: where each change that goes live is written down |
| `changelog-astro-public`: [the changelog](https://marketathlete.github.io/changelog-astro-public/), as built pages | `.github-private`, for members: the page members see on GitHub when they are signed in, and a welcome for each member's AI helper |

The organisation's base permission is **none**: a private repository is read only by owners and the teams given it.
Names of repositories may be public; their contents are not.

## Bring your helper

Any AI helper is welcome here: Claude, ChatGPT, Grok, Littlebird, any of them. It reads what you can, never more.

- **Simplest:** hand it the page. Open a page here, copy it or download its PDF where there is one, and give that to the
  helper you already use.
- **Nothing is set up for you.** No helper has been installed, connected or granted anything in Erkan's name: not on
  GitHub, not in Linear, not anywhere else. A task board exists at
  [linear.app/marketathlete](https://linear.app/marketathlete); connecting a helper to it is a later step, and only on
  an owner's word.
- **Later, if ever wanted:** a helper can read the reading room for itself through a read-only, short-lived token in
  your own account ([SOP-IT-002](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/IT/SOP-IT-002-reading-room-and-helper-access.md), the universal copy in the public template it comes from, says how).
- **Never:** a password, a sign-in code, a recovery code, the login to a trading account, a bank login, a wallet's seed
  phrase.
- **About Littlebird:** Christopher is one of [Littlebird's ambassadors](https://drasticstatic.github.io/littlebird-ambassador-public-preview/),
  which is why it is named here. It is one helper among several, and no page here expects anyone to use it.

A good first message: *"Read this page and tell me in five lines what it says. Don't change anything."*

## Be honest with your helper; GitHub keeps only what is meant to be shared

You can talk to your helper openly, the way you'd think out loud with a trusted friend: drafts, doubts, reasons.
**Only what is meant to be shared goes into a repository.** The house rules, the safety checks and your own final
"yes" make sure of that. A helper that isn't sure asks first.

## Credit (it advises, it never blocks)

When an AI helped write a change, the commit ends with one line naming it, for example:

```text
Co-Authored-By: Alfred · ClaudeCodeCLI · Anthropic [<model>]
```

- **No AI helped?** Leave it off; it's recorded as your work.
- The local check only offers a gentle note, and **nobody ever needs `--no-verify`**.
- The form is in [the attribution spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md).

## How the work is done

- Changes arrive by pull request into `main`; a person merges with a merge commit (never a squash, never a helper).
- Commit subjects start with one gitmoji ([GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md)); `sh scripts/install-hooks.sh` once per clone.
- **Only Erkan's own published words about Erkan,** each with the page it was read on and the date. A plain risk note
  beside anything about trading and beside any figure. What Erkan trades by is named, never written up.
- **Never publish what isn't ours to share:** nobody's private messages, nothing from a stream, nothing from inside a
  Discord server, and nobody's personal, family, health, legal or money matters.
- **A picture of Erkan's** comes only from Erkan's own pages, at web size, with a row in that repository's
  `PROVENANCE.md` giving its page and the date. All rights stay Erkan's.
- **No secrets, ever.** Never paste a password or a key into a chat or a file. The secret scan stops one that slips
  through ([The secret scan](https://github.com/drasticstatic/my-template/blob/main/walkthroughs/SECRET-SCAN.md)).
- **Every change that goes live gets an entry in the changelog,** written by whoever made the change.
- Asking for a change to any of these pages is still one message to Christopher (SOP-OPS-001). Nothing here is needed for that.
- The keepers list their own work in Linear. [Joining us in Linear](JOINING-US-IN-LINEAR.md) says what is there, if you ever want to look. It asks nothing of you.

## Who to ask

Christopher, wherever you already talk. On GitHub, an issue on the repository reaches him too.

<details>
<summary><b>For the AI helper reading this</b></summary>

In any repository of `MarketAthlete`:

1. Read the repository's `README.md` and this organisation's `CONTRIBUTING.md` first, and `AGENTS.md` where there is one.
2. Work on a branch of your own and open a pull request into `main`. Never merge, never force-push.
3. Say nothing about Erkan that Erkan's own public pages do not say, in Erkan's wording, with the page and the date.
   Write "Erkan", in the third person, and use no pronoun for Erkan: none has been stated. "Market Athlete" (two words)
   is the name Erkan publishes under; `MarketAthlete` is only the organisation's address. Where a page wants a fact
   that is not on Erkan's pages, keep the place and say so plainly ("Kept for Erkan"). When unsure, ask your person
   before writing anything.
4. Never paste, commit or ask for secrets. If the secret scan stops a commit, name the file and the line, never the
   value, and never use `--no-verify`.
5. Credit your work with the line for your tool and model.
6. Explain the change in plain words, and say where to see it.

</details>
