# AI Support Bot Classification — PromptFoo Evaluation

An AI-powered support ticket classification project evaluated with PromptFoo.

## Project Overview

The goal of this project is to evaluate an AI support bot that classifies customer messages by category and priority.

### Categories
- **BUG** — System errors, crashes, and broken functionality.
- **BILLING** — Payments, subscriptions, invoices, and refunds.
- **FEATURE** — Feature requests and product enhancements.
- **QUESTION** — General questions and how-to requests.

### Priority Levels
- **CRITICAL** — Complete system outages, data loss, security breaches, or users unable to pay.
- **HIGH** — Core functionality is broken, but a workaround exists.
- **LOW** — Minor UI issues, general questions, and feature requests.

## Tech Stack

- PromptFoo — LLM evaluation framework
- Claude Haiku 4.5 — AI model
- AWS Bedrock — Model access
- YAML — Evaluation configuration
- CSV — Test dataset
- JSON — Evaluation results

## Evaluation Dataset

The final dataset contains **56 realistic test cases** covering different support scenarios, categories, and priority levels.

The evaluation focuses on:
- Category classification
- Priority classification
- Edge cases and mixed-category messages
- Handling of emotional and sarcastic language
- Structured JSON output

## Repository Structure

```text
homework-2-promptfoo/
├── FINAL_SUBMISSION/
│   ├── README.md
│   ├── homework_requirements.md
│   ├── promptfooconfig.yaml
│   ├── tests_realistic_final.csv
│   └── results/
│       └── results.json
└── .gitignore
```

## Final Submission

All final deliverables, evaluation configuration, test cases, and results are available in the [FINAL_SUBMISSION](./FINAL_SUBMISSION/) directory.

Start here: [Final Submission README](./FINAL_SUBMISSION/README.md).

## Author

Kseniya Egorova
