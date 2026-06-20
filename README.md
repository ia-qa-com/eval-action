# ia-qa-com/eval-action

> Gate your CI/CD pipeline on LLM quality. Runs `.ia-eval.yaml` evaluation contracts via [IA-QA](https://ia-qa.com).

---

## Usage

```yaml
- uses: ia-qa-com/eval-action@v1
  with:
    contract: evals/rag-pipeline.ia-eval.yaml
    api_key_openai: ${{ secrets.OPENAI_API_KEY }}
```

The action posts the contract to `https://www.ia-qa.com/api/eval/run`, runs your scenarios against real model APIs, and fails the step if the verdict is not `PASS`.

---

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `contract` | ✅ | | Path to the `.ia-eval.yaml` file |
| `api_key_openai` | | `''` | OpenAI API key |
| `api_key_anthropic` | | `''` | Anthropic API key |
| `api_key_groq` | | `''` | Groq API key (free tier available) |
| `api_key_google` | | `''` | Google AI API key |
| `fail_on_fail` | | `true` | Fail the step if verdict is FAIL or PARTIAL |
| `api_url` | | `https://www.ia-qa.com/api/eval/run` | Override for self-hosted backends |

## Outputs

| Output | Description |
|--------|-------------|
| `verdict` | `PASS` \| `FAIL` \| `PARTIAL` |
| `score` | Average score across scenarios (0–100) |
| `passed` | Number of passing scenarios |
| `failed` | Number of failing scenarios |
| `total` | Total scenarios run |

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

### Multiple contracts

```yaml
      - name: Eval — RAG pipeline
        uses: ia-qa-com/eval-action@v1
        with:
          contract: evals/rag-pipeline.ia-eval.yaml
          api_key_openai: ${{ secrets.OPENAI_API_KEY }}

      - name: Eval — Guardrails
        uses: ia-qa-com/eval-action@v1
        with:
          contract: evals/guardrails.ia-eval.yaml
          api_key_openai: ${{ secrets.OPENAI_API_KEY }}
```

### Continue on failure, read verdict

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

### Free models via Groq (no paid API key needed)

Add to your contract:
```yaml
metadata:
  model: llama-3.3-70b-versatile
  provider: groq
```

Then:
```yaml
      - uses: ia-qa-com/eval-action@v1
        with:
          contract: evals/my-test.ia-eval.yaml
          api_key_groq: ${{ secrets.GROQ_API_KEY }}
```

Groq has a free tier — sign up at [console.groq.com](https://console.groq.com).

---

## The `.ia-eval.yaml` format

See [ia-qa-com/eval-spec](https://github.com/ia-qa-com/eval-spec) for the full specification and examples.

---

## Privacy

> **Your API keys are sent to ia-qa.com to make LLM calls on your behalf.**
> They are used only for the duration of the request and never stored.
> For maximum control, self-host the backend and override the `api_url` input.

---

## License

MIT
