# llm-testbench 🧪

`llm-testbench` is a local-first toolkit for evaluating and stress-testing LLM systems, prompts, and multi-step orchestration flows.

It helps you compare providers, validate output quality with assertions, run adversarial tests, and track regressions over time.

## What It Does

- Runs structured LLM evaluations across prompts, providers, and test cases
- Scores outputs with deterministic and model-graded assertions
- Generates synthetic datasets for broader test coverage
- Generates red-team cases for safety and robustness checks
- Stores and browses results locally with a web viewer
- Shares selected evaluation results via share links
- Works as both a CLI and a Node.js library

## Core Capabilities ⚙️

- Multi-provider support (OpenAI, Anthropic, Bedrock, Vertex, Cohere, local/custom providers, and more)
- Config-driven test suites with YAML/JSON/JS configs
- Prompt/provider matrix comparisons with pass/fail + score summaries
- Output export to JSON, CSV, YAML, TXT, and HTML
- Caching and concurrency controls for faster iteration
- Built-in telemetry/update toggles for controlled environments

## Installation

Requirements:

- Node.js 18+

Use with `npx`:

```bash
npx llm-testbench@latest init
```

Or install globally:

```bash
npm install -g llm-testbench
```

## Quick Start 🚀

1. Initialize a project scaffold:

```bash
llm-testbench init
```

2. Edit your config file (`llmtestbench.config.yaml`).

3. Run an evaluation:

```bash
llm-testbench eval
```

4. Open the local results viewer:

```bash
llm-testbench view
```

## Minimal Config Example

```yaml
description: 'Support bot quality check'

prompts:
  - 'Answer the user clearly and briefly: {{question}}'

providers:
  - openai:gpt-4o-mini
  - anthropic:messages:claude-3-5-sonnet-20240620

tests:
  - vars:
      question: 'How do I reset my password?'
    assert:
      - type: icontains
        value: 'reset'
      - type: llm-rubric
        value: 'Response should be actionable, safe, and concise'
```

## Main CLI Commands

```bash
llm-testbench init
llm-testbench eval
llm-testbench view
llm-testbench share
llm-testbench generate dataset
llm-testbench generate redteam
llm-testbench list evals
llm-testbench show eval <id>
```

## Programmatic Usage

```ts
import llmTestbench from 'llm-testbench';

const result = await llmTestbench.evaluate({
  prompts: ['Write a concise answer: {{question}}'],
  providers: ['openai:gpt-4o-mini'],
  tests: [
    {
      vars: { question: 'What is retrieval-augmented generation?' },
      assert: [{ type: 'icontains', value: 'retrieval' }],
    },
  ],
});

console.log(result.stats);
```

## Config Discovery

By default, the CLI auto-loads the first config file found in this order:

- `llmtestbench.config.js`
- `llmtestbench.config.json`
- `llmtestbench.config.yaml`
- `llmtestbench.config.yml`
- `llm-testbench.config.js`
- `llm-testbench.config.json`
- `llm-testbench.config.yaml`
- `llm-testbench.config.yml`
- legacy `promptfooconfig.*` names

## Notes

- Local data is stored in the user config directory (defaults to `~/.llm-testbench`, with automatic legacy fallback support).
- Legacy `promptfoo` CLI name is still available as a compatibility alias.

## License 📄

MIT
