# ia-qa-com/eval-action

> Gate your CI/CD pipeline on LLM quality. Runs `.ia-eval.yaml` evaluation contracts through [IA-QA](https://www.ia-qa.com).

---

## Usage

```yaml
- uses: ia-qa-com/eval-action@v1
  with:
    contract: evals/rag-pipeline.ia-eval.yaml
    api_key_groq: ${{ secrets.GROQ_API_KEY }}
```

The action posts the contract to `https://www.ia-qa.com/api/eval/run`, which runs your scenarios against the real model, and fails the step unless the verdict is `PASS`.

A failed assertion fails its scenario whatever the score, and a check that could not decide is never a pass. How a scenario is judged is in [the specification](https://github.com/ia-qa-com/eval-spec#how-a-scenario-is-judged). What changed in 1.1, and why a gate can turn red: [changelog](https://github.com/ia-qa-com/eval-spec/blob/main/CHANGELOG.md).

**Pin a version if you need stability.** `@v1` follows every 1.x, `@v1.1.0` never moves.

---

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `contract` | ✅ | | Path to the `.ia-eval.yaml` file |
| `api_key_openai` | | `''` | OpenAI API key |
| `api_key_anthropic` | | `''` | Anthropic API key |
| `api_key_groq` | | `''` | Groq API key (free tier available) |
| `api_key_google` | | `''` | Google AI API key |
| `api_key_deepseek` | | `''` | DeepSeek API key |
| `api_key_xai` | | `''` | xAI API key |
| `api_key_mistral` | | `''` | Mistral API key |
| `api_key_hf` | | `''` | Hugging Face token |
| `fail_on_fail` | | `true` | Fail the step if the verdict is not `PASS` |
| `min_score` | | `''` | Override `min_score` for every scenario of the contract (0–100) |
| `api_url` | | `https://www.ia-qa.com/api/eval/run` | Override for self-hosted backends. Must be https, or http on localhost |

## Outputs

| Output | Description |
|--------|-------------|
| `verdict` | `PASS` \| `FAIL` \| `PARTIAL` |
| `score` | Average score across scored scenarios (0–100), `n/a` when none was scored |
| `passed` | Number of passing scenarios |
| `failed` | Number of failing scenarios |
| `errors` | Number of scenarios with no answer, or a check that could not decide |
| `total` | Total number of scenarios run |

`PARTIAL` means nothing failed, but something could not be judged: read `errors` before you treat it as a pass.

---

## Examples

### RAG pipeline gate

```yaml
name: LLM Quality Gate
on: [push, pull_request]

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run RAG eval
        uses: ia-qa-com/eval-action@v1
        with:
          contract: evals/rag-pipeline.ia-eval.yaml
          api_key_openai: ${{ secrets.OPENAI_API_KEY }}
```

### Continue on failure, read the verdict

```yaml
      - name: Run eval
        id: eval
        uses: ia-qa-com/eval-action@v1
        with:
          contract: evals/my-feature.ia-eval.yaml
          api_key_anthropic: ${{ secrets.ANTHROPIC_API_KEY }}
          fail_on_fail: false

      - name: Post result to PR
        run: |
          echo "Verdict: ${{ steps.eval.outputs.verdict }}"
          echo "Score: ${{ steps.eval.outputs.score }}/100"
```

### Free models via Groq

Add to your contract:

```yaml
metadata:
  model: openai/gpt-oss-20b
  provider: groq
```

Then pass your own key from the [Groq free tier](https://console.groq.com):

```yaml
      - uses: ia-qa-com/eval-action@v1
        with:
          contract: evals/my-test.ia-eval.yaml
          api_key_groq: ${{ secrets.GROQ_API_KEY }}
```

Without any key the action falls back on a shared free key that gets rate limited: scenarios then read as errors and the verdict is `PARTIAL`, which fails the step. Use your own.

---

## The `.ia-eval.yaml` format

See [ia-qa-com/eval-spec](https://github.com/ia-qa-com/eval-spec) for the full specification and examples.

---

## What leaves the runner

Your contract and your API keys are sent to `www.ia-qa.com`, which calls the provider you chose; the prompts and the model's answers go through it. The keys are used for the duration of the request; this endpoint's code writes neither the keys, the contract nor the answers anywhere. It increments an anonymous counter of runs and of runs from this action, recognised by its `User-Agent`.

For full control, self-host the backend and set `api_url`.

On the runner itself, keys never appear as command arguments, and model answers stay out of the log. The step summary shows, for each scenario that did not pass, its id, its score, the checks concerned and the provider's error message if there was one. Check that this is acceptable if your repository's Actions summaries are public.

---

## License

[MIT](LICENSE)
