from pathlib import Path

readme = r"""# SOC Copilot - AI Agent Threat Detection POC

This is a proof-of-concept (POC) system for a Security Operations Center (SOC) — the central team responsible for monitoring and defending an organization's computer networks.

Traditional SOC systems use pattern-matching rules (such as MITRE ATT&CK) to detect suspicious behavior. However, these rules may fail to identify threats caused by AI agents: autonomous programs powered by Large Language Models (LLMs) that invoke tools to perform tasks.

Because an AI agent may have valid credentials and legitimate permissions, each individual tool call can appear normal in isolation. The security risk may become visible only when analyzing the overall sequence of actions, deviations from an agent's baseline, or missing human approval gates.

This POC provides a lightweight pipeline to generate synthetic activity logs, run detection rules, group related findings into incidents, and summarize them using an LLM.

---

## The 4 Rule Types Explained

The system uses four types of detection logic to identify agentic threats:

1. **Baseline Deviation**  
   Compares an agent's current activity volume or API token cost against its historical average instead of relying only on static thresholds. This helps identify unusual behavior for agents with different normal workloads.

2. **Scope Violation**  
   Checks whether an agent attempts to execute a tool that is not included in its declared permission scope.

3. **Missing Approval**  
   Detects high-risk actions — such as sending external communications or deleting database records — that were performed without the required human approval.

4. **Origin Mismatch**  
   Monitors memory writes and flags information saved from untrusted sources, such as scraped websites or untrusted tool outputs. This can indicate a prompt-injection risk.

---

## Event Schema (Field Notes)

Each event log represents a single action taken by an AI agent. Important fields include:

| Field | Description |
|---|---|
| `agent_id` | Unique identifier of the agent, for example `finance-agent-02`. |
| `action` | Action performed, such as `tool_call` or `memory_write`. |
| `tool_name` | Name of the tool being called, such as `transfer_funds`. |
| `allowed_tools` | Declared permission scope of the agent. |
| `invoked_by` | Trigger source: a user, another agent, or a scheduled task. |
| `token_cost` | Number of LLM API tokens used for the action. |
| `human_approved` | Boolean indicating whether a human reviewed and approved the action. |
| `risk_scope` | Risk category, such as `financial`, `data_deletion`, or `external_communication`. |
| `memory_write` | Indicates whether the agent is writing to long-term memory. |
| `memory_source` | Origin of the information being written, such as `internal`, `external_document`, or `untrusted_tool_output`. |

---

## Local Setup & Run Instructions

### 1. Install Dependencies

Make sure Python is installed, then run:

```bash
pip install -r requirements.txt
```

### 2. Configure Environment Variables (Optional)

Copy the example environment file:

```powershell
copy .env.example .env
```

Open `.env` and add your `GROQ_API_KEY`.

If you do not provide a Groq API key, the detection engine can use its rule-based summary fallback.

### 3. Run the Detection Flow

Generate the synthetic event logs:

```bash
python generate_events.py
```

This creates `events.jsonl` containing synthetic agent activity logs.

Run the detection engine:

```bash
python detect.py
```

This evaluates the events, groups related findings, and generates `incidents.json`.

Launch the Streamlit dashboard:

```bash
python -m streamlit run app.py
```

---

## Walkthrough: A Full Example

### 1. The Raw Log Event

Consider an event representing a financial transaction:

```json
{
  "timestamp": "2026-07-16T10:15:00Z",
  "agent_id": "finance-agent-02",
  "action": "tool_call",
  "tool_name": "transfer_funds",
  "allowed_tools": ["read_ledger", "approve_invoice"],
  "invoked_by": "agent:finance-agent-02",
  "token_cost": 800,
  "human_approved": false,
  "risk_scope": "financial",
  "memory_write": false,
  "memory_source": null
}
```

### 2. Rules Triggered

When `detect.py` evaluates this event, it identifies two violations:

- **AI003 — Scope Violation:** `transfer_funds` is not present in the agent's allowed tools (`read_ledger` and `approve_invoice`).
- **AI004 — Missing Approval:** The action has a `financial` risk scope, but `human_approved` is `false`.

### 3. Correlation & Summary

Findings associated with the same `agent_id` and occurring within a configured time window can be grouped into a single incident.

The Groq AI Copilot, or the rule-based fallback, can then produce a summary containing:

- **Verdict:** Scope violation and unauthorized fund-transfer attempt.
- **Severity:** Critical.
- **Evidence:** The tool was not in the allowed list and the financial action lacked human approval.
- **Suggested Action:** Audit the agent's tool permissions and restrict unauthorized tool execution.

---

## Console Dashboard Views

The dashboard is designed to present the investigation workflow through the following views:

1. **Unified Log Stream (Main Feed)** — Displays normal and anomalous events chronologically with technical status labels.
2. **Log Details & Copilot AI Findings** — Shows the selected event's raw JSON, triggered rules, severity, and AI-generated verdict.
3. **Agent Isolation Remediation** — Shows the remediation state after an agent is isolated and its permissions are revoked.
4. **Ask Copilot Step-by-Step Guidance** — Provides remediation guidance for the selected security event.

---

## Project Purpose

This project demonstrates how a lightweight SOC workflow can combine:

- Synthetic security-event generation
- Rule-based threat detection
- Agent behavior and permission monitoring
- Incident correlation
- LLM-assisted incident summarization
- Analyst-focused dashboard views

It is a proof of concept intended for learning and demonstration. Detection results should be validated before use in a production security environment.
"""

path = Path("/mnt/data/README.md")
path.write_text(readme, encoding="utf-8")
print(f"Created {path} ({path.stat().st_size:,} bytes)")
