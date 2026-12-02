# CLAUDE.md

This is a UofT MEng research project. We're trying to predict whether the moving party wins an appeal at the Federal Court of Appeal (FCA), using only the lower court's decision. The model never sees the appeal court's reasons. The open question is which architecture and which open-weight model actually help, and where the signal comes from.

This file is for rules, commands and gotchas. Results don't go here. They go in `docs/RESEARCH-LOG.md`, and its latest summary section is the first thing to read when you start a session. Other useful docs: `docs/EVALUATION-PROTOCOL-V2.md` (methodology), `docs/PREREGISTRATION.md` (pre-set hypotheses and rules), `docs/REPLICATION.md` (how to rebuild everything) and `docs/RUN-REGISTRY.md` (every run with its command).

## Ground rules

- Open-weight reasoning models only, called through OpenRouter. No closed models and no non-reasoning models. Free `:free` endpoints are for testing plumbing only, since they can train on prompts and their results didn't track the paid models.
- Spend money where it helps decide something. Don't save money in ways that change model behaviour, so no merging or batching calls, no reusing old runs, and no clipping the lower decision. Tell me the cost before anything over about $2, and ask for a top-up instead of stalling.
- Stage every run: 10 cases, then 30, then all of them. Stop on anything weird.
- Commit small and often with conventional messages (`feat(...)`, `fix(...)`, `docs(...)`, `test(...)`). Commit tests with the code they cover. Work on the experiment branch, and never merge to `main` or push other branches without asking.
- Keys live in `.env` only. Never print, log or commit them. Private data stays outside Git, in the folder `LEGAL_AI_PRIVATE` points to.
- After every result, three things have to be current: the research log, the Langfuse traces (check with `scripts/langfuse_reconcile.py <run>`) and the repo (clean, committed, pushed). Don't make extra documents unless I ask.
- Don't plan hosting or deployment until the research is done. Don't add LangGraph either, because the pipeline is linear.

## How we evaluate

- Use memory-free data only: FCA cases decided from 2025 onward, so the models can't have memorised them. Run the cutoff probe on every new model (`scripts/probe_cutoff.py`) before paying for it.
- The split is by decision date: Tune, Select and Confirm, plus a held-out test set. Tune on Tune, compare finalists once on Select, and run the frozen config once on Confirm. Test runs need `--final-test` and a frozen config in `configs/arch/frozen_*.json`, and they get logged in `docs/TEST-ACCESS-LOG.jsonl`. Never change a config after its test run. `scripts/clean_policy.py` refuses non-conforming runs before any API call.
- Every reason the judge gives has to cite a retrieved precedent and quote it word for word. Retrieval is date-filtered to before the hearing, so future citations must be zero.
- Hypotheses are pre-registered. Don't change them once a batch has started.
- Be honest about sample size. Report AUC with a bootstrap interval, raw accuracy, the share called "allowed", calibration and grounding metrics, plus paired differences against the control. With fewer than 20 allowed cases per split, we can't resolve differences under about 0.1 AUC, so say so. Don't name a winner on a partial case set.

## Pre-flight before any paid run

Write the result into the log:

1. The data is the clean pool and the right split.
2. No saved or reused stages anywhere.
3. A dry run prints every stage's prompt, input length and model, and I've read them.
4. The leak scan is done.
5. Provider, price, context and output limit have been read from the OpenRouter endpoints API, not from a third-party summary (those have been wrong more than once).
6. Unit tests pass.
7. The cost per case is estimated and stated.
8. The model's cutoff probe is clean.

## Commands

- Run an architecture: `python scripts/agents_v2.py --config configs/arch/<cfg>.json --cases configs/splits/<split>.txt --run v2_<name> [--limit 10] [--control] [--budget 10] [--dry-run N]`
- Metrics: `scripts/pipeline_metrics.py`, `scripts/citation_metrics.py <run>`, `scripts/retrieval_metrics.py <run>`
- Check the log's headline numbers against saved outputs (no model calls): `python scripts/verify_results.py`
- Tests: `python -m pytest tests/ -q`
- Back up data: `scripts/backup_data.py`. Restore it: `scripts/restore_data.py --tag <release>`

## Gotchas learned the hard way

- Reasoning models can spend the whole output budget on thinking and return nothing. A 16k ceiling caused every parse failure we had, so use 48k. A reply with no JSON gets one retry.
- Prompt caching only kicks in with a long identical prefix. Around 21k tokens got 99.7% cached, and around 3.6k got none. Keep the shared context first and put the stage-specific task last.
- Pin providers. Unpinned routing changed the output in 2 of 10 cases even at temperature 0. Pinned judges still drift by about ±0.03 AUC between runs, so use 3 samples and paired cases.
- The precedent library takes about 6 GB of memory per process. On a 16 GB machine, never run two processes that load it at once.
- OpenRouter returns 402 when too many large output reservations are open or the balance is low, and 429 when the upstream is rate-limited. Runs resume, so just rerun.
- Chain commands with `&&`, not `;`. A `;` chain will happily commit after the tests fail.
- Edit Python with the editor tool. Heredoc-built edit scripts mangled `\n` and `\b` escapes twice.
- Retrieval isn't fully deterministic. The embedding service returns slightly different vectors between calls, so roughly 1 in 20 authorities can swap.
- Long runs: start them detached with `nohup` and log to `artifacts/arch/_reports/`. If the machine stops, rerun the same command and finished cases are skipped.
- Update this file when a rule, command or gotcha changes. Keep it short.
