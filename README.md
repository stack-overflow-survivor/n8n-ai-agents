# N8n AI Agents

Collects nine n8n workflow agents for healthcare transportation and construction tasks powered by GPT 4o.

**Status:** Workflow collection | **Stack:** n8n, GPT 4o, JSON

[What It Does](#what-it-does) · [Agents By Domain](#agents-by-domain) · [Project Structure](#project-structure)

## What It Does

* **Healthcare workflows**: Covers patient discharge, insurance prior authorization, and clinical trial recruitment.
* **Transportation workflows**: Covers fleet maintenance, route optimization, and freight exceptions.
* **Construction workflows**: Covers site safety reporting, invoice reconciliation, and material procurement.
* **Import format**: Stores each workflow as a JSON file grouped by domain folder.

## Agents By Domain

* **Healthcare**: Three JSON workflows in the healthcare folder.
* **Transportation**: Three JSON workflows in the transportation folder.
* **Construction**: Three JSON workflows in the construction folder.

## Setup Notes

Import a workflow JSON file into an n8n instance, replace placeholder endpoints, and configure the credentials named in that file.

## Project Structure

```text
n8n-ai-agents/
  healthcare/
  transportation/
  construction/
  README.md
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
