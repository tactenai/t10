# t10: AI agents that do real work for your team

**A self-hosted AI agent platform with an open-source core and the hard parts already built: agents that act with each person's own permissions through MCP tools, undo and confirm on what they do, sandboxes, company knowledge, live voice calls, and an audit of every model call.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](#whats-open-source)
[![Runs on](https://img.shields.io/badge/runs%20on-Docker%20Compose-2496ED)](#run-it-yourself)
[![Models](https://img.shields.io/badge/models-OpenAI--compatible%20%7C%20Claude-8A2BE2)](docs/configure.md#choose-a-model)
[![Tools](https://img.shields.io/badge/tools-MCP-555)](#make-it-yours)
[![Hosted demo](https://img.shields.io/badge/demo-try%20it-brightgreen)](#try-the-hosted-demo)

**[Try the demo](#try-the-hosted-demo)** (nothing to install) · **[Run it](#run-it-yourself)** (about five minutes) · **[Build an agent](docs/build-your-agent.md)** · **[Architecture](ARCHITECTURE.md)** · **[中文](README.zh-CN.md)**

https://github.com/user-attachments/assets/458fe491-8eac-43ac-9e9f-4666b4a2b2ba

<sub>A three-minute tour, with captions and no sound. The answers are the agent's own and aren't sped up. [What happens when](#whats-in-the-video). No player above? [Download the video](https://github.com/tactenai/t10/raw/main/docs/videos/t10-tour.mp4) (MP4, 5 MB).</sub>

## Why t10

A team of ten can get an agent to answer questions in an afternoon. Letting it *act* for the whole team is a different project: whose permissions does it use, what did it just change, and how do you take it back? Large companies have platform teams for that. t10 is that platform, so you write only what makes your agents yours.

- **It can do no more than the person asking.** Every tool call runs on a short-lived token minted for that person's conversation. There's no service account that sees everything.
- **You stay in charge.** What the agent creates can be undone for 24 hours. Edits, comments and sends wait until you confirm, unless you turn on **Let your assistant act without asking** in **Settings**.
- **It runs on your machines, with your model.** Any OpenAI-compatible model or Claude, started with Docker Compose.

## See it work

| It does the work | You stay in charge |
| --- | --- |
| **Answers from your documents.** Carol gets the refund policy, and where it came from. | **Take it back.** Dave's assistant made a task at once. Home lists it, with Undo. |
| ![The assistant answers a refund question from the company's refunds and returns policy](docs/images/ask.jpg) | ![Home, with a new task under Done for you and an Undo button](docs/images/undo.jpg) |
| **Runs code in a sandbox.** Frank attached 2,400 orders and asked which carrier is late. | **Confirm first.** Erin's comment waits until she says yes. |
| ![The assistant names the late carrier and the week it started, and offers the chart it drew as a file](docs/images/sandbox.jpg) | ![Home, with a drafted comment under For you to confirm, and Dismiss and Confirm buttons](docs/images/confirm.jpg) |
| **Browses while you watch.** Erin sees the page live, and can take control. | **Every model call is recorded.** Who asked, how many tokens, and how it ended. |
| ![The assistant's answer beside a live view of the web page it opened](docs/images/browser.jpg) | ![The platform console's model calls: usage by tenant, and each session with its user, tokens and outcome](docs/images/audit.jpg) |

**Work moves through people and agents.** A work group's workflow says who holds each stage, where it branches and what can be sent back.

![A work group's workflow: Triage branches to Approve for refunds over $500 or straight to Refund, Approve can send changes back, and each stage shows its holder and open tasks](docs/images/work-group-workflow.png)

<sub>The people, tasks and documents are sample data. Your own install starts empty. Undo, confirm and workflows are in both stacks; the rest needs the [full stack](#run-everything), and the sandbox is an [optional module](docs/configure.md#choose-what-runs).</sub>

## Run it yourself

You need Docker with Compose 2.24.4 or later, ports `28081`, `28082`, `28083` and `29800` free, and an API key for a model that supports tool calling ([tested providers](docs/configure.md#choose-a-model)).

```sh
git clone https://github.com/tactenai/t10.git && cd t10
cp .env.example .env          # put your model key in it
docker compose up -d --wait
```

Open <http://127.0.0.1:28083> (not `localhost`) and sign in as `felix@acme.example` with the password `change-me-enterprise-admin`. This is a local stack with development secrets, so don't expose it to a network you don't trust.

Then start a conversation and send:

1. `Create a task for me titled "Renew the Acme contract" with high priority.` The task is made at once. **Home** lists it under **Done for you**, where you can undo it.
2. `Which tasks do I have? Add a comment "checked" to the first one, then tell me what you did.` The comment is only a draft. Open **Home** and press **Confirm**.
3. Paste a screenshot into the message box and ask what's in it. The model has to be one that reads images.

<details>
<summary><b>Check that it really happened, without trusting the agent's reply</b></summary>

```sh
docker compose exec postgres psql -U t10 -d collab \
  -c "select kind, actor_grant_id, at from collab.events order by at"
```

Each row is a write. `actor_grant_id` shows the grant the agent ran under, and is empty for what you did yourself, such as confirming the comment.

</details>

To stop, `docker compose stop` keeps your data and `docker compose down -v` deletes everything. If something goes wrong, see [Troubleshooting](docs/troubleshooting.md).

### Run everything

That was the light stack: Workbench, sign-in, tasks and one agent. `compose.all.yml` runs the whole platform, with the model gateway, the Ti Assistant, the platform console, knowledge, memory, automations and live calls:

```sh
docker compose -f compose.all.yml up -d --wait
```

Add `-f compose.all.yml` to every other `docker compose` command too. `FAST_MODEL_NAME` and `SMART_MODEL_NAME` in `.env` name your provider's models, and voice needs [speech keys](docs/configure.md#voice-full-stack). The file lists the ports it publishes at its top. Then:

1. **Add an agent teammate.** In **Administration** → **Agents**, open **Ti Assistant**, press **New agent teammate**, then send it a task.
2. **Ask your documents.** Upload one under **Knowledge**, start a conversation with **Ti Assistant** and ask about it.
3. **Look behind the reply.** Open **Model calls** in the console at <http://127.0.0.1:28020>.

To add the sandbox, or run only some modules, [choose what runs](docs/configure.md#choose-what-runs) with `./t10 init`.

## Try the hosted demo

Open <https://t10-workbench.platform.tacten.ai>, sign in as someone at **Acme**, a sample company, pick the **Ti Assistant** and paste their line:

| Sign in as | Password | Works in | Try |
| --- | --- | --- | --- |
| `bob@platform.tacten.ai` | `35f33837c6a6` | sales | *What do I need to do today, and is anything blocking the Northwind proposal?* |
| `carol@platform.tacten.ai` | `93d81d624e30` | support | *A customer wants a refund for an order delivered 40 days ago. What can we offer?* |
| `dave@platform.tacten.ai` | `9e5266e3927e` | finance | *Create a high-priority task for me: check whether the second Contoso charge settled.* Then undo it on **Home** |
| `erin@platform.tacten.ai` | `799c934a1f7a` | engineering | *Add a comment to the export timeout bug: the query needs an index on account_id.* Then confirm it on **Home** |
| `frank@platform.tacten.ai` | `f292f01853d6` | facilities | Anything you like, or press **Call** to talk to it |
| `alice@platform.tacten.ai` | `f01097f5c486` | tenant admin | Open **Administration**: people, roles, agents and policies |

- **Shared and public.** Everyone who reads this can use these accounts at once, and they all see the same tenant. Don't enter anything you want to keep private, and please don't change a password.
- **Not always on.** The demo runs on one machine. It may be reset, and its passwords may change.
- **Language.** If the pages open in Chinese, press **English** on the account page.
- **No platform console.** To see it, [run the full stack](#run-everything).

## What's built in

| You'd otherwise build | t10 gives you | Source |
| --- | --- | --- |
| Agent runtime | Two harnesses, `agent-ti` and `agent-pi`: the agent loop, tool calls, conversations and retries | Open |
| Sign-in and permissions | Tenants, members, roles and partner sign-in. Every tool call runs on a short-lived token minted from a grant tied to the person's conversation, and the services refuse anything else, so the agent can do no more than that person can. [How it works](#how-it-works) | Open |
| Safe actions | What the agent creates is listed under **Done for you**, with **Undo** for 24 hours. Edits, comments and sends wait under **For you to confirm**. Every write records the grant that made it | Open |
| A web client | Workbench: chat with pictures, tasks, work groups with workflows, administration | Open |
| Voice and live calls | Voice messages with live text, and WebRTC calls with barge-in, in the same conversation | Open call worker; voice messages through the gateway image |
| Agents as teammates | Agents with a place in the org that take work as tasks, and say when a run stops or fails | Image |
| Sandboxes | A workspace per conversation where the agent writes files and runs code in a container | Image |
| Knowledge and memory | Document upload and search with no vector database needed; what each person's, team's and company's assistant remembers | Image |
| Model gateway | Any OpenAI-compatible model or Claude, aliases, provider fallback, quotas, a tenant's own keys, and an audit of every call | Image |
| Your own systems | Tools are [MCP](https://modelcontextprotocol.io) servers; [t10-template](https://github.com/tactenai/t10-template) scaffolds your own module with its data, tools, agent and web app, under the same permission checks | Open |
| Deploying it | Docker Compose on a laptop, Kubernetes on a cluster, both from one config file with [t10-deploy](https://github.com/tactenai/t10-deploy) | Open |

*Open* is Apache 2.0 source; *Image* ships as a prebuilt image for now. [What's open source](#whats-open-source) lists the repositories.

## Make it yours

[Build your first agent](docs/build-your-agent.md) has three ways in:

- **No code:** write an agent's instructions and choose its tools in Workbench.
- **Tools you already have:** connect your MCP servers.
- **Your own module:** scaffold a service such as a CRM, with its data, tools, agent and web app, from [t10-template](https://github.com/tactenai/t10-template). About 10 minutes to a running module.

## How it works

This is the light stack. [ARCHITECTURE.md](ARCHITECTURE.md) explains the whole platform: its layers, components, tokens, data and key flows.

```mermaid
flowchart LR
  you["You, in a browser"] --> workbench
  workbench -->|"/agent"| pi["agent-pi<br/>Agent loop and conversations"]
  workbench -->|sign-in| auth["auth-server<br/>Identity and grants"]
  pi -->|short token from a grant| auth
  pi -->|chat completions| model["Your model provider"]
  pi -->|"MCP tools, as you"| collab["t10-collab<br/>Tasks"]
```

When the model calls a tool, `agent-pi` mints a short-lived token from a grant tied to your conversation. `t10-collab` refuses anything else, including your own sign-in token, so the agent can do no more than you can.

| Service | Role | Address |
| --- | --- | --- |
| `workbench` | Web client | <http://127.0.0.1:28083> |
| `auth-server` | Users, tenants, tokens and agent grants | <http://127.0.0.1:28081> |
| `agent-pi` | The agent loop, and the conversations | <http://127.0.0.1:29800> |
| `t10-collab` | The agent's tools, an MCP server for tasks | <http://127.0.0.1:28082> |
| Postgres | Storage for `auth-server`, `workbench` and `t10-collab` | Not published |

`agent-pi` keeps conversations in SQLite on its own volume.

## What's open source

The [light stack](#run-it-yourself) is built entirely from open-source repositories under Apache 2.0: [workbench](https://github.com/tactenai/workbench), [auth-server](https://github.com/tactenai/auth-server), [agent-pi](https://github.com/tactenai/agent-pi) and [t10-collab](https://github.com/tactenai/t10-collab). So are [agent-ti](https://github.com/tactenai/agent-ti), [t10-livekit-agent](https://github.com/tactenai/t10-livekit-agent), [t10-deploy](https://github.com/tactenai/t10-deploy), [t10-modkit](https://github.com/tactenai/t10-modkit), [t10-template](https://github.com/tactenai/t10-template) and [t10-mac-client](https://github.com/tactenai/t10-mac-client).

The [full stack](#run-everything) adds services that ship as prebuilt images only, for now: `ai-gateway`, `t10-agent-control`, `t10-automations`, `t10-console`, `t10-knowledge`, `t10-memory` and the `t10-agents` configuration. So does the optional `t10-sandbox`. The operations add-on is a separate paid product.

## Documentation

| | |
| --- | --- |
| [Build your first agent](docs/build-your-agent.md) | From instructions in Workbench to your own module |
| [Configure t10](docs/configure.md) | Modules, models, voice, language, partner sign-in, environment hosts |
| [Manage users](docs/users.md) | Add people, sample accounts for testing roles, tokens for scripts |
| [Troubleshooting and checks](docs/troubleshooting.md) | What symptoms mean, checking a stack without a model key, building from source |
| [Architecture](ARCHITECTURE.md) | How the platform is put together |

### What's in the video

Recorded on the [full stack](#run-everything) at release v2026.12.26, with Claude as the model and the optional `sandbox` module on, with internet access and web browsing allowed.

| Time | What happens |
| --- | --- |
| 0:04 | Set up with Docker and a model key |
| 0:13 | **Ask:** Bob asks what's due today and what blocks a proposal |
| 0:36 | **Know:** Carol gets an answer from the company's refund policy, with its source |
| 0:53 | **Undo:** Dave has a task created, then takes it back |
| 1:10 | **Confirm:** Erin's comment waits until she confirms it |
| 1:31 | **Sandbox:** Frank attaches 2,400 orders; the assistant writes and runs code to find the late carrier, corrects its own chart and hands it over as a file |
| 2:20 | **Sandbox browser:** Erin watches live as it opens a web page and answers from it |
| 2:45 | **Team:** a refund moves through a work group's workflow to its approver |
| 3:06 | **Audit:** the platform console lists every model call |

## Coming next

**Models tuned on your team's work.** Every action an agent takes on t10 is confirmed or undone by a person, and every model call is audited: a record of what your team accepted and what it didn't. We're building fine-tuning on it, so a smaller model can learn your team's routine work and run it cheaper, on your own hardware. [Tell us what you'd want from it](https://github.com/tactenai/t10/discussions).

## Community

Ask a question or tell us what you're building in [Discussions](https://github.com/tactenai/t10/discussions), and report a bug in [Issues](https://github.com/tactenai/t10/issues). If t10 is useful to you, a star helps other people find it.

## License

Apache License 2.0. See [LICENSE](LICENSE).
