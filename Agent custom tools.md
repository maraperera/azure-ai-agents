# Custom Function Tools in an AI Agent — Astronomy Assistant

A hands-on exercise building a Microsoft Foundry agent that uses **custom Python functions as tools**. The agent acts as an astronomy observations assistant: it finds the next visible astronomical event for a location, calculates telescope rental costs, and generates observation reports chaining multiple function calls together in a single conversation.

## Overview

This project demonstrates:

- Creating a Foundry project and deploying a `gpt-5.1` model using the **Foundry Toolkit for VS Code** extension
- Defining custom Python functions as agent tools (`next_visible_event`, `calculate_observation_cost`, `generate_observation_report`)
- Describing each tool's parameters with a JSON schema via `FunctionTool`
- Creating an agent (`astronomy-agent`) with `PromptAgentDefinition` and attaching the function tools
- Handling multi-turn conversations with the **Conversations API**
- Detecting and executing `function_call` items in an agent response, then feeding results back via `FunctionCallOutput`
- Chaining multiple tool calls in one turn (event lookup + cost calculation) and across turns (report generation)
- Cleaning up by deleting the agent version and deployed resources

## Scenario

A user asks the agent to:
1. Find the next visible astronomical event from a given location
2. Calculate the cost of telescope time for observing it
3. Generate a formal observation report combining both results

## Prerequisites

- Visual Studio Code
- An active Azure subscription
- Python 3.13.x (tested on 3.13.12)
- Git

## Project Structure

```
mslearn-ai-agents/Labfiles/02-agent-custom-tools/Python/
├── data/                    # Sample astronomical event data
├── .env                     # Project endpoint + model deployment name
├── requirements.txt         # Python package dependencies
├── functions.py             # Custom function implementations (tool logic)
├── agent.py                 # Agent creation, tool wiring, chat loop
└── report-<event-type>.txt  # Generated observation report (created at runtime)
```

## Setup

### 1. Create a project and deploy a model (Foundry Toolkit for VS Code)

1. Install the **Foundry Toolkit for VS Code** extension and sign in to Azure.
2. Create a new Foundry project from the extension.
3. Deploy the `gpt-5` model (Global Standard deployment type).
4. Copy the project endpoint via **Copy Project Endpoint**.

### 2. Clone the starter code and configure the environment

1. Clone: `https://github.com/MicrosoftLearning/mslearn-ai-agents.git`
2. Open `Labfiles/02-agent-custom-tools/Python`.
3. Create a virtual environment and install dependencies:

   ```bash
   python -m venv labenv
   .\labenv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

4. Update `.env` with your project endpoint and `MODEL_DEPLOYMENT_NAME`.

### 3. Implement the function tool and agent logic

- `functions.py` — implement `next_visible_event(location)`, which looks up the next event visible from a given continent using sample event data.
- `agent.py` — connect to the Foundry project, define `event_tool`, `cost_tool`, and `report_tool` as `FunctionTool` objects with JSON-schema parameters, create the `astronomy-agent`, and wire up the chat loop to detect and execute function calls.

### 4. Run the app

```bash
az login
python agent.py
```

## Walkthrough & Results

### 1. Foundry project created and model deployed

Created a new Foundry project and deployed the `gpt-5` model using the Foundry Toolkit for VS Code extension, then copied the project endpoint.

### 2. Function tools defined

Defined the three function tools (`event_tool`, `cost_tool`, `report_tool`) with JSON-schema parameter definitions in `agent.py`, backed by their implementations in `functions.py`.

### 3. Agent created with function tools

Created the `astronomy-agent` using `PromptAgentDefinition`, attaching all three function tools and custom instructions.

### 4. Multi-tool response — event lookup + cost calculation

Ran `python agent.py` and asked: *"Find me the next event I can see from South America and give me the cost for 5 hours of premium telescope time at normal priority."* The agent invoked both `next_visible_event` and `calculate_observation_cost` in the same turn and combined the results into one response.

```bash
python agent.py
```

### 5. Follow-up — report generation

Asked the agent to *"Generate that information in a report for Bellows College."* The agent called `generate_observation_report`, and a `report-<event-type>.txt` file was created locally with the formatted report contents.

### 6. Agent cleanup

Deleted the agent version at the end of the run (`project_client.agents.delete_version`) to avoid leaving unused resources behind.

## Key Concepts

| Concept | Description |
|---|---|
| **`FunctionTool`** | Declares a custom function as an agent tool, with a JSON-schema description of its parameters |
| **`PromptAgentDefinition`** | Defines an agent's model, instructions, and attached tools |
| **`function_call` items** | Appear in an agent response when the model wants to invoke a tool; the client executes the corresponding Python function |
| **`FunctionCallOutput`** | Wraps a function's result so it can be sent back to the agent as input |
| **Multi-tool chaining** | The agent can call multiple tools in a single turn and use their combined outputs to form a response |
| **Conversations API** | `conversations.create` / `conversations.items.create` maintain multi-turn context |
| **`agent_reference`** | Passed via `extra_body` in `responses.create` to route a request to a specific agent |
| **Agent versioning** | Agents are created with `create_version` and cleaned up with `delete_version` |

## Cleanup

To avoid unnecessary Azure costs:

1. In VS Code, refresh the Azure Resources view under the Foundry Toolkit extension.
2. Expand **Models**, right-click your deployed model, and select **Delete**.
3. In the Azure portal, navigate to the resource group and select **Delete resource group** to remove all remaining resources.

## Reference

Source exercise: [MicrosoftLearning/mslearn-ai-agents](https://github.com/MicrosoftLearning/mslearn-ai-agents)
