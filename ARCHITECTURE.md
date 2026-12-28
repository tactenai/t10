# t10 architecture

This page explains how the t10 platform is put together: its layers, its components, how a request travels through them, who holds which data and credentials, and how the stacks in this repository are deployed. [README.md](README.md) explains how to run it.

## In one paragraph

t10 is a multi-tenant platform where a company's people, and agents working with them, get work done by text and voice. A person signs in to their company's **tenant** and talks to an **assistant** that acts with exactly that person's rights. **Agent teammates** act as the tenant's own agent accounts and take work as tasks. The shared work itself lives in **business modules**: tasks and workflows, documents and memory. The platform decides where each conversation runs, which models and tools it may reach, and records what happened.

## Principles

These decisions shape everything else:

- **One identity issuer.** `auth-server` is the only service that issues t10 tokens. Every other service verifies them offline against its public keys (JWKS).
- **Agents never hold more authority than the person they act for.** A conversation runs under a *grant* made from the person's sign-in, and each model or tool call carries a 5-minute token minted from that grant. Services refuse anything else, including the person's own sign-in token.
- **The harness owns the conversation.** A harness (the engine running the loop of model and tool calls) holds the transcript, prompts and tools. Everything else submits input and reads events.
- **Harnesses and modules plug in behind contracts.** Any harness that speaks the `/agent` protocol can host agents; any service that answers the module contract can be a business module. Clients name agents and module IDs, never implementations.
- **Each service owns its data.** No service reads another's tables. A screen that needs several sources asks each owner with the viewer's token.
- **Text and live audio take different paths into one conversation.** Typed turns use HTTP with server-sent events (SSE); live calls use WebRTC. You can type, call, and type again in the same conversation.
- **Everything between a client and a harness is optional.** The light stack runs without gateways or a control plane; each piece adds a capability when it's turned on.

## Layers

A request enters at the top and goes down. Nothing below calls into a client, and nothing calls into a harness except through its contract.

