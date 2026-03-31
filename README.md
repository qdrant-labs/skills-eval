# Qdrant Skills Eval

Reproducible benchmarks for [qdrant/skills](https://github.com/qdrant/skills). Compares Claude's answers with and without Qdrant skills loaded.

## Method

Each eval runs `claude -p` with a Qdrant scaling question, once with skill context injected and once without. Responses are graded against 5 assertions per eval by a separate Claude call. Each configuration runs 5 times to measure variance.

- **Model**: Claude Opus 4.6 (1M context)
- **Evals**: 6 scenarios (scaling, multitenancy, time-window rotation, resharding, version upgrade, QPS)
- **Runs**: 5 per configuration (with_skill, without_skill)
- **Total**: 60 runs

## Results

| Metric | With Skill | Without Skill | Delta |
|--------|-----------|---------------|-------|
| Pass Rate | 96% ± 8% | 75% ± 25% | +21% |
| Variance | Low | High | |

Skills improve pass rate by 21 percentage points and dramatically reduce answer variance.

## Structure

```
evals.json                    # eval prompts and assertions
iteration-1/
  benchmark.json              # aggregated stats
  benchmark.md                # human-readable summary
  eval-{1..6}/
    with_skill/
      run-{1..5}/
        outputs/response.md   # model response
        grading.json          # assertion pass/fail with evidence
        timing.json           # response time
        eval_metadata.json    # prompt and assertions
    without_skill/
      run-{1..5}/
        (same structure)
```

## Reproducing

```bash
# clone both repos
git clone https://github.com/qdrant/skills
git clone https://github.com/qdrant-labs/skills-eval

# run the eval script from the skills repo
cd skills
python3 scripts/run_eval.py
```

## Related

- [qdrant/skills](https://github.com/qdrant/skills) - the skills themselves
- [Blog post](https://qdrant.tech/blog/skills-launch/) - full writeup with examples
