# Build AI Agents with Microsoft Foundry Portal and VS Code

A hands-on exercise building a complete AI agent solution first configured in the **Microsoft Foundry portal** with grounding data and built-in tools, then accessed programmatically from **VS Code** using the Foundry Toolkit extension and the Responses API.

## Overview

This project demonstrates:

- Creating a Microsoft Foundry project and an agent (`it-support-agent`) in the portal
- Grounding the agent with a company IT policy document via **File search**
- Enabling the **Code interpreter** tool for data analysis on an uploaded CSV
- Testing the agent directly in the Foundry playground
- Installing and using the **Foundry Toolkit** VS Code extension to interact with the agent without leaving the editor
- Building a Python client app that connects to the agent, maintains a conversation, and saves generated files/charts locally

## Scenario

The agent acts as an **IT Support Agent for Contoso Corporation**, helping employees with:
- IT policy questions (password resets, software requests, lost/stolen devices) via **file search** over `IT_Policy.txt`
- System performance analysis and visualization via **code interpreter** over `system_performance.csv`

## Prerequisites

- An Azure subscription with sufficient permissions/quota for Azure AI resources
- Visual Studio Code
- Python 3.13.x (tested on 3.13.12)
- Git
- Basic familiarity with Azure AI services and Python

## Project Structure

```
mslearn-ai-agents/Labfiles/01-build-agent-portal-and-vscode/Python/
├── .env                      # Your project endpoint + agent name (not committed)
├── requirements.txt          # Python package dependencies
├── agent_with_functions.py   # Client app that talks to the agent
└── agent_outputs/            # Generated charts/files saved by the client app
```

## Setup

### 1. Create the agent in the Foundry portal

1. Create a Microsoft Foundry project (New Foundry experience) and an agent named `it-support-agent`.
2. Set the agent instructions to define it as a Contoso IT Support Agent.
3. Add the **File search** and **Code interpreter** tools.
4. Upload `IT_Policy.txt` (for file search) and `system_performance.csv` (for code interpreter).
5. Save the agent.

### 2. Install the Foundry Toolkit extension in VS Code

1. Install the **Foundry Toolkit for VS Code** extension from Microsoft.
2. Sign in to your Azure account when prompted.
3. Set your default Foundry project and open the agent via **Prompt Agents** in the extension.

### 3. Configure and run the client app

1. Clone the repo: `https://github.com/MicrosoftLearning/mslearn-ai-agents.git`
2. Open `Labfiles/01-build-agent-portal-and-vscode/Python`.
3. Duplicate `.env.example` → `.env` and set:

   ```
   PROJECT_ENDPOINT=<your_project_endpoint>
   AGENT_NAME=it-support-agent
   ```

4. Create a virtual environment and install dependencies:

   ```bash
   python -m venv labenv
   .\labenv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

5. Sign in to Azure and run the app:

   ```bash
   az login
   python agent_with_functions.py
   ```

## Walkthrough & Results

### 1. Agent creation and configuration in the portal

Created the `it-support-agent` in the Foundry portal with custom instructions, and attached both **File search** and **Code interpreter** tools.

![Agent created and configured in the portal](outputImg/01/001.png)

### 2. Grounding data uploaded

Uploaded `IT_Policy.txt` for file search and `system_performance.csv` for code interpreter, and confirmed successful indexing.

![Grounding data uploaded and indexed](outputImg/01/01.png)

### 3. Policy question: file search in the playground

Asked *"What's the policy for password resets?"* and *"How do I request new software?"* in the portal playground; the agent grounded its answers in the uploaded IT policy document.

![File search response in playground](outputImg/01/02.png)

### 4. Data analysis: code interpreter in the playground

Asked the agent to analyze the system performance data for concerning trends, and to generate a CPU usage chart. The code interpreter processed the CSV and returned insights and a visualization.

![Code interpreter analysis and chart in playground - 1](outputImg/01/03.png)
![Code interpreter analysis and chart in playground - 2](outputImg/01/04.png)
![Code interpreter analysis chart](outputImg/01/05.png)

### 5. Agent tested inside VS Code (Foundry Toolkit)

Using the Foundry Toolkit extension's Agent Builder interface, asked the agent about lost/stolen device policy directly inside VS Code — no code required.

![Agent tested in VS Code extension](outputImg/01/06.png)

### 6. Client app: policy search

Ran `agent_with_functions.py` and asked the password reset policy question; the app printed the grounded response returned via the Responses API.

```bash
python agent_with_functions.py
```

![Client app file search response](outputImg/01/07.png)

### 7. Client app: data analysis & visualization

Asked the client app to analyze CPU usage over 80%, produce a memory usage line chart, compute min/max/average disk usage, and find CPU/memory correlation. Generated charts and cited files were saved locally to `agent_outputs/`.

![Client app code interpreter analysis and generated chart - 1](outputImg/01/08.png)
![Client app code interpreter analysis and generated chart - 1](outputImg/01/09.png)
![Client app code interpreter analysis and generated chart - 1](outputImg/01/10.png)

## Key Concepts

| Concept | Description |
|---|---|
| **Foundry Agent** | A configured, named agent (instructions + tools + grounding data) managed in the portal |
| **File search** | Grounds agent responses in uploaded documents (e.g. IT policy) |
| **Code interpreter** | Lets the agent write and run code to analyze data and generate charts |
| **Foundry Toolkit (VS Code)** | Extension for browsing projects/agents and testing them without leaving the editor |
| **`AIProjectClient`** | SDK client used to connect to a Foundry project and retrieve an existing agent |
| **`agent_reference`** | Passed via `extra_body` in `responses.create` to route a request to a specific agent |
| **Conversations API** | Maintains multi-turn context (`conversations.create` / `conversations.items.create`) |
| **Container file citations** | Annotations used to retrieve and save files/images generated by the code interpreter |

## Cleanup

To avoid unnecessary Azure costs:

- In the Foundry portal, go to your project → **Settings** → **Delete project**, or
- Delete the entire resource group from the Azure portal

## Reference

Source exercise: [MicrosoftLearning/mslearn-ai-agents](https://github.com/MicrosoftLearning/mslearn-ai-agents)
