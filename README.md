# Qdrant Skills Eval

Reproducible benchmarks for [qdrant/skills](https://github.com/qdrant/skills). Compares Claude's answers with and without Qdrant skills loaded.

## Method

Each eval runs `claude -p` with a Qdrant scaling question, once with skill context injected and once without. Responses are graded against 5 assertions per eval by a separate Claude call. Each configuration runs 5 times to measure variance.

- **Model**: Claude Opus 4.6 (1M context)
- **Evals**: 6 scenarios (latency diagnosis, multitenancy, time-window rotation, resharding, version upgrade, QPS tuning)
- **Runs**: 5 per configuration (with_skill, without_skill)
- **Total**: 60 runs

## Results

| Metric | With Skill | Without Skill | Delta |
|--------|-----------|---------------|-------|
| Pass Rate | 96% ± 8% | 65% ± 24% | +31% |
| Response Time | 24.8s ± 6.1s | 45.5s ± 23.8s | 1.8x faster |
| Output Size | ~759 tokens | ~875 tokens | 13% fewer |

Skills improve accuracy by 31 percentage points, cut response time nearly in half, and produce more focused answers with lower variance.

### Per-eval breakdown

| Eval | With Skill | Without Skill | Delta |
|------|-----------|---------------|-------|
| 1: Latency diagnosis | 88% | 60% | +28% |
| 2: Tenant scaling | 100% | 68% | +32% |
| 3: Time window rotation | 100% | 32% | +68% |
| 4: Resharding | 92% | 84% | +8% |
| 5: Version upgrade | 96% | 84% | +12% |
| 6: QPS tuning | 100% | 60% | +40% |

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
- [Blog post](https://qdrant.tech/blog/qdrant-skills-release/) - full writeup with examples
