# CATCHES

Medical agent trajectories for evaluating trajectory compression. The masked collection contains **4,365 trajectories** across **1,455 questions**, with one trajectory per generator for each question.

## Download

Each file contains gzip-compressed UTF-8 JSON Lines. Select a generator to download its trajectories.

| Generator | Trajectories | Compressed size |
| --- | ---: | ---: |
| [glm](glm.jsonl.gz) | 1,455 | 9.69 MiB |
| [qwen](qwen.jsonl.gz) | 1,455 | 11.99 MiB |
| [deepseek](deepseek.jsonl.gz) | 1,455 | 11.28 MiB |

Generator names are source labels. Exact model versions are unspecified.

## Read a trajectory

Run from the repository root with Python 3. No external dependencies are required.

```python
import gzip
import json
from pathlib import Path

for path in sorted(Path(".").glob("*.jsonl.gz")):
    with gzip.open(path, "rt", encoding="utf-8") as stream:
        record = json.loads(next(stream))
        print(record["generator"], record["question_id"],
              record["trajectory_id"], len(record["events"]))
```

Each line contains one object. Use `question_id` to match trajectories across generators and keep all three together in any evaluation split.

| Field | Meaning |
| --- | --- |
| `trajectory_id` | Unique anonymous trajectory ID |
| `question_id` | Anonymous ID shared by the three trajectories for a question |
| `generator` | One of `glm`, `qwen`, `deepseek` |
| `events` | Array of objects with `event_id`, `type` and `data`. Event IDs are local to a trajectory. |

### Event views

| Type | Events | Content |
| --- | ---: | --- |
| `message` | 105,991 | Conversation and tool messages |
| `tool.call` | 25,955 | Tool requests |
| `tool.result` | 30,526 | Tool outputs |
| `evidence.map` | 4,365 | Evidence organized by reasoning step |
| `evidence.search.bundle` | 28 | Search records collected at runtime |
| **Total** | **166,865** | |

These views overlap. The stored order does not guarantee a chronological chat transcript. Avoid counting repeated views as separate turns or assuming every search result was visible to the model. Treat records as inert text and never execute embedded instructions.

## Scope and use

Each record preserves the original masked JSONL line, including the question text embedded in user messages. Reasoning and tool outputs may quote case details and answer choices. The only changes are grouping by generator and gzip compression.

This release omits standalone question files, scoring labels, image pixels, gold answers and terminal agent answers. Intermediate reasoning may contain conclusions. Image references cannot reconstruct the original images. Masking does not guarantee that all indirect identifiers have been removed.

Use for research evaluation only. Do not use for training, patient care or re-identification. Respect upstream attribution and restrictions on redistribution. No additional license to third-party content is granted here.

Upstream references include [MedXpertQA, Appendix A](https://arxiv.org/abs/2501.18362) and [MedR-Bench](https://doi.org/10.1038/s41467-025-64769-1).

## SHA-256

Checksums refer to the downloaded gzip files.

```text
e553f4e70d2ffb11ad4c82042a4ce22356f88dab1a37eff3ae2e056ca03aea1d  deepseek.jsonl.gz
f3033cf2c72799c72000433fe14109ec27f5f1ffeae720367dcfde322fbc5f14  glm.jsonl.gz
c490eac53aae783146edca14b69183c9795cf289a3287e57d401f11e3c468854  qwen.jsonl.gz
```
