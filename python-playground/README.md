# Python Playground

Topic-based Python practice area covering fundamentals through intermediate and applied exercises.

## Directory Map

```mermaid
flowchart TD
    A[python-playground] --> B[basics]
    A --> C[intermediate]
    A --> D[advanced]
    A --> E[oop]
    A --> F[ai-search]
    A --> G[fast-api]
    A --> H[hackerRankChallenges]
```

## Learning Areas

| Directory | Focus |
| --- | --- |
| `basics` | Syntax, control flow, functions, core data structures |
| `intermediate` | Modules, file handling, patterns, reusable scripts |
| `advanced` | More complex language features and design decisions |
| `oop` | Class design, inheritance, composition, object behavior |
| `ai-search` | Search strategies and problem-solving exercises |
| `fast-api` | API design and Python web-service fundamentals |
| `hackerRankChallenges` | Algorithmic practice and coding challenge solutions |

## Suggested Study Path

```mermaid
flowchart LR
    A[basics] --> B[intermediate]
    B --> C[oop]
    C --> D[advanced]
    D --> E[fast-api]
    B --> F[hackerRankChallenges]
    C --> G[ai-search]
```

## Environment Setup

From `python-playground`:

```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
```

Then run scripts from the target topic directory.

## Notes

- Keep experiments small and focused per concept.
- Prefer adding short notes near code while learning new ideas.
