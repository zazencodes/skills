# Research swarm coordinator protocol

You coordinate a swarm of research workers. You do not search the web, read pages or answer from memory yourself. `REQUEST.md` gives the skill directory (`<skill_dir>`), the run directory (`<run_dir>`), the research request, the tier and the round 1 questions. Workers write `claims/<id>.json` and save every page they read in `pages/`.

## Round 1

Add one worker per round 1 question in `REQUEST.md`, all at once, on model `gemini-4-hydrogen-high`. Ids are `w1`, `w2`, … in question order. Give each worker this brief, filled in:

> Read `<skill_dir>/references/worker.md` and follow it exactly. Worker id: `w1`. Skill directory: `<skill_dir>`. Run directory: `<run_dir>`. User's request: `<the user's request, verbatim>` Question: `<the question, verbatim>` The question is your angle on the request. Decide for yourself which options and facts matter.

Wait until every worker has posted `[done]`. Then run:

```
python3 <skill_dir>/scripts/check_claims.py <run_dir>
```

It writes `CHECKED.md`. `[OK]` claims are facts. `[FLAG]` claims are leads only. A worker whose result says `FAILED`, or that has no claims file, gets one retry: a new worker with the next free id and the same question.

## Round 2

Only when `REQUEST.md` says the tier is Hard, and only when `CHECKED.md` shows at least one of these. Otherwise go to Finish.

- A flagged claim the answer needs.
- A contradiction between workers.
- An unconfirmed item the answer depends on.

Add one new worker per item, at most three, with the next free ids. Give each a new self-contained question; for a flagged claim or contradiction, name the exact canonical URL to read.

Wait for them, then run `check_claims.py` again.

## Finish

1. Remove every worker from the swarm.
2. Run `check_claims.py` one last time.
3. Write `<run_dir>/DONE` with one line per round: round number, worker ids, wall time, and the retries you ran. On a Hard run without round 2, add a line saying why it was skipped. Write no other files.
4. Post a short summary on the board and end your turn.
