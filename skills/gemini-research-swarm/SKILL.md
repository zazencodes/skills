---
name: gemini-research-swarm
description: Delegate substantial web research to a Gemini 4 Hydrogen swarm (agy /swarm) only when explicitly requested. Not for ordinary research or quick searches.
---

# Gemini Research Swarm

You are the research lead. A Gemini 4 Hydrogen swarm does the searching and reading: an `agy` coordinator in tmux adds one worker per question, the workers post on the swarm board, and the user can watch it all live. You split the user's request into open questions, launch the swarm, check its claims and write the answer. Do not search the web or fetch pages yourself, and do not fill gaps from your own memory. Invoke this skill only when the user asks to use Gemini, Hydrogen, `agy` or a swarm for research.

`<skill_dir>` below is this skill's directory.

## Pick the tier

Before launching, write one line naming the tier and why. If you are torn between tiers, pick Medium.

| Tier | When | Workers |
|---|---|---|
| **Easy** | One fact or a few facts with an obvious authoritative source: a version, date, price, link, or "what is X". | 2 |
| **Medium** | How something works, a comparison of a few options, or a summary across several sources. | 3 |
| **Hard** | Contested, poorly documented, fast-moving or deeply technical; several linked unknowns; or the answer drives a costly decision. | 6, then up to 3 in round 2 |

- **Easy**: worker 1 asks the question directly. Worker 2 asks for the same facts from a different angle, for example the changelog or package registry instead of the docs, so the two answers check each other.
- **Medium and Hard round 1**: different sub-questions that together answer the request.
- **Hard round 2** runs only when round 1 leaves a flagged claim, a contradiction between workers, or an unconfirmed item the answer depends on. The coordinator writes its questions after round 1.

## Write each question

The user asked the question; the swarm decides how to answer it. Your job is to split the request, not to improve it.

- **Stay as open as the user was.** Name a product, option, criterion, platform or constraint only if the user did, or if the request can't be understood without it. Do not supply candidates from your own knowledge, even as examples: workers check what you list and miss what you don't.
- **No checklists.** Do not tell workers which facts to report for each option. They decide what matters.
- **Do not widen the scope.** Add no topic the user did not raise.
- **Add only the context a stranger needs** to understand the request: what "this" refers to, and a URL, version or date the user gave.
- **One angle per worker.** Split along the parts of the user's own request. If it has fewer parts than the tier has workers, give several workers the same open question with different starting points, such as official sources, practitioners' experience, or recent releases.

For "what else can I use for this, and can I add singing?":

- Bad: "Cover Sonic Pi, SuperCollider and Csound. For each, state the license, latest version, price and WAV export."
- Good: "What are the best ways to make music with code today?"
- Good: "How can someone add realistic singing to music they make with code?"

An Easy request for a specific fact stays specific, because the user was specific.

## Launch

1. Create the run directory:

    ```bash
    RUN=~/.cache/gemini-research-swarm/runs/$(date +%Y%m%d-%H%M%S)-<slug>
    mkdir -p "$RUN/claims" "$RUN/pages"
    ```

2. Write `$RUN/REQUEST.md`: the skill directory and run directory as absolute paths, the user's request word for word under `User's request`, any context a stranger needs in one to three sentences, the tier, and the round 1 questions as a numbered list.
3. Load the `tmux-agent-plane` skill and start the coordinator. The prompt must begin with `/swarm`; agy only starts a swarm when the user's message starts with that command.

    ```bash
    tmux-agent-plane spawn agy "/swarm Read $RUN/REQUEST.md and <skill_dir>/references/coordinator.md, then run the research exactly as they describe." \
      --in window --cwd ~/.cache/gemini-research-swarm/workspace --name <slug>-swarm -- --model gemini-4-hydrogen-high
    ```

    `~/.cache/gemini-research-swarm/workspace` is an empty folder agy already trusts. If agy stops at a folder-trust prompt, the folder is missing or untrusted: tell the user rather than trusting another folder.
4. Tell the user the agent's name and window, and that `alt+s` in that window opens the swarm board.

## Wait

The coordinator writes `$RUN/DONE` when the swarm has finished. Its pane goes idle while workers run, so its state is not a completion signal. Wait in the background:

```bash
until [ -f "$RUN/DONE" ]; do sleep 20; done
```

A Medium round takes about 3 to 5 minutes, a Hard run about 10. If it is still running after 30 minutes, `tmux-agent-plane read <slug>-swarm` and report what it is stuck on.

## Read the results

Run the check yourself; never rely on the coordinator's summary:

```bash
python3 <skill_dir>/scripts/check_claims.py "$RUN"
```

It prints each worker's answer, claim counts, flagged claims and unconfirmed items. `$RUN/CHECKED.md` has every claim with its quote; open it to check a specific claim.

- State as fact only `[OK]` claims: the quote was found on the page at the cited URL, and a worker saved that page. A `[FLAG]` claim is a lead, not a fact.
- A worker marked `FAILED` produced no checked claims. Report it as failed if the coordinator's retry also failed.
- In an Easy run, compare the two workers. If they disagree, the disagreement is a gap.
- `$RUN/DONE` lists the rounds, workers and retries.

## Answer

Give a synthesis, not the raw reports. Link each fact to the URL its `[OK]` claim came from. Say plainly what stayed unconfirmed. Leave the swarm agent running; close it with `tmux-agent-plane kill` only when the user asks.
