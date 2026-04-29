# Custom Prompt Injection Linter

![License](https://img.shields.io/badge/license-MIT-blue.svg)

This repository implements a lightweight **Prompt Injection Linter** in Python. In the DevSecOps lifecycle of AI applications, validating user input before sending it to an LLM is critical. This linter evaluates prompts against a set of heuristic regex rules, calculating a risk score to determine if a prompt is `safe`, warrants a `warning`, or should be `blocked`.

> **White-Hat Educational Disclaimer:** This tool is purely for educational cybersecurity purposes to help developers understand and defend against prompt injections. It complies fully with GitHub's Terms of Service and Community Guidelines. 

## Features
- **Heuristic Scoring:** Computes risk based on additive scores from multiple matched patterns.
- **Configurable Rules:** Easily extensible dictionary of regex patterns and weights.
- **De-obfuscation:** Includes a basic text normalizer to thwart simple spacing obfuscations (e.g., `i g n o r e`).

## Setup
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
Run the script to analyze test prompts:
```bash
python src/prompt_linter.py
```

Run the unit tests:
```bash
pytest tests/
```

## License
MIT License. See the `LICENSE` file for details.