| Layer | Components | What it decides |
| --- | --- | --- |
| 1. Clients | `workbench` (web app and its backend), `t10-console`, `t10-mac-client` | What a person sees. The backend holds the person's tokens, so the browser never does |
| 2. Media | LiveKit server | Relays call audio and captions |
| 3. Routing | `ai-gateway-agent` for text, `t10-livekit-agent` for calls | Which harness and replica a conversation lives on. Stateless: the session ID is the route |
| 4. Harnesses | `agent-pi`, `agent-ti` | The conversation: prompts, tool choice, model rounds, the transcript |
| 5. Gateways | `ai-gateway-llm` for models and speech, `ai-gateway-tools` for tools (optional) | Which provider and key serves a call, whether a tool call is allowed, what is recorded |
| 6. Business modules | `t10-collab`, `t10-knowledge`, `t10-memory`, and your own modules from [t10-template](https://github.com/tactenai/t10-template) | Their records, record-level access and workflows |
| 7. Platform services | `auth-server`, `t10-agent-control`, `t10-automations` | Identity and grants; routes, tenant settings and policy; runs nobody typed |

Two rules hold the layering together:

- **Control is read as a copy.** Routers, gateways and harnesses read `t10-agent-control` through versioned feeds every few seconds and keep their last good copy. If control goes down, changes wait, but nothing that is already running stops.
- **Tokens narrow on the way down.** A person's token becomes a grant, the grant becomes a 5-minute token for one runtime, and at the tool gateway that becomes a token for one module.

## The two stacks in this repository

### Light (`compose.yml`)

Four services and Postgres, all open source.

```mermaid
flowchart LR
  browser["Browser"] -->|"cookie only"| workbench["workbench<br/>web app + backend"]
  workbench -->|"sign-in, admin"| auth["auth-server<br/>identity, tenants, grants"]
  workbench -->|"/agent, user token"| pi["agent-pi<br/>Pi Assistant"]
  workbench -->|"module proxy"| collab["t10-collab<br/>tasks, work groups"]
  pi -->|"grants, tokens"| auth
  pi -->|"chat completions"| model["Your model provider"]
  pi -->|"MCP, token from the grant"| collab
```

### Full (`compose.all.yml`)

Every module except workspaces, which you add by choice. Dashed lines are optional modules that are off in `compose.all.yml`.

```mermaid
flowchart TB
  subgraph clients["Clients"]
    workbench["workbench<br/>web app; backend holds tokens"]
    console["t10-console<br/>platform console"]
  end

  livekit["LiveKit server"]
  voice["t10-livekit-agent<br/>voice loop, barge-in"]
  router["ai-gateway-agent<br/>places sessions, routes by session ID,<br/>voice messages"]

  subgraph harnesses["Harnesses"]
    pi["agent-pi<br/>Pi Assistant · SQLite"]
    ti["agent-ti<br/>Ti Assistant and agent teammates"]
  end

  llm["ai-gateway-llm<br/>models, speech, keys, model-call audit"]
  tools["ai-gateway-tools (optional)<br/>tool policy, connectors, tool audit"]

  subgraph modules["Business modules"]
    collab["t10-collab<br/>tasks, work groups, workflows"]
    knowledge["t10-knowledge<br/>documents and search"]
    memory["t10-memory<br/>person, team, company memory"]
  end

  subgraph platform["Platform services"]
    auth["auth-server<br/>identity, tenants, roles, grants"]
    control["t10-agent-control<br/>routes, tenant settings, model keys"]
    automations["t10-automations<br/>schedules, events, agent teammates' runs"]
  end

  providers["Model and speech providers"]

  workbench -->|"/agent"| router
  workbench -->|"module proxy"| collab
  workbench -->|"module proxy"| knowledge
  workbench -->|"module proxy"| memory
  workbench -->|"module proxy"| automations
  workbench -->|"tenant agent settings"| control
  workbench -->|"sign-in, admin"| auth
  workbench -->|"room token"| livekit
  livekit <--> voice
  voice -->|"by session ID"| router
  voice -->|speech| llm
  router --> harnesses
  automations -->|"/agent, as a client"| router
  harnesses -->|"model calls"| llm
  harnesses -->|"MCP, token from the grant"| modules
  harnesses -.->|"MCP, when tools is on"| tools
  tools -.-> modules
  llm --> providers
  harnesses -->|grants| auth
  collab -->|"module events"| automations
  automations -->|"run results"| collab
  control -->|"route snapshot"| router
  control -->|"tenant skills, settings"| harnesses
  control -->|"model keys"| llm
  console --> control
  console -->|"model calls"| llm
```

## Components

"Source" says where the code is. Components marked *image* ship as prebuilt images whose source isn't published yet.

| Component | Source | Stack | Owns | Port here |
| --- | --- | --- | --- | --- |
| [`workbench`](https://github.com/tactenai/workbench) | Open | Go backend embedding a React app | Browser sessions only | `28083` |
| [`auth-server`](https://github.com/tactenai/auth-server) | Open | Go, Postgres | Accounts, sign-in, tenants, org units, memberships, business roles, grants, the identity audit log | `28081` |
| [`agent-pi`](https://github.com/tactenai/agent-pi) | Open | TypeScript on Node, SQLite | Sessions, transcripts, runs, tools, skills, sub-agents | `29800` |
| [`agent-ti`](https://github.com/tactenai/agent-ti) | Open | Rust, SQLite or Postgres | The same as agent-pi, for several agents per process | `28130` |
| [`t10-collab`](https://github.com/tactenai/t10-collab) | Open | Go, Postgres | Tasks, comments, files on tasks, work groups and their workflows, hand-offs, notifications | `28082` |
| [`t10-livekit-agent`](https://github.com/tactenai/t10-livekit-agent) | Open | Go, LiveKit SDK | The live-call loop: voice detection, speech to text, the agent turn, text to speech, barge-in | (none) |
| `ai-gateway` | Image | Go, Postgres for audit | Model aliases and fallback, provider and tenant keys, model-call audit and usage, voice messages; tool policy and audit as `ai-gateway-tools` | `27200` (llm), `27201` (agent) |
| `t10-agent-control` | Image | Go, Postgres | Agents, pools and routes; each tenant's skills, agent customizations, teammates, connectors, model keys and policy | `28085` |
| `t10-console` | Image | Go, server-rendered pages | Platform administration: fleet, tenants and users, model calls | `28020` |
| `t10-automations` | Image | Go, Postgres | Schedules, event rules, firings, standing-grant references | `28030` |
| `t10-knowledge` | Image | Go, Postgres | Tenant documents, versions, extracted text, search index, document sets | `28050` |
| `t10-memory` | Image | Go, Postgres | Memory records for a person, a team and the company | `28250` |
| `t10-agents` | Image | Configuration | Ti's prompts, tools and catalog entries, copied into agent-ti at start | (none) |
| LiveKit server | [livekit/livekit](https://github.com/livekit/livekit) | Go | WebRTC rooms | `8890`–`8892` |
| Postgres 17 | Upstream | | One database per service | Not published |

Every Go service is built on [`t10-modkit`](https://github.com/tactenai/t10-modkit) (configuration, Postgres migrations, HTTP errors, telemetry, token verification) and answers `/healthz`, `/readyz` and `/docs/mcp`, which serves its own documentation to coding agents over MCP.

## Identity and tokens

Every credential is issued by `auth-server` and verified offline, except the LiveKit room token, which is signed with LiveKit's shared secret. Access tokens are ES256 JWTs that live 5 minutes. Anything longer-lived is a server-side record a token is minted from, so revoking it takes effect everywhere within 5 minutes.

| Credential | Who holds it | Lifetime | Made from |
| --- | --- | --- | --- |
| Session | The `workbench` backend (never the browser), the Mac client's Keychain | Hours to days, server-side | A sign-in |
| User access token | The same | 5 minutes | A session |
| Agent grant | A harness session, by ID only; a voice worker; an automation's firing | 8 hours, extended by use up to 24 | A user token, or a standing grant |
| Delegated token | A harness, for one call | 5 minutes | The grant, at `auth-server`'s `/v1/token` |
| Standing grant | `t10-automations` | 90 days, renewed by use | A live user token, or an agent account |
| Service token | A service calling another as itself | 5 minutes | Client credentials |
| Room token | A call's participants | 10 minutes | Signed with the LiveKit secret |

**Permissions.** Tenant admin and platform admin are built in. Everything else is a **business role** that a tenant admin composes from the permissions modules declare. A module asks `auth-server` whether the caller may take an action on each protected request; tokens carry no permission lists.

**Tenancy.** Every row carries its tenant, and every request's tenant comes from its token, never from a header or body. Tenants share processes and databases; they're kept apart by token checks and owner checks in each service.

## Agents

### Harnesses

`agent-pi` and `agent-ti` implement the same protocol and the same agent configuration (`agent.json`), so clients and agents move between them:

1. **Transport.** `POST /agent` takes JSON-RPC (`session.create`, `prompt`, `steer`, `interrupt`, `cancel`, `greet` and more), answered as JSON or SSE. `GET /agent` is the resumable event stream.
2. **Auth.** The harness verifies the caller's token, then creates or reuses the session's agent grant.
3. **Turn loop.** Rounds of one model call and parallel tool calls. Skills and tools are activated on demand. Every model and tool step is journaled, so after a crash an interrupted tool call goes back to the model as interrupted instead of running twice.
4. **Events.** `text.delta`, `speech` (sentences ready for text to speech), `tool.*`, `message.end` and more, fanned out to every open stream.
5. **Edges.** Model calls go out by alias (`smart`, `fast`) over the OpenAI or Anthropic API. MCP servers get a short token minted from the session's grant. Tenant skills and settings come from `t10-agent-control`, cached for seconds and pinned for the whole turn.

agent-pi runs one agent per process and pins each session to its replica. agent-ti hosts several agents per process and, on Postgres, lets any replica continue any session. Its README has a side-by-side load comparison.

### Assistants and teammates

- An **assistant** acts for one person, with that person's rights.
- An **agent teammate** is a tenant agent account in `auth-server`, with a manager, a place in the organization and business roles. People send it tasks the way they send them to each other. It works with its own rights and answers on the task, and its manager approves its gated actions.
- A tenant admin **customizes** an agent in Workbench: extra instructions, tools turned off, the model to use. Customizing only narrows what the agent may do. Drafts are tried in a test chat that runs simulated, so it changes nothing.

### Confirm and undo

Modules describe their records, links and actions as data (the **ontology**), and every action has an agent tier:

- `undoable`: the agent applies it, and the person can undo it. It's listed under **Done for you** on Workbench's Home.
- `propose`: the agent drafts it, and the person confirms it under **For you to confirm**.
- `never`: agents can't take it. Money, consent and scope are always `never`.

A person can turn on **Let your assistant act without asking** for a module. That applies `propose` actions directly, audited as such; `never` stays out of reach.

## Business modules

A business module is a service that owns one kind of tenant data and the access rules for it. Adding one changes configuration, with no change to shared code.

1. One module, one service, one database.
2. The contract is network-only, HTTP and MCP, so a module can be written in any language.
3. Shared components use a module ID, never a module name in code.

Every module answers `GET /v1/module` (its manifest: ID, permissions, capabilities, screens), notifications, settings, health and docs. Optionally it serves MCP tools at `/mcp`, the ontology's generic routes, and run results from automations. Records point across modules with opaque `<module>:<type>:<id>` references, resolved by their owner with the viewer's token.

- **`t10-collab`:** people and agent teammates share tasks. A **work group** has a charter and a **workflow**: stages, each with a holder and what a pass hands on, with optional branches. Moving a task along writes an append-only hand-off, and a task's Activity timeline shows who did what.
- **`t10-knowledge`:** document upload, extraction, versions and ranked word search in Postgres, with no model or vector database needed. Optional AI search terms and semantic search can be turned on. Admins group documents into sets that agents must name when they search.
- **`t10-memory`:** short records that last across conversations, in three scopes: a person's own, a team's and the company's. Only a person makes memory active: assistants draft and teammates suggest. Before each turn, agent-ti reads the relevant memory as one data section.

[t10-template](https://github.com/tactenai/t10-template) starts a project with your own module (a CRM, say) on these images, with tools your agents can use under the same permissions.

## Key flows

### A typed turn

1. The browser sends the prompt to the `workbench` backend with its session cookie.
2. The backend adds the user's token and calls `session.prompt` through `ai-gateway-agent` (or straight to `agent-pi` on the light stack), which routes it to the harness replica named in the session ID.
3. The harness runs model rounds through `ai-gateway-llm` and tool calls against the modules, each with a delegated token minted from the session's grant.
4. Output streams on the conversation's `GET /agent` event stream. If the connection drops, the browser reconnects with `Last-Event-ID`, and the run continues either way.

### A tool call

1. The harness calls the module's MCP server with a 5-minute token minted from the session's grant. With `ai-gateway-tools` on, the call goes through the gateway instead: it checks the tenant's customization and policy, exchanges the token for one good only at that module, and records the decision.
2. The module verifies the token and checks its own record-level rules and the person's business roles.
3. An `undoable` action applies and appears under **Done for you**; a `propose` action becomes a draft under **For you to confirm**.

### A live-call turn

```mermaid
sequenceDiagram
  participant C as Browser
  participant Auth as auth-server
  participant LK as LiveKit server
  participant Voice as t10-livekit-agent
  participant H as Harness
  participant LLM as ai-gateway-llm

  C->>Auth: 1 Admission request
  Auth->>C: 2 Room token, grant
  C->>LK: 3 Join room, publish microphone
  LK->>Voice: 4 Audio, grant ID
  Voice->>Auth: 5 Exchange grant
  Auth->>Voice: 6 Delegated token
  Voice->>H: 7 session.greet (agent-ti)
  Voice->>LLM: 8 Speech to text
  Voice->>H: 9 session.prompt or interrupt
  H->>LLM: 10 Model rounds
  H->>Voice: 11 text.delta over SSE
  Voice->>LLM: 12 Text to speech
  Voice->>LK: 13 Audio and captions
  LK->>C: 14 Reply plays
```

Steps 1 to 3 run once per call; 5 and 6 run only when the cached token needs replacing. Barge-in stays in the voice worker, which cuts its audio at once when the person speaks.

### Work passed to an agent teammate

1. A person moves a task to a stage held by an agent teammate. `t10-collab` writes a hand-off and posts a module event to `t10-automations`.
2. `t10-automations` fires the teammate's automation as its agent account and calls `/agent` like any client.
3. The teammate's run reads a brief of the task, works with its own roles and tools, then accepts, answers, asks a question, or passes the task to the next stage.
4. When the run ends, `t10-automations` posts the result to collab. If the agent still holds the task, collab marks it and tells the lead or the sender, and a person can **Resume** it.

### A scheduled run

1. At the scheduled time, `t10-automations` claims the firing once (`FOR UPDATE SKIP LOCKED`).
2. It creates a child grant from the person's standing grant and starts a session through `ai-gateway-agent`, which places it on a harness that keeps runs durable.
3. The run's tool calls carry the scheduled trigger, so the tenant's rules for scheduled runs apply.
4. The person gets a notification, and the conversation is in their sidebar.

## Data

| Store | Owner | Holds | Never holds |
| --- | --- | --- | --- |
| `auth` | `auth-server` | Users, credentials, sessions, tenants, memberships, roles, grants, the identity audit log | Conversation content |
| Harness store | `agent-pi` (SQLite), `agent-ti` (SQLite or Postgres) | Sessions, messages, events, tool calls | Tokens: a session keeps only its grant ID |
| `collab`, `knowledge`, `memory` | Each module | Its own records | Another module's records, except as references |
| `agent_control` | `t10-agent-control` | Routes, tenant settings, skills, teammates, model endpoints and keys (sealed) | Conversation content |
| `automations` | `t10-automations` | Automations, firings, their grant and session IDs | A run's reply |
| Model-call audit | `ai-gateway-llm` | Each call's facts, and its bodies for a few days | Anything past those limits |
| `workbench`, `console` | Each web backend | Browser sessions | Business data |

## Scaling

| Component | How it scales |
| --- | --- |
| `ai-gateway-agent`, `workbench`, `auth-server`, modules, `t10-agent-control` | Add replicas; state is in Postgres |
| `agent-pi` | Add replicas; each session stays on its replica for life |
| `agent-ti` on Postgres | Add and remove replicas freely; another replica takes over a lost one's runs |
| LiveKit and voice workers | Add nodes and workers; a call stays on its worker |
| `t10-automations` | Replicas claim firings with `SKIP LOCKED` |

Nothing needs a message broker: a harness already fans events out to every open stream, and the session ID tells every caller which replica to reach.

## Deployment

Every stack is one config file that [t10-deploy](https://github.com/tactenai/t10-deploy) checks against its module catalog and renders: plain Compose for `target: compose`, or a Kustomize overlay for `target: kubernetes`.

- A config names the **modules** that are on (`core`, `gateway`, `control`, `ti`, `knowledge`, `memory`, `automations`, `voice`, `console`, `tools`, `sandbox`, `external-agents`), their settings, and a **release**.
- A **release** pins every image by the commit it was built from. This repository's tags share the release's name.
- A module needed by another is turned on with the reason. The lists several services share (module URLs, harness clients, routes) are built from the modules that are on.
- `compose.yml` and `compose.all.yml` here are rendered from `t10.light.yaml` and `t10.all.yaml`; `./t10 init` writes your own config. See [README.md](docs/configure.md#choose-what-runs).

Each image is built for amd64 and arm64 and published to GitHub Container Registry.

## Not in this repository

- **Workspaces (`sandbox`):** a Linux sandbox per conversation in which Ti writes files and runs code. It's an optional module, off in both Compose files, because it drives your machine's Docker.
- **The operations add-on:** health checks, playbooks and an SRE agent for platform administrators. It's a separate paid product.

## Further reading

- [agent-pi's protocol](https://github.com/tactenai/agent-pi/blob/main/docs/api.md), shared by both harnesses
- [auth-server's design](https://github.com/tactenai/auth-server/blob/main/docs/design.md) and [agent identity](https://github.com/tactenai/auth-server/blob/main/docs/agent-identity.md)
- [t10-collab's design](https://github.com/tactenai/t10-collab/blob/main/docs/design.md)
- [t10-deploy's modules](https://github.com/tactenai/t10-deploy/blob/main/docs/modules.md)
- [t10-modkit's module design](https://github.com/tactenai/t10-modkit/blob/main/docs/module-design.md)
