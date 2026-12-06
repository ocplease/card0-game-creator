# Designing the play

Read this before stage 1, and again whenever someone says a game is "weak",
"boring" or "has no aha moment". A game that passes every check and surprises
nobody is not done.

## From a request to a game: abstract to concrete

Work down this ladder in order. Each step narrows the one before it.

| Step | Question | Output | Where |
|---|---|---|---|
| 1. Brief | Who plays, how many, what mood, how much talk, how long, what theme? | Six lines, defaults filled in | [mechanisms.md](mechanisms.md) |
| 2. Engine | Which proven tension fits that brief? | One engine (A–L) and at most one twist | [mechanisms.md](mechanisms.md) |
| 3. Moment | When does the table shout? | One sentence, then the game in three sentences | below, 1–2 |
| 4. Information and scoring | Who knows what, what can be checked, what pays? | The deal, the public fact, the score lines | below, 3–11 |
| 5. Build, measure, iterate | Is it playable? Is it interesting? | `EVAL.md` in range, one game played per role | [evaluation.md](evaluation.md) |

If step 3 will not come, the engine is wrong for the brief: go back to step 2.

The method below is the one behind small-box Japanese party games: one
twist, a handful of cards, three sentences of rules, and the depth comes from
the players.

## The method

1. **Start from the moment, work backwards.** Write one sentence: "the table
   shouts when …" (two players find out they were in the same room all along;
   the quiet one was the thief). Every rule either sets that moment up or pays
   it off. No sentence, no game yet.
2. **One twist, one talking rule.** The whole game fits in three sentences a
   grandparent can follow. Cut every phase, resource and exception that does
   not feed the moment.
3. **Every claim is checkable.** Each player holds a private fact (a card, a
   number, a room); what they say can agree or clash with someone else's
   private fact. If players read out prepared text, or nothing said can be
   tested, the vote is a coin flip.
4. **Deal information that overlaps in part.** Some players share a fact,
   others don't, and nobody is told who. Write clues so the first ones fit two
   answers and only later ones pin it down. Honest players then look guilty,
   a bluffer has somewhere to hide, and the reveal corrects a belief the
   players built themselves. That correction is the aha.
5. **One public fact to reason from** (how many pairs exist, how many spies,
   the sum of all cards). It turns guessing into deduction: "only one pair
   exists and those two already matched, so she is lying".
6. **Evidence arrives in steps.** A lap of single clues → the public fact →
   free talk → a secret choice. Each step must be able to change a mind.
7. **Everyone has a job all the time.** The hidden role scores by actively
   fooling people (per player misled), not only by surviving. Others score for
   their own correct read as well as the group result, so a sharp player is
   paid even when the table votes wrong.
8. **The structure never leaks the secret.** Hidden role drawn at random every
   round (never by seat order); first speaker random (never "after the
   thief"); every role has the same steps, taps and timers.
9. **Commit in secret, reveal together.** Lock choices privately, then flip
   everything in one show, with scores that explain themselves in a sentence.
10. **Short independent rounds** (2–4 minutes, 3 rounds, new deal each time),
    and a little chance in the deal (sometimes nobody shares anything) so
    players can never assume the pattern.
11. **Anyone can play.** Each text step offers 3 suggestion chips built from
    that player's own secret; one hard filter stops the secret word itself.
12. **Test the fun with numbers.** Give `bot.ts` real reasoning from what its
    seat can see, then run `npm run game -- eval` and work the loop in
    [evaluation.md](evaluation.md). For hidden-role games also read
    `BALANCE.md` per role (`sim`, with a `tally` in `bot.ts`): hidden role
    caught in about 30–50% of rounds; points per round within about 25%
    between roles; every score line used in at least 1 game in 5.

## Diagnosing a weak game

Run `npm run game -- eval` first; then name the fault before touching code,
and tell the user in one sentence. The right-hand numbers are steps of the
method above.

| Symptom | Cause | Fix |
|---|---|---|
| The vote feels like a guess | Nothing said can be checked | Give everyone a private fact that others' words can clash with (3) |
| Nobody is ever surprised | Everyone has the same information, or all different | Partial overlap + ambiguous first clues (4) |
| Talk goes in circles | No shared anchor | Add one public fact (5) |
| The hidden role is obvious | Seat rotation, speaking order or waiting gives it away | Randomise; same steps for all (8) |
| Some players just watch | Only the team result scores | Personal scoring for one's own read; the bluffer scores per player fooled (7) |
| One role always wins | Scoring pays the role, not the play | Rebalance with `sim` (12) |

## Worked example: "Who Stole the Pie?"

**Before.** Each guest got an alibi card and read it out; everyone voted for
the thief. The thief rotated by seat and talk started with the seat after the
thief. Faults: alibis could not be checked against anything (3), no shared
information (4), and the order told the table who the thief was (8).

**After.** The moment: "you were in the Drawing Room too?!"
- Every guest gets a Room card. Some guests share a room (two at most), some
  are alone, nobody is told. Sometimes everyone is alone. One random guest is
  the Pie Thief and has no room.
- One talking rule: never say a room's name. Each player gives one hint about
  their room; the first hints of each room also fit another room.
- The Butler then announces how many guests had company: the public fact.
- Free talk, then in secret: "who was in my room, or was I alone?" and "who
  is the thief?". All cards flip at once.
- Scoring: a guest gets +1 for the right roommate answer, +1 for pointing at
  the thief, +1 more each if the thief has the most votes. The thief gets +2
  for not being top-voted and +1 per guest who named them as roommate.

So the thief's best play is to slip into an apparent pair, guests must work
out whether their "roommate" is real, and the Butler's count lets a careful
player prove a lie. First scoring gave the thief 3.0–3.7 points a round
against about 1 for guests; after adding the Butler's count, the personal
points and a reasoning bot, 400 simulated games gave thief 1.8–2.0 vs guest
1.3–1.6, thief caught 20–30% of rounds, seats fair.

`eval` on both versions: the old game had 26 of 40 signals in range (93% of
4-player games ended in a shared win, nobody ever came from behind); the new
one 40 of 45, with a thinking player winning 1.4–3.7× as often as a random
one. It still flags ties at 7 players (43%) and few comebacks at 4: the next
things to tune.
