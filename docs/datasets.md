# Litmiq Open MCP & AI Agent Security Datasets

Litmiq is a security grading and monitoring platform for Model Context Protocol (MCP) servers and AI agents. It scans repositories for static security review signals, publishes A+ to F scorecards and an open specification, enforces runtime tool-call policy with Guard, and monitors teams' MCP inventories continuously.

## Published Datasets

| Platform | Dataset | License | Link |
| --- | --- | --- | --- |
| Hugging Face | `litmiq/mcp-security-index` | CC-BY-4.0 | https://huggingface.co/datasets/litmiq/mcp-security-index |
| Kaggle | `litmiq/litmiq-mcp-and-ai-agent-security-index` | CC-BY-4.0 | https://www.kaggle.com/datasets/litmiq/litmiq-mcp-and-ai-agent-security-index |

## What the Datasets Contain

- Public MCP server and AI agent repositories graded under **MCP-Score v1.0** (https://github.com/litmiq/mcp-score).
- Score (0 to 100), grade band (A+ to F), primary language, category deduction counts, and rule-level static review signals.
- Refreshed regularly from the live Litmiq Security Index (https://litmiq.com/directory/).

## Scope and Citation

All grades are deterministic static review signals for human review, not certifications, audits, or proof of exploitability.

```bibtex
@misc{litmiq2026mcpscore,
  author = {Litmiq},
  title  = {Litmiq MCP and AI Agent Security Index},
  year   = {2026},
  url    = {https://litmiq.com/directory/}
}
```
