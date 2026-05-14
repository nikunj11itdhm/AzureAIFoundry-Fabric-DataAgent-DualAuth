# Azure AI Foundry — Fabric Data Agent Chatbot (Dual Auth) 🤖🔐

A production-ready **Streamlit chatbot** that queries **Microsoft Fabric data** using **Azure AI Foundry Agents**. Supports both **Service Principal (SPN)** and **Entra User (Device Code)** authentication — switchable from the sidebar at runtime.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.30+-FF4B4B?logo=streamlit&logoColor=white)
![Azure AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-Agent_Runtime-0078D4?logo=microsoft-azure&logoColor=white)
![Fabric](https://img.shields.io/badge/Microsoft_Fabric-Data_Agent-F25022?logo=microsoft&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-SPN_+_Entra_User-5C2D91)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 🏗️ Architecture

This solution implements **Scenario 2** from Microsoft's official [Service Principal Support for Data Agents in Fabric](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Service-Principal-Support-for-Data-Agents-in-Fabric-Preview/ba-p/5181634) blog post — a custom application connected to a **Microsoft Foundry Agent** that uses a **Fabric Data Agent** as its knowledge source.

### Scenario 1: Custom App → Fabric Data Agent (Direct)

The most straightforward case — your application calls the Fabric Data Agent directly using SPN authentication.

![Scenario 1 - Direct SPN Flow](docs/images/scenario1-direct-spn-flow.png)
*Figure: Service principal authentication flow — Custom app to Fabric data agent*

### Scenario 2: Custom App → Foundry Agent → Fabric Data Agent (This Solution)

This solution implements this pattern — a Streamlit app authenticates via SPN (or Entra User), calls a **Microsoft Foundry Agent**, which orchestrates with a **Fabric Data Agent** as its knowledge tool to query enterprise data.

![Scenario 2 - Foundry Agent SPN Flow](docs/images/scenario2-foundry-spn-flow.png)
*Figure: Service principal authentication flow — Custom app to Microsoft Foundry agent to Fabric data agent*

### Solution Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Streamlit App (app.py)                                                     │
│  ┌──────────────────────┐  ┌──────────────────┐  ┌──────────────────────┐  │
│  │  Auth Selector        │  │  Rich Chat UI     │  │  Session Management  │  │
│  │  ┌─ 🔐 SPN           │  │  (Multi-turn)     │  │  • New Chat          │  │
│  │  └─ 👤 Entra User    │  │  • Avatars        │  │  • Disconnect        │  │
│  │     (Device Code)     │  │  • Suggestions    │  │  • Sign Out          │  │
│  └──────────┬───────────┘  └────────┬─────────┘  └──────────────────────┘  │
└─────────────┼──────────────────────┼───────────────────────────────────────┘
              │ SPN token /          │ agent_reference
              │ User token           │
              ▼                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  Azure AI Foundry Project                                                   │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  AIProjectClient  ──►  OpenAI Responses API                          │  │
│  │                        (responses.create with agent_reference)       │  │
│  └──────────────────────────────────┬──────────────────────────────────┘  │
│                                     │                                      │
│  ┌──────────────────────────────────▼──────────────────────────────────┐  │
│  │  Foundry Agent (e.g., Fabric-Executive-Agent)                       │  │
│  │  ├── Model: GPT-4.1 (orchestration + response generation)          │  │
│  │  └── Tools:                                                         │  │
│  │       ├── 🏠 Fabric Data Agent (Lakehouse, Warehouse, Power BI)    │  │
│  │       ├── 🔍 Web Search                                            │  │
│  │       └── 💻 Code Interpreter                                      │  │
│  └─────────────────────────────────┬──────────────────────────────────┘  │
└────────────────────────────────────┼─────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  Microsoft Fabric                                                           │
│  ┌───────────┐  ┌───────────┐  ┌───────────────┐  ┌──────────────────┐    │
│  │ 🏠        │  │ 🏗️        │  │ 📊            │  │ ⚡               │    │
│  │ Lakehouse │  │ Warehouse │  │ Power BI      │  │ KQL Database    │    │
│  │ Delta/SQL │  │ T-SQL     │  │ DAX/Semantic  │  │ (Coming Soon)   │    │
│  └───────────┘  └───────────┘  └───────────────┘  └──────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

### Dual Authentication
- **🔐 Service Principal (SPN)** — Non-interactive `ClientSecretCredential` for production/automated scenarios
- **👤 Entra User (Device Code)** — Interactive MSAL device code flow with OBO identity passthrough
- **🔄 Runtime Switching** — Toggle between auth modes from the sidebar without restarting

### Rich UI
- **🎨 Azure-branded design** — Gradient header banner, dark sidebar, custom SVG icons
- **💬 Multi-turn chat** — Context preserved across messages via `previous_response_id`
- **💡 Suggestion cards** — Pre-built query suggestions for quick start
- **📊 Feature chips** — Visual indicators for capabilities and auth mode
- **👤 User/SPN identity card** — Shows connected identity in the sidebar
- **🔢 Message counter** — Tracks conversation length

### Data Sources
| Source | Status | Description |
|--------|--------|-------------|
| 🏠 **Lakehouse** | ✅ Available | Delta Lake / SQL queries |
| 🏗️ **Warehouse** | ✅ Available | T-SQL queries |
| 📊 **Power BI** | ✅ Available | DAX / Semantic Models |
| ⚡ **KQL Database** | 🔜 Coming Soon | Kusto Query Language |

---

## 📸 UI Screenshots

### SPN Authentication — Connect Page
The app presents a clean connection page when using Service Principal mode. No interactive sign-in required.

<!-- Replace with actual screenshots -->
> **Note:** To capture screenshots, run the app and visit `http://localhost:8501`.
>
> **SPN Mode:**
> - Sidebar shows "🔐 Service Principal (SPN)" selected
> - Main area shows "Connect with Service Principal" card
> - After connecting: sidebar shows "Connected via SPN" pill with agent info
>
> **Entra User Mode:**
> - Sidebar shows "👤 Entra User (Device Code)" selected
> - Main area shows "Sign in with Microsoft" card
> - Device code card appears with verification URL and code
> - After sign-in: sidebar shows user name, email, and "Connected" pill

### Chat Interface
After authentication, the app shows a rich chat interface with:
- Welcome box with bot avatar
- Feature chips showing active capabilities
- Suggestion grid with 4 sample queries
- Multi-turn chat with user/bot avatars

---

## 🔐 SPN vs Entra User — When to Use Which

| Feature | 🔐 SPN | 👤 Entra User (Device Code) |
|---|---|---|
| **Login required** | ❌ No | ✅ Yes (device code) |
| **Headless / automated** | ✅ Yes | ❌ No |
| **Fabric Data Agent** | ✅ Supported (Preview) | ✅ Supported |
| **User-level RLS** | ❌ No user context | ✅ Enforced |
| **Multi-user backend** | ✅ Ideal | ❌ Per-user token |
| **Best for** | Production APIs, internal tools, automation | End-user facing apps needing user identity |

> **📢 New:** Service Principal authentication is now supported for Fabric Data Agents (Preview). See the [official announcement](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Service-Principal-Support-for-Data-Agents-in-Fabric-Preview/ba-p/5181634).

---

## 📋 Prerequisites

### Azure Resources

| Resource | Requirement |
|---|---|
| **Azure AI Foundry Project** | A project with a deployed Foundry Agent |
| **Fabric Data Agent** | A published data agent connected to your Foundry Agent |
| **Service Principal** | An Entra ID app registration with client secret |
| **RBAC** | `Azure AI User` role assigned to the SPN on the Foundry resource |
| **Fabric Workspace** | SPN granted access to the workspace containing the data agent |

### Step 1: Register Application & Create Service Principal

```bash
# Create SPN with Azure AI User role on Foundry resource
az ad sp create-for-rbac \
  --name "fabric-data-agent-spn" \
  --role "Azure AI User" \
  --scopes "/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<foundry-resource>" \
  --output json

# Output contains: appId, password, tenant — save these securely
```

### Step 2: Grant SPN Access to Fabric Workspace

1. Go to **Microsoft Fabric** → your workspace → **Manage access**
2. Add the Service Principal (by app name or client ID)
3. Assign at minimum **Viewer** role (the data agent inherits workspace permissions)

### Step 3: Verify Role Assignment

```bash
az role assignment list \
  --assignee "<app-id>" \
  --scope "/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<foundry-resource>" \
  --query "[].{Role:roleDefinitionName}" \
  --output table
```

---

## 🚀 Setup

### 1. Clone the repo

```bash
git clone https://github.com/nikunj11itdhm/AzureAIFoundry-Fabric-DataAgent-DualAuth.git
cd AzureAIFoundry-Fabric-DataAgent-DualAuth
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment

```bash
cp .env.example .env
# Edit .env with your values
```

| Variable | Description | Where to Find |
|---|---|---|
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID | Azure Portal → Entra ID → Overview |
| `AZURE_CLIENT_ID` | SPN application (client) ID | Azure Portal → App registrations → your app |
| `AZURE_CLIENT_SECRET` | SPN client secret | Azure Portal → App registrations → Certificates & secrets |
| `PROJECT_ENDPOINT` | Foundry project endpoint URL | AI Foundry Portal → Project → Overview |
| `AGENT_NAME` | Name of your Foundry agent | AI Foundry Portal → Agents → Agent name |
| `AGENT_VERSION` | Agent version number | AI Foundry Portal → Agents → Version |

### 4. Run the app

```bash
streamlit run app.py
```

Open `http://localhost:8501` — select your auth mode from the sidebar and connect!

---

## 🔧 How It Works

### SPN Authentication Flow

```python
from azure.identity import ClientSecretCredential
from azure.ai.projects import AIProjectClient

# Authenticate with Service Principal
credential = ClientSecretCredential(
    tenant_id="<your-tenant-id>",
    client_id="<your-client-id>",
    client_secret="<your-client-secret>",
)

# Create AI Project client
project_client = AIProjectClient(endpoint="<your-project-endpoint>", credential=credential)
openai_client = project_client.get_openai_client()
```

### Entra User Authentication Flow (Device Code)

```python
import msal

app = msal.PublicClientApplication(client_id="<your-client-id>", authority="https://login.microsoftonline.com/<your-tenant-id>")
flow = app.initiate_device_flow(scopes=["https://ai.azure.com/user_impersonation"])

# User visits URL and enters code
result = app.acquire_token_by_device_flow(flow)
# Use result["access_token"] to create AIProjectClient
```

### Agent Invocation (Shared for Both Auth Modes)

```python
response = openai_client.responses.create(
    input=[{"role": "user", "content": "Show me total revenue by region"}],
    extra_body={
        "agent_reference": {
            "name": "<your-agent-name>",
            "version": "<your-agent-version>",
            "type": "agent_reference",
        }
    },
)
print(response.output_text)
```

### Multi-turn Conversations

```python
# First turn
response1 = openai_client.responses.create(
    input=[{"role": "user", "content": "Tell me about sales"}],
    extra_body={"agent_reference": {...}},
)

# Follow-up — pass previous_response_id for context
response2 = openai_client.responses.create(
    input=[{"role": "user", "content": "Break that down by region"}],
    previous_response_id=response1.id,
    extra_body={"agent_reference": {...}},
)
```

---

## 📁 Project Structure

```
AzureAIFoundry-Fabric-DataAgent-DualAuth/
├── app.py                  # Streamlit app with dual auth + rich UI
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template (no secrets)
├── .gitignore              # Excludes .env, __pycache__, .venv
├── LICENSE                 # MIT License
├── README.md               # This file
└── docs/
    └── images/
        ├── scenario1-direct-spn-flow.png       # Architecture: Direct SPN flow
        └── scenario2-foundry-spn-flow.png      # Architecture: Foundry Agent SPN flow
```

---

## 🛠️ Troubleshooting

### Common Errors

| Error | Cause | Solution |
|---|---|---|
| `Unauthorized (401)` | SPN missing role or wrong tenant | Assign `Azure AI User` role; verify tenant ID |
| `AADSTS7000215: Invalid client_secret` | Secret expired or incorrect | Regenerate in Azure Portal → App registrations |
| `AADSTS700016: Application not found` | Wrong client ID or tenant | Verify `AZURE_CLIENT_ID` and `AZURE_TENANT_ID` |
| `tool_user_error: Create assistant failed` | Agent misconfigured | Verify agent name and version in Foundry Portal |
| `DeploymentNotFound` | Passing `model` parameter | Remove `model` — `agent_reference` handles routing |
| `Unknown parameter: 'agent'` | Old SDK version (`< 2.0`) | `pip install azure-ai-projects>=2.0.0` |

### Verification Commands

```bash
# 1. Test SPN login
az login --service-principal \
  --username "<client-id>" \
  --password "<client-secret>" \
  --tenant "<tenant-id>"

# 2. Check RBAC
az role assignment list \
  --assignee "<client-id>" \
  --query "[].{Role:roleDefinitionName, Scope:scope}" \
  --output table

# 3. Regenerate expired secret
az ad sp credential reset --id "<client-id>" --output json
```

---

## 🔒 Security Best Practices

- 🔒 **Never commit `.env`** — excluded via `.gitignore`
- 🔒 **Rotate secrets regularly** — regenerate client secrets periodically
- 🔒 **Least privilege** — assign only `Azure AI User` role, not Owner or Contributor
- 🔒 **Use Azure Key Vault** — for production deployments, store secrets in Key Vault
- 🔒 **Audit SPN activity** — monitor sign-in logs in Entra ID

---

## 📚 References

- [Service Principal Support for Data Agents in Fabric (Preview)](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Service-Principal-Support-for-Data-Agents-in-Fabric-Preview/ba-p/5181634)
- [Service Principal for Fabric Data Agent — Setup Guide](https://aka.ms/Fabric/Data-Agent-Service-Principal)
- [Azure AI Foundry Agents Documentation](https://learn.microsoft.com/azure/ai-foundry/agents/)
- [Azure AI Projects SDK (v2+)](https://pypi.org/project/azure-ai-projects/)
- [MSAL Python — Device Code Flow](https://learn.microsoft.com/entra/msal/python/)
- [Azure RBAC for AI Foundry](https://learn.microsoft.com/azure/ai-foundry/concepts/rbac-ai-foundry)
- [Foundry Agent Samples (GitHub)](https://github.com/azure-ai-foundry/foundry-samples)

---

## 🔗 Related Projects

- 🔐 **[azure-foundry-fabric-chatbot](https://github.com/nikunj11itdhm/azure-foundry-fabric-chatbot)** — Streamlit chatbot with **Entra User (Device Code)** authentication only

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
