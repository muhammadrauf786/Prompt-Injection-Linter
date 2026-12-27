# Contributing

Thanks for helping improve Prompt Injection Linter.

## Setup

Clone the repository and run from the repository root so `src.prompt_linter` imports resolve.

## Tests

```bash
python -m unittest discover -s tests -v
```

Known checked state on 2026-12-27: 4 tests pass and the spaced obfuscation test fails. A fix should preserve word boundaries while de-spacing and add benign near-miss cases.

## Pull requests

Open an issue first for new rule categories or threshold changes. Include attack examples, benign examples, expected score and outcome, and test output. Do not add a phrase rule without a false positive check.
