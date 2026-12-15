---
title: Build your first agent on t10
audience: consumer
kind: guide
status: current
summary: Three ways to make an agent your own on t10, from no code (instructions, tools and skills in Workbench) to connecting MCP servers you already run, to your own module with its own data, tools, agent and web app from t10-template.
---

# Build your first agent on t10

t10 gives you the platform under your agents: sign-in and tenants, per-person permissions, the agent runtime, a web client, voice and live calls, sandboxes, knowledge, memory and a model gateway with an audit of every call. What's left is the part only your team knows: what the agent should do, and the systems it should do it in.

There are three ways in, each building on the one before. Start with the first; most teams find out what they need from it.

| | You write | Time | Runs on |
| --- | --- | --- | --- |
| [1. Shape an agent in Workbench](#1-shape-an-agent-in-workbench) | Instructions, in plain words | Minutes | The quickstart's full stack |
| [2. Connect tools you already have](#2-connect-tools-you-already-have) | Nothing, if you have an MCP server | Minutes | The full stack, with the `tools` module on |
| [3. Build your own module](#3-build-your-own-module) | A Go service: your data, tools and agent | About 10 minutes to a running module, then your code | [t10-template](https://github.com/tactenai/t10-template) |

Whichever way, the agent acts with the permissions of the person talking to it, what it creates can be undone, and what it changes waits for that person to confirm. You don't build any of that.

## 1. Shape an agent in Workbench

Start the full stack ([README, Run everything](../README.md#run-everything)) and sign in as the administrator.

1. Open **Administration** → **Agents** → **Ti Assistant**, and press **Customize**.
2. Under **Instructions**, write what your team needs from it: your terms, your tone, how you work. These come after the agent's own instructions.
3. Under **Tools**, keep every tool, or choose **Only the tools you choose**. Under **Skills**, add the procedures it should follow; under **Model**, pick its model.
4. Press **Test** to try your draft in a private chat. Nobody else sees it until you press **Publish**, with a reason. **History** keeps every version, and **Revert** goes back.

To give the agent a place in the team instead, press **New agent teammate** on the same page. A teammate has its own instructions and tools, appears in the organization, and takes work as tasks: people send it a task, and it answers on the task. If a run stops or fails, the task says so, and you can resume it.

## 2. Connect tools you already have

If your systems already speak [MCP](https://modelcontextprotocol.io), a tenant admin can add them as **Connectors**, and the agent uses their tools with the same per-person grants. Connectors need the `tools` module, which `compose.all.yml` doesn't run, so turn it on with `./t10` ([README, Choose what runs](../README.md#choose-what-runs)):

```sh
./t10 init      # or copy t10.example.yaml to t10.yaml, and set tools: on
./t10 up
```

Then add the server under **Administration** → **Agents** → the agent's **Connectors**.

## 3. Build your own module

When the agent needs data and actions that don't exist anywhere yet, such as a CRM, a booking system or your own workflow, build them as a **module**: a service with its own database, the tools your agents call, its own agent and, if you want, a web app. [t10-template](https://github.com/tactenai/t10-template) wires it into the platform (accounts, permissions, grants, OAuth clients, database, routes and secrets), so a module holds only your own logic.

You need Docker with Compose 2.24 or later and buildx, and Python 3. It runs the same platform images as the quickstart, beside it, on ports 38xxx.

```sh
git clone -o template https://github.com/tactenai/t10-template.git myproject
cd myproject
make doctor                  # Docker, Compose, buildx, Python, free ports
make up                      # the whole platform from published images
make new-module ID=crm       # a working module in modules/crm/: service, tools, agent, permissions
make test MODULE=crm         # its tests, against a stand-in for sign-in
make up                      # the platform with your module in it
make smoke                   # end to end: your agent answers, its tool call reaches your service
```

On a machine that already had the images, these took about 8 minutes in all: 2 for the first `make up`, 4 for the module's first test run (it builds the module's image), 2 for the second `make up`, and half a minute for `make smoke`. The first `make up` on a new machine also downloads the platform's images.

Until you add a model key, every command uses a scripted model, so `make smoke` passes with no key. For a real model, paste an OpenAI-compatible key as `LLM_API_KEY` in `site/secrets/local.env`; it uses Alibaba Cloud DashScope's `qwen-flash` unless you set `OPENAI_BASE_URL`, `SMART_MODEL_NAME` and `FAST_MODEL_NAME` in `site/config/ai-gateway-llm.env`. For Claude, paste `ANTHROPIC_API_KEY` instead and set `SMART_PROVIDER=anthropic` and `FAST_PROVIDER=anthropic` with Claude model names there ([the template's `new-project.md`](https://github.com/tactenai/t10-template/blob/main/platform/docs/new-project.md)). Run `make up` again after either change.

Open Workbench at <http://127.0.0.1:38083> and sign in as `admin@acme.example`, with `AUTH_ADMIN_PASSWORD` from `site/secrets/local.env`. Pick the **Crm** agent and ask it to *write a note titled "Globex renewal" saying they want five more seats*. It calls your module's tool, and the note waits for you to confirm it, the same as with the platform's own agents.

Then make it yours:

- **Your records and actions** are in `modules/crm/src/ontology.go`. The example has notes; replace them with what your business has. The agent's tools to describe, search, read and propose changes come from them.
- **Other tools** are in `modules/crm/src/tools.go`, and **who may do what** in `modules/crm/src/module/permissions/crm.yaml`.
- **The agent's instructions** are in `modules/crm/src/module/agents/crm/base.md`.
- After each change: `make fmt MODULE=crm`, `make test MODULE=crm` and `make reload MODULE=crm`.

The template's [`platform/docs/module.md`](https://github.com/tactenai/t10-template/blob/main/platform/docs/module.md) is the whole guide to a module, and [`platform/docs/new-project.md`](https://github.com/tactenai/t10-template/blob/main/platform/docs/new-project.md) goes from here to a server.

## Coming next: models tuned on your team's work

Every action an agent takes on t10 is either confirmed or undone by a person, and every model call is audited. That is a record of what your team accepted and what it didn't. We're building fine-tuning on it: a tenant opts in, and a smaller model learns your team's routine work, so it can run cheaper, and on your own hardware. It isn't in a release yet; [Discussions](https://github.com/tactenai/t10-quickstart/discussions) is the place to tell us what you'd want from it.
