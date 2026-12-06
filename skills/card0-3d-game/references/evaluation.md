# Playable? Interesting? Measure, change one thing, measure again

"It runs" is the start. A game is done when it is **playable** (a list of
facts that all hold) and **interesting** (numbers in the range good party
games sit in), and a person has played it once.

```bash
npm run game -- check <folder>     # does it run: crashes, stuck states, leaks, scenarios
npm run game -- eval  <folder>     # playable? interesting? writes EVAL.md
npm run game -- sim   <folder> --games 1 --log 1   # read one game through
```

`eval` plays whole games with `bot.ts` in every seat (random moves when there
is none), estimates how long each would take people, and prints one line per
problem: what was measured, what it means at the table, what to change. In
the Card0 app the Game Studio gets the same report at the end of every check.

## Playable: gates (`FIX`)

All must hold. `eval` exits with an error while one fails.

| Id | The fact | Usual fix |
|---|---|---|
| `breaks` | No game stops in the middle | The rule that leaves nobody able to act, or offers an action it then refuses |
| `no-ending` | Every game ends | A fixed number of rounds, or a counter every round moves |
| `no-timer` | Every wait has a timer | `timer` from every `apply` that leaves someone to act, `meta.startTimer` for the first step |
| `bare-text` | No text step shows an empty box | 3 suggestions built from what that seat knows |
| `idle-seat` | Every seat makes a real choice | A guess, a vote or a bet for every role each round |

`check` covers the rest: nobody sees what they should not (the leak check),
and the rules do what `scenarios.ts` says.

## Interesting: signals (`WEAK`)

| Id | Measured | In range | Outside it means |
|---|---|---|---|
| `length` | Estimated minutes per game | 10–20, never over 30 | Over before anyone is in it, or it outstays its welcome |
| `few-choices` | Real choices per player per game (2+ options, or free text) | 3 or more | Players mostly watch |
| `busywork` | Share of steps that are one forced tap | under 50% | Much of the game is pressing OK |
| `long-wait` | Longest stretch one seat has nothing to decide | under 150 s | Long turns of other people |
| `seat-order` | Each seat's share of the wins | about 1/players | Going first or last is an edge |
| `ties` | Games with shared winners | under 35% | Scoring too coarse to tell players apart |
| `one-side` | Each side's share of the wins (team games, with a bot) | no side over 70% | The role you are dealt decides the game |
| `blowout` | How far the winner ends ahead of second | under 50% | Decided long before the end |
| `no-comeback` | Winners who were behind at half-time | 15% or more | Whoever leads early wins |
| `no-skill` / `all-skill` | How much more often a seat wins playing `bot.ts` among random players | 1.2–4× | Under: choices don't matter. Over: a newcomer never wins |

Two things make the numbers mean something:

- **`bot.ts` must reason** from what its seat can see, like an average
  player. A bot that reads hidden state, or picks at random, makes skill and
  balance worthless. Without a bot, only length, choices, waiting and timers
  are measured.
- **Keep the running scores in `state.scores`** (one number per seat), and
  final scores in `result.scores` keyed by seat, so close finishes and
  comebacks can be measured.

## The loop

1. Fix every `FIX` line.
2. Take the **first** `WEAK` line. Change **one** thing: a score value, a
   timer, who acts when. Tune data before code.
3. Run `eval` again. `EVAL.md` keeps one row per run; compare.
4. Stop after three rounds without improvement, or when nothing is out of
   range. Never trade a `FIX` for a `WEAK`.

A `WEAK` line can be the design itself: a long wait in a game where listening
*is* the game. Then keep it and write down why.

When a side or role wins too often, read one game (`sim --log 1`) and decide
whether the **rules** or the **bot** cause it. If a role wins on the luck of
the draw, change the scoring. If the bot plays one side badly, fix the bot.

## What the numbers cannot see

They find games that cannot be fun. They cannot hear a table laugh. Before
publishing, answer these in one line each; an empty line is the weak spot.

1. The moment: "the table shouts when …"
2. What can a player check a claim against?
3. Who shares information with whom, and do they know it?
4. What is each role doing while others act?
5. What does the reveal show that players did not know?

Then play one full game per role on the dev table, as a newcomer. Tell the
user what was measured and what only people at a table can judge.
