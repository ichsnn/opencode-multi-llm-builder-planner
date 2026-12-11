# OpenCode Multi-Agent Configuration and Usage Guide

This project provides documentation for configuring and utilizing specialized agents—the `builder` and the `planner`—within the OpenCode development environment. This guide details how to set up specific agent configurations, assign different models, and invoke their functionalities.

## 🚀 Overview

The OpenCode framework supports powerful multi-agent workflows by allowing developers to specify dedicated roles (like planning or building code) and assign them tailored execution parameters, including the underlying Language Model (LLM).

*   **`planner` Agent:** Acts as a Senior Product Manager and Software Architect. Its role is focused on **requirements analysis, technical planning, architecture design, task breakdown, and documentation**. It determines *what* needs to be built or done next.
*   **`builder` Agent:** Acts as a Senior Software Engineer. Its role is focused on **implementing application features, debugging, testing, and integrating code**. It determines *how* to build it based on the plan.

## ⚙️ Configuration: Assigning Agents and Models

To customize agent behavior, you must define configuration files or environment variables that map a specific role (e.g., `planner`) to a desired implementation (Agent type) and computational brain (Model ID).

### General Configuration Principles

1.  **Location:** Agent configurations are typically stored in a dedicated settings file (e.g., `agent_config.json` or within the project's OpenCode configuration context).
2.  **Structure:** The configuration maps agent names to objects containing `agentType` and `modelID`.

### 1. Configuring the `planner` Agent

The Planner requires an architecturally focused LLM to generate robust plans.

| Parameter | Description | Recommended Value Type | Notes |
| :--- | :--- | :--- | :--- |
| **Agent Name** | `planner` | String | Must match the agent identifier. |
| **Agent Type** | N/A (Implicit) | *Planner Agent* | The system knows this is the planning role. |
| **Model ID** | `llm-model-id` | `providerID/modelID` | Choose a model known for strong reasoning and high-level abstract thought (e.g., GPT-4, Claude 3 Opus). |

**Example Configuration Snippet:**
```json
"planner": {
  "agentType": "planner",
  "modelID": "openai/gpt-4o-turbo"
}
```

### 2. Configuring the `builder` Agent

The Builder requires a coding-specialist LLM to handle complex implementation and debugging tasks.

| Parameter | Description | Recommended Value Type | Notes |
| :--- | :--- | :--- | :--- |
| **Agent Name** | `builder` | String | Must match the agent identifier. |
| **Agent Type** | N/A (Implicit) | *Builder Agent* | The system knows this is the building role. |
| **Model ID** | `llm-model-id` | `providerID/modelID` | Choose a model known for code generation, refactoring, and debugging (e.g., GPT-4 Turbo Code Interpreter). |

**Example Configuration Snippet:**
```json
"builder": {
  "agentType": "builder",
  "modelID": "google/gemini-2.5-pro"
}
```

## 🛠️ Usage Guide: Invoking Agents

Agents are typically invoked via dedicated CLI commands, internal API calls, or by explicitly calling the `subagent` tool in code. The command structure generally requires specifying the agent's role and a detailed task prompt.

### Calling the `planner` Agent (Planning Phase)

Use this when you have a high-level goal but need an actionable technical roadmap.

**Example Command:**
```bash
opencode run planner --task "Design a microservice architecture for handling real-time user metrics ingestion."
```

**Expected Output:** A detailed, step-by-step plan covering technologies, interfaces, and task breakdown.

### Calling the `builder` Agent (Implementation Phase)

Use this after receiving a plan from the `planner`, or when implementing a specific feature based on defined requirements.

**Example Command:**
```bash
opencode run builder --task "Implement the user authentication endpoint using OAuth 2.0 flow, adhering to the planned service structure."
```

**Expected Output:** Modified code files, tests, and potentially an update to the project documentation reflecting the implemented change.

---
*Always ensure your environment variables or configuration files reflect the desired `modelID` for each respective agent.*