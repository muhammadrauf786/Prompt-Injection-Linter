# Product Requirements Document (PRD)

**Project Title:** Python Custom Prompt Linter (Prompt Injection Linter)
**Category:** Python & Go - Advanced AI & Custom Engines
**Target Audience:** Security Engineers, AI Developers.

## 1. Executive Summary & Objective
Prompt injection is a major security vulnerability for LLM applications. This project implements a lightweight Python "linter" that scans user inputs against a configurable set of regex rules and heuristic patterns to detect potential prompt injection attempts before they reach the model.

## 2. Core Features & Capabilities
- **Pattern Matching:** Scans for known malicious patterns (e.g., "ignore all previous instructions", "system prompt", "DAN").
- **Heuristic Scoring:** Assigns a risk score based on the number of suspicious phrases found.
- **Configurable Rules:** Rules can be added or removed easily via a simple dictionary or list.
- **Outcome Decision:** Returns `safe`, `warning`, or `blocked` based on the computed risk score.

## 3. Technical Specifications & Architecture
- **Language:** Python 3.9+
- **Key Libraries:** `re`

### 3.1 Required Directory Structure
```text
Prompt_Injection_Linter/
├── Prompt_Injection_Linter_PRD.md
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── src/
│   └── prompt_linter.py
└── tests/
    └── test_prompt_linter.py
```

## 4. Organic Git & Anti-Bot Strategy
- **README Style:** CyberSecurity / DevSecOps styling.
- **Commit Strategy:** 
  - `init prompt injection linter project`
  - `add regex rules for common injection phrases`
  - `implement scoring logic and unit tests`

## 5. Security & Edge Cases
- **Case Insensitivity:** Rules are evaluated case-insensitively.
- **Obfuscation Attempts:** Handles basic spacing obfuscation (e.g., `i g n o r e`).
- **False Positives:** Must not block legitimate queries containing words like "ignore" in a benign context (handled via scoring thresholds).
