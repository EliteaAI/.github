<div align="center">

<img src="https://avatars.githubusercontent.com/u/270877885?v=4" alt="ELITEA logo" width="96">

# Welcome to ELITEA

**Build AI agents, automate your work and chat with AI that knows your tools and data.**

[Website](https://elitea.ai) · [Documentation](https://docs.elitea.ai) · [What's new](https://docs.elitea.ai/release-notes/rn_current) · [Community](https://github.com/EliteaAI/elitea_community) · [YouTube](https://www.youtube.com/@EliteACommunity) · [Get help](https://docs.elitea.ai/support/get-help)

<img src="https://raw.githubusercontent.com/EliteaAI/elitea.github.io/mintlify/docs/img/chat/chat/chat.png" alt="The ELITEA chat, with the project menu on the left and the message box in the middle" width="800">

</div>

## What is ELITEA?

ELITEA is a platform where teams create, run and share AI assistants. You connect it to the tools you already use, such as Jira, GitHub, Confluence, SharePoint or Slack, and let it take over routine work. You can start without writing code, and developers can extend it.

You can use it alone in a private project, with your team in a shared project, or across a whole company on your own servers.

## Where to start

| I want to… | Go to |
| --- | --- |
| See what ELITEA can do | [elitea.ai](https://elitea.ai) and the [YouTube channel](https://www.youtube.com/@EliteACommunity) |
| Use ELITEA as an EPAM employee | [Your first 5 steps](https://docs.elitea.ai/getting-started/quick-start): sign in with your EPAM account |
| Use ELITEA at a company that already runs it | Ask your platform administrator for the address and how to sign in |
| Try ELITEA on my computer or run it on our servers | [Run ELITEA yourself](#run-elitea-yourself) |
| Bring ELITEA to my company with expert help | [ELITEA on SolutionsHub](https://solutionshub.epam.com/solution/elitea) |
| Use ELITEA from code or a terminal | [Build with ELITEA](#build-with-elitea) |
| Ask a question, report a bug or suggest a feature | [Get help](#get-help) |

## What you can do with it

| Feature | What it gives you |
| --- | --- |
| [Chat](https://docs.elitea.ai/chat/chat) | Talk to AI models, agents and pipelines in one place, alone or with colleagues |
| [Agents](https://docs.elitea.ai/agents/agents) | AI assistants with their own instructions and tools, for example one that reviews pull requests |
| [Pipelines](https://docs.elitea.ai/pipelines/pipelines) | Visual workflows for tasks with several steps, decisions and tools |
| [Skills](https://docs.elitea.ai/skills/skills) | Reusable know-how that you add to your agents |
| [Toolkits](https://docs.elitea.ai/toolkits/toolkits) | Ready-made connections to the systems you already use |
| [MCP servers](https://docs.elitea.ai/mcp/mcps) | More tools through the open Model Context Protocol |
| [Indexes](https://docs.elitea.ai/indexing/overview) | Search across your documents, tickets and code, so answers are based on your own data |
| [Artifacts](https://docs.elitea.ai/artifacts/artifacts) | File storage that your chats, agents and pipelines share |
| [Schedules and webhooks](https://docs.elitea.ai/asp/webhooks-setup) | Start agents and pipelines at a set time or when something happens in another system |
| [Apps](https://docs.elitea.ai/apps/applications) | Ready-to-use applications, such as Wikis, which documents a code repository |

[Credentials](https://docs.elitea.ai/credentials/credentials) keep access to your systems under control, and [analytics](https://docs.elitea.ai/settings/project/analytics) show usage and cost.

## Run ELITEA yourself

Choose the option that matches where ELITEA will run. Both download everything they need, and you don't build anything from source.

| | Docker Compose | Kubernetes (Helm) |
| --- | --- | --- |
| **Best for** | A first try, or a single server | Company-wide use, or a local test cluster |
| **Runs on** | macOS with Docker Desktop, or Linux: Ubuntu, Debian, Red Hat family | AWS, Google Cloud, Azure, your own cluster, minikube or MicroK8s |
| **Smallest setup** | 6 CPU cores, 8 GB memory, 30 GB disk | For a local test: 6 CPU cores, 16 GB memory, 60 GB disk |
| **Full guide** | [elitea_compose](https://github.com/EliteaAI/elitea_compose#readme) | [elitea_helm](https://github.com/EliteaAI/elitea_helm#readme) |

### On one computer with Docker Compose

```sh
git clone https://github.com/EliteaAI/elitea_compose.git
cd elitea_compose
bash start.sh
```

1. Press Enter to accept the quick start. The script checks your computer and offers to install what is missing. If it installs Docker Desktop on a Mac, start Docker Desktop and run `bash start.sh` again.
2. Wait for the first start. It can take up to 15 minutes.
3. Open the address that the script shows. Use exactly that address: another one, even `localhost`, may not work.
4. Sign in as `admin` with the `ADMIN_PASSWORD` from the `inputs.env` file.

The quick start doesn't use HTTPS. Before your team works on it, turn on HTTPS and single sign-on: see [custom setup](https://github.com/EliteaAI/elitea_compose#custom-setup).

### On a local Kubernetes cluster with Helm

This option is for people who know Kubernetes. You need Docker, [minikube](https://minikube.sigs.k8s.io/docs/start/), [kubectl](https://kubernetes.io/docs/tasks/tools/), [Helm](https://helm.sh/docs/intro/install/) 3.12 or later, and `openssl`.

```sh
git clone https://github.com/EliteaAI/elitea_helm.git
cd elitea_helm
minikube start --cpus 6 --memory 16g --disk-size 60g
./examples/minikube/install.sh
```

1. Save the admin password that the script prints.
2. Wait until `kubectl -n elitea get pods` shows that all pods are running. The first start can take more than 10 minutes.
3. Run the `port-forward` command that the script prints and keep it running. It uses port 80, so your system may ask for administrator rights.
4. Open `http://localhost` and sign in as `admin`.

This setup is for testing only. For AWS, Google Cloud, Azure and single sign-on, follow the [chart guide](https://github.com/EliteaAI/elitea_helm/blob/main/charts/README.md). For the server sizes you need, see [elitea_helm](https://github.com/EliteaAI/elitea_helm#readme).

### After the installation

1. Connect an AI model: [AI providers](https://docs.elitea.ai/settings/project/ai-providers). ELITEA can't answer until it has one.
2. Learn to manage users, projects and settings: [Admin guide](https://docs.elitea.ai/admin-portal/overview).

## Build with ELITEA

You need access to an ELITEA environment and a [personal access token](https://docs.elitea.ai/settings/personal/personal-tokens).

| Tool | Use it to | Install | Needs |
| --- | --- | --- | --- |
| [elitea-cli](https://github.com/EliteaAI/elitea-cli) | Manage agents and pipelines from a terminal, or run Claude Code, Codex and GitHub Copilot CLI on your ELITEA models | `npm install -g @eliteaai/elitea-cli` | Node.js 22.21+ or 24+ |
| [elitea-sdk](https://github.com/EliteaAI/elitea-sdk) | Build agents and toolkits in Python | `pip install elitea-sdk` | Python 3.10+ |
| [elitea-mcp-client](https://github.com/EliteaAI/elitea-mcp-client) | Connect MCP servers on your computer to ELITEA | `pipx install elitea-mcp` | Python 3.11+ |
| [REST API](https://docs.elitea.ai/third-party/api-usage) | Call ELITEA agents from any application | No installation | |

## Repositories

These are the ones most people look for.

| Repository | What it is |
| --- | --- |
| [elitea_community](https://github.com/EliteaAI/elitea_community) | Public questions, bug reports and feature requests |
| [elitea_compose](https://github.com/EliteaAI/elitea_compose) | Installation on one machine with Docker Compose |
| [elitea_helm](https://github.com/EliteaAI/elitea_helm) | Installation on Kubernetes with Helm |
| [elitea.github.io](https://github.com/EliteaAI/elitea.github.io) | Source of the website and the documentation |
| [EliteaUI](https://github.com/EliteaAI/EliteaUI) | The web application that users see |
| [elitea_core](https://github.com/EliteaAI/elitea_core) | The main backend: agents, pipelines, skills and chats |
| [elitea-sdk](https://github.com/EliteaAI/elitea-sdk) | The Python library that runs agents and toolkits |
| [elitea_issues](https://github.com/EliteaAI/elitea_issues) | The team's own work tracker. To report something, use elitea_community |

<details>
<summary><b>All platform components, for developers</b></summary>

<br>

ELITEA is a set of plugins that run on [pylon](https://github.com/EliteaAI/pylon), its plugin host.

```mermaid
flowchart LR
    U["Browser<br>EliteaUI · admin_ui"] --> M["Main service<br>elitea_core and plugins"]
    U --> A["Sign-in service<br>auth_core and plugins"]
    M --> W["Worker service<br>indexer_worker · elitea-sdk"]
    W --> L["AI models<br>through LiteLLM"]
    W --> T["Your tools<br>and data"]
```

| Area | Repositories |
| --- | --- |
| Host and messaging | [pylon](https://github.com/EliteaAI/pylon), [arbiter](https://github.com/EliteaAI/arbiter), [bootstrap](https://github.com/EliteaAI/bootstrap), [shared](https://github.com/EliteaAI/shared) |
| User interfaces | [EliteaUI](https://github.com/EliteaAI/EliteaUI), [admin_ui](https://github.com/EliteaAI/admin_ui), [Maintenance-UI](https://github.com/EliteaAI/Maintenance-UI), [keycloak-themes](https://github.com/EliteaAI/keycloak-themes) |
| Projects and administration | [elitea_core](https://github.com/EliteaAI/elitea_core), [admin](https://github.com/EliteaAI/admin), [projects](https://github.com/EliteaAI/projects), [configurations](https://github.com/EliteaAI/configurations), [secrets](https://github.com/EliteaAI/secrets), [artifacts](https://github.com/EliteaAI/artifacts), [scheduling](https://github.com/EliteaAI/scheduling), [notifications](https://github.com/EliteaAI/notifications), [social](https://github.com/EliteaAI/social), [support_assistant](https://github.com/EliteaAI/support_assistant) |
| Running agents and indexing | [indexer_worker](https://github.com/EliteaAI/indexer_worker), [worker_core](https://github.com/EliteaAI/worker_core), [worker_client](https://github.com/EliteaAI/worker_client), [provider_worker](https://github.com/EliteaAI/provider_worker), [sdk_plugin](https://github.com/EliteaAI/sdk_plugin) |
| AI models | [runtime_engine_litellm](https://github.com/EliteaAI/runtime_engine_litellm), [runtime_interface_litellm](https://github.com/EliteaAI/runtime_interface_litellm) |
| Sign-in | [auth](https://github.com/EliteaAI/auth), [auth_core](https://github.com/EliteaAI/auth_core), [auth_form](https://github.com/EliteaAI/auth_form), [auth_init](https://github.com/EliteaAI/auth_init), [auth_mappers](https://github.com/EliteaAI/auth_mappers), [auth_oidc](https://github.com/EliteaAI/auth_oidc), [auth_saml](https://github.com/EliteaAI/auth_saml), [auth_idp_rpc](https://github.com/EliteaAI/auth_idp_rpc) |
| Usage, cost and monitoring | [usage](https://github.com/EliteaAI/usage), [costs](https://github.com/EliteaAI/costs), [tracing](https://github.com/EliteaAI/tracing), [logging_hub](https://github.com/EliteaAI/logging_hub) |
| Optional apps | [deepwiki_plugin](https://github.com/EliteaAI/deepwiki_plugin) (Wikis), [inventory_plugin](https://github.com/EliteaAI/inventory_plugin) (code knowledge graph), [imagegen](https://github.com/EliteaAI/imagegen) (image generation) |
| Development and testing | [centry](https://github.com/EliteaAI/centry) (local environment for developers), [elitea-testing-public](https://github.com/EliteaAI/elitea-testing-public) (automated tests) |

[See every public repository](https://github.com/orgs/EliteaAI/repositories)

</details>

## Get help

- **Ask or suggest:** [community discussions](https://github.com/EliteaAI/elitea_community/discussions)
- **Report a bug or request a feature:** [open an issue](https://github.com/EliteaAI/elitea_community/issues/new/choose)
- **Private question:** [email the support team](https://docs.elitea.ai/support/get-help#email-support)
- **Security problem:** don't post it publicly. [Report it privately](https://github.com/EliteaAI/elitea_community/security/advisories/new)

Not sure which one to use? [Get Help and Support](https://docs.elitea.ai/support/get-help) explains every option. To contribute, start with the [contribution guide](https://github.com/EliteaAI/elitea_community/blob/main/CONTRIBUTING.md).

## License

Most repositories use the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Some use another license or have no license file yet, so check the repository you want to use.
