# Vigil Guard

**AI Detection and Response (AIDR) for LLM applications, AI agents and employee use of AI.**

[vigilguard.ai](https://www.vigilguard.ai) · contact@vigilguard.ai

Vigil Guard shows security teams what goes into and out of AI systems, and lets them
enforce policy on it in real time. It runs on your own infrastructure, and prompts
do not leave your deployment for analysis.

## Products

### Vigil Guard Enterprise 2.0

Checks prompts, model responses and other text sent to its API, then returns a decision:
**ALLOW, SANITIZE or BLOCK**.

- **Prompt injection and jailbreak detection:** heuristics, semantic search and
  transformer classifiers score each input independently
- **PII detection and redaction:** Polish, English, German and Spanish, with checksum
  validation of national identifiers
- **Content moderation and scope drift detection:** optional, enabled per policy
- **Browser extension for Chrome and Edge:** applies policy to prompts in ChatGPT, Claude,
  Gemini, Microsoft Copilot and other AI services
- **Shadow AI reporting:** which public AI services are used, and what was blocked or masked
- **Self-learning FP/FN feedback loop:** learns from the false positives and false negatives
  your team reports, and adapts detection to your environment over time
- **Policy per API key, custom rules and SIEM export**

### Agent Action Guard (in development)

A module for Vigil Guard Enterprise that controls what AI agents do, not only what they
read and write. It is designed to authorize each tool call before it runs, detect risky
agent behavior and keep an auditable record of every decision.

## Deployment

Self-hosted on a single Linux server with an NVIDIA GPU, running on Kubernetes (k3s).
Release manifests are signed with Cosign, and images are pinned by digest.

## Integrations and open source

| Project | Description |
|---|---|
| [vge-python-sdk](https://github.com/Vigil-Guard/vge-python-sdk) | Python SDK |
| [vge-n8n-nodes](https://github.com/Vigil-Guard/vge-n8n-nodes) | Community node for n8n workflows |
| [vigil-redteam](https://github.com/Vigil-Guard/vigil-redteam) | Open adversarial benchmark for prompt injection detection |

A guardrail integration for the LiteLLM gateway is also available.

## About

Vigil Guard was founded in 2026 by Tomasz Bartel and has been part of the
[Xopero Software](https://xopero.com/) group since October 2026.

For a demo, pricing or trial access, visit [vigilguard.ai](https://www.vigilguard.ai)
or write to contact@vigilguard.ai.
