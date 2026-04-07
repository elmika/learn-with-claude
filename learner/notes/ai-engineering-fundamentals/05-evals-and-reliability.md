# Module 5: Evals & Reliability — Key Models

## 1. Why traditional tests don't work

LLM outputs are non-deterministic and "correct" is often subjective. There's no clean true/false — evals measure fuzzy quality.

## 2. Three eval approaches

- **Exact match / rule-based** — fast and reliable, but only works for constrained outputs (valid JSON, multiple choice). Breaks on open-ended questions or format ambiguity.
- **LLM-as-judge** — send output to another model with a rubric. Flexible, works on open-ended answers. Weakness: you're trusting a model to judge a model (biases, blind spots). Common pattern: use a large model to evaluate a smaller one (*scalable oversight*).
- **Human eval** — ground truth. Slow and expensive, but catches subtle failures. Used to build golden datasets and calibrate LLM judges.

## 3. RAG-specific failure modes

Each maps to a different pipeline stage:

| Failure | What it means | Pipeline stage |
|--------|--------------|----------------|
| **Faithfulness** | Answer contradicts or goes beyond retrieved chunks | Generation |
| **Relevance** | Wrong chunks were retrieved | Retrieval |
| **Groundedness** | Claims not traceable to source (model used training data instead) | Augmentation |

RAGAS scores these three automatically.

## 4. A practical eval pipeline

1. **Build a test set** — 20–50 hand-curated question/answer/source triples
2. **Run your system** — capture retrieved chunks + model answer for each question
3. **Score with an LLM judge** — rate faithfulness, relevance, groundedness
4. **Track over time** — the trend matters more than a single score; use it to compare changes (e.g. new embedding model, different chunk size)

Tools: RAGAS, LangSmith, Braintrust.
