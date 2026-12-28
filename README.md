# OpenAI Agents SDK for Python · study fork

[![Tests](https://github.com/Sohail-AI-Architect/openai-agents-python/actions/workflows/tests.yml/badge.svg)](https://github.com/Sohail-AI-Architect/openai-agents-python/actions/workflows/tests.yml) [![MIT](https://img.shields.io/badge/license-MIT-166534)](LICENSE) ![Python](https://img.shields.io/badge/Python-3776ab)

This repository is a fork of the [OpenAI Agents SDK for Python](https://github.com/openai/openai-agents-python). The SDK and examples are upstream work by OpenAI and contributors. Use this copy to study agent execution, handoffs, tools and tracing.

## Explore the code

- [SDK implementation](src/agents/) contains the runtime and agent interfaces.
- [Examples](examples/) demonstrate how applications compose agents and tools.
- [Tests](tests/) cover the SDK behavior.

## Local verification

Use Python 3.12, uv and Make. Run these commands from the repository root.

~~~sh
make sync
make format-check
make lint
make mypy
make tests
~~~

Use the [upstream documentation](https://openai.github.io/openai-agents-python/) for current API details. Review the requirements of each example before running live requests. Keep provider credentials in your local environment.
