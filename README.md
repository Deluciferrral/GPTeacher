# GPTeacher

GPTeacher is a collection of GPT-4-generated instruction-tuning datasets organized into modular tracks for general instruction following, roleplay, and tool-use reasoning. The datasets are designed to be easy to inspect, filter, and adapt for Alpaca-style fine-tuning workflows.

## What's included

| Track | Purpose | Files | Example count |
| --- | --- | ---: | ---: |
| General Instruct | Broad instruction following, reasoning, wordplay, logic puzzles, and lightweight roleplay | 5 | 17,583-18,194 |
| Roleplay Instruct | Persona- and scenario-driven instruction examples | 5 | 3,146 |
| Toolformer | Examples that teach a model when and how to call predefined tools | 5 | 2,396-7,673 |

## Repository layout

```text
GPTeacher/
├── Instruct/      # General GPT-4 instruction-following datasets
├── Roleplay/     # Roleplay-focused instruction datasets
├── Toolformer/   # Tool-use / tool-calling instruction datasets
└── examples/     # Example notebook(s)
```

## Dataset format

Each JSON file is a list of records with the following fields:

```json
{
  "instruction": "The task or request the model should follow.",
  "input": "Optional additional context for the task.",
  "response": "The target assistant response."
}
```

This is intentionally close to the Alpaca dataset structure. If your training script expects an `output` field instead of `response`, rename the field during preprocessing.

## Dataset variants

Each track includes multiple cleaning variants:

- `dedupe-only` or `simple-deduped`: duplicate examples removed with no additional similarity filtering.
- `similarity-0.6` through `similarity-0.9`: progressively less aggressive similarity-based filtering thresholds.

Lower similarity thresholds are more aggressive and typically produce smaller, more diverse datasets. Higher thresholds retain more examples while still reducing near-duplicates.

## Files

### General Instruct

| File | Examples |
| --- | ---: |
| `Instruct/gpt4-instruct-dedupe-only-dataset.json` | 18,194 |
| `Instruct/gpt4-instruct-similarity-0.6-dataset.json` | 17,583 |
| `Instruct/gpt4-instruct-similarity-0.7-dataset.json` | 17,768 |
| `Instruct/gpt4-instruct-similarity-0.8-dataset.json` | 17,842 |
| `Instruct/gpt4-instruct-similarity-0.9-dataset.json` | 17,873 |

The General Instruct track uses many seed prompts similar in spirit to Alpaca, with additional coverage for areas such as chain-of-thought-style reasoning, logic puzzles, wordplay, lightweight roleplay, and responses that include reasoning where appropriate.

### Roleplay Instruct

| File | Examples |
| --- | ---: |
| `Roleplay/roleplay-simple-deduped-roleplay-dataset.json` | 3,146 |
| `Roleplay/roleplay-similarity_0.6-instruct-dataset.json` | 3,146 |
| `Roleplay/roleplay-similarity_0.7-instruct-dataset.json` | 3,146 |
| `Roleplay/roleplay-similarity_0.8-instruct-dataset.json` | 3,146 |
| `Roleplay/roleplay-similarity_0.9-instruct-dataset.json` | 3,146 |

The Roleplay track focuses on prompts that ask the assistant to adopt a persona, style, setting, or conversational framing while still following the user's instruction.

### Toolformer

| File | Examples |
| --- | ---: |
| `Toolformer/toolformer-dedupe-only-dataset.json` | 7,673 |
| `Toolformer/toolformer-similarity-0.6-dataset.json` | 2,396 |
| `Toolformer/toolformer-similarity-0.7-dataset.json` | 3,487 |
| `Toolformer/toolformer-similarity-0.8-dataset.json` | 4,709 |
| `Toolformer/toolformer-similarity-0.9-dataset.json` | 5,959 |

The Toolformer track contains examples for using predefined tools such as search, Python, terminal/shell, Wikipedia, Wolfram-style computation, and related utility tools.

## Quick start

Load a dataset with Python:

```python
import json
from pathlib import Path

path = Path("Instruct/gpt4-instruct-dedupe-only-dataset.json")
records = json.loads(path.read_text())

print(len(records))
print(records[0])
```

Convert `response` to Alpaca's commonly used `output` field:

```python
converted = [
    {
        "instruction": row["instruction"],
        "input": row.get("input", ""),
        "output": row["response"],
    }
    for row in records
]
```

## Choosing a variant

- Start with `dedupe-only` if you want the largest available dataset.
- Start with `similarity-0.8` or `similarity-0.9` if you want a balance between size and reduced repetition.
- Start with `similarity-0.6` or `similarity-0.7` if you prefer stronger diversity filtering and can accept fewer examples.

## Notes

- The code-generation instruction dataset is still being cleaned and is not included yet.
- Toolformer prompt-format documentation is still pending.
- As with any synthetic dataset, review samples before training and evaluate model behavior carefully after fine-tuning.

## License

See [`LICENSE`](LICENSE) for licensing information.
