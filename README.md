# Pocket Arena

A free Claude Code plugin that holds a small contest for your request. Type one command, then what you need. Three drafts, each written differently, compete. A judge who can't tell which is which scores them. Claude finishes the winner.

Kept small for Pro plans: 4 AI helper runs, 6 in full mode. Better answers aren't guaranteed.

[فارسی](README.fa.md)

## Use it

```
/pocket-arena:pocket-arena a friendly message asking my landlord to fix the heating
/pocket-arena:pocket-arena full three titles for my video about old bicycles
```

If you copied the files by hand, the command is `/pocket-arena`.

| | quick (default) | full |
|---|---|---|
| Drafts | 3 | 4 |
| Checks | 1 judge | 1 critic, then 1 judge |
| Helper runs | 4 | 6 |
| Tokens used by the helpers in our tests | about 17,000 to 31,000 | about 52,000 |

The main chat uses some more on top of that. The helpers run on Sonnet, with one tool (reading files) and without your project rules, which keeps them small.

**Good for:** titles, opening lines, messages, short scripts, ideas.
**Not for:** facts, sums, simple fixes, or anything with one right answer. For plans, compare the result with a normal answer.

## Install

You need Claude Code. In a Claude Code session, type these two lines:

```
/plugin marketplace add amirhoseinshahedi9/pocket-arena
/plugin install pocket-arena@pocket-arena-market
```

Then start a new chat.

**By hand:** copy the folder `skills/pocket-arena` into `.claude/skills` in your home folder, and the two files in `agents` into `.claude/agents`. Then start a new chat.

## Does it work?

We ran a small test in December 2026: three jobs, each compared with one normal answer from Opus 5.6. ChatGPT chose the better text without knowing which was which, four times per job, with the order swapped.

| Job | Arena chosen |
|---|---|
| Opening of a README (quick) | 4 of 4 |
| Short Persian message (quick) | 4 of 4 |
| Four-week plan for a cafe (full) | 0 of 4 |

Three jobs are far too few to prove anything, and the votes on one job are not independent. The people who made the plugin also ran the test. After it, we added a last step that compares the result with the plain draft. In one more run, for a Persian video title, that step chose the plain draft, because the winner was hardly better. For very short texts the drafts can come out almost the same. After these runs we made small fixes to the instructions (the `full` switch, failed helper runs, the last comparison) and did not repeat the test.

## Safety

The helpers can only read files. They cannot write, run commands or go online. Only you can start the plugin; Claude cannot start it by itself.

## Made by

[Amirhosein Shahedi](https://github.com/amirhoseinshahedi9), who started and directed the project for people on small plans. Designed and written together with Claude.

## Thanks

The idea of drafts that compete comes from [Arena](https://github.com/Jakeschincariol/arena-skill) by Jake Schincariol, which can run up to 100 competitors (595 helper runs, by its own README). Pocket Arena was written from scratch and is not connected to it. If you have a big plan and an important job, try Arena.

MIT licence.
