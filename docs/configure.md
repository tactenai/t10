---
title: Configure t10
audience: operator
kind: guide
status: current
summary: "Choose which modules run, and set the model, voice, language, time zone, environment host and partner sign-in for the stacks in this repository."
---

# Configure t10

Run every command here from the repository root. Start with [the README](../README.md#run-it-yourself) if t10 isn't running yet.

Every image comes from GitHub Container Registry (`ghcr.io`), for amd64 and arm64, pinned by the commit it was built from. Each [release tag](https://github.com/tactenai/t10/tags) marks a set that was checked together.

- [Choose what runs](#choose-what-runs)
- [Choose a model](#choose-a-model)
- [Voice](#voice-full-stack)
- [Language and time zone](#language-and-time-zone)
- [Partner sign-in](#partner-sign-in)
- [An environment host](#an-environment-host-optional)

## Choose what runs

Both Compose files are written by [t10-deploy](https://github.com/tactenai/t10-deploy) from `t10.light.yaml` and `t10.all.yaml`. To run your own choice of modules, let `./t10` write a `t10.yaml` for you, then check it, write it and start it. `./t10` downloads t10-deploy once (the version in `.t10-deploy-version`, checked against its checksums) into `~/.t10/bin/`, so you need nothing but Docker: no Go, no build.

```sh
./t10 init                     # asks a few questions, writes a commented t10.yaml
                               # (or: cp t10.example.yaml t10.yaml, and turn modules on or off)
./t10 doctor                   # Docker, ports, keys, disk: what to fix first
./t10 plan                     # what would run and why; starts nothing
./t10 up                       # writes .t10/compose.yml and starts it
./t10 status                   # what is running; ./t10 logs agent-ti; ./t10 down
./t10 upgrade                  # what moving to a newer release would change
```

A module that needs another turns it on, and `plan` says why: `ti` brings `gateway`. Keys stay in `.env`, written `${NAME}` in the config. `./t10 down`, `status` and `logs` manage the stack, and `docker compose -f .t10/compose.yml ...` works as on any Compose file. [t10-deploy's `docs/commands.md`](https://github.com/tactenai/t10-deploy/blob/main/docs/commands.md) lists every command; `T10_DEPLOY_IMAGE` runs a t10-deploy image instead of the binary.

| Module | What it adds |
| --- | --- |
| `core` | Always on: workbench, sign-in, tasks and the Pi Assistant |
| `gateway` | `ai-gateway`: voice messages, model aliases, provider fallback, quotas and model-call audit |
| `control` | `t10-agent-control`: per-tenant agent settings and model keys, agent teammates, routes that change without a deploy |
| `ti` | `agent-ti`: the Ti Assistant and agent teammates |
| `knowledge` | `t10-knowledge`: document upload and search |
| `memory` | `t10-memory`: what each person's, team's and the company's assistants remember |
| `automations` | `t10-automations`: work that runs on a schedule or an event, and what wakes agent teammates |
| `voice` | LiveKit and a voice worker: live calls. The **Call** button doesn't work without it |
| `console` | `t10-console`: the platform console |
| `sandbox` | `t10-sandbox`: a workspace for each conversation with Ti, where it writes files and runs code in a sandbox container. It drives your machine's Docker through its socket, which is root on that machine, so it needs `acknowledge: docker-socket`; run it only on your own machine. Internet access from workspaces is off unless `network: allowlist` or `public`. With internet on, a tenant admin can also turn on **Web browsing** per agent: the workspace then runs a headless browser, a few hundred MiB more each (2 GiB limit), at most `tenant_browsers` (5) at once per organization. Sandboxes aren't Compose's own containers, so `down` leaves running ones: `docker rm -f $(docker ps -q --filter label=t10.sandbox/managed=true)` |
| `tools` | `ai-gateway-tools`: tenant connectors, tool policy and the tool audit |
| `external-agents` | Coding agents outside t10 as teammates that take tasks |

Every setting is in t10-deploy's [docs/modules.md](https://github.com/tactenai/t10-deploy/blob/main/docs/modules.md).

## Choose a model

Any endpoint that serves OpenAI-style `/chat/completions`, with streaming and tool calls, should work. `FAST_MODEL_ID` serves voice, which the light stack doesn't run, and `SMART_MODEL_ID` serves chat, so they can be the same model.

| Provider | `LLM_BASE_URL` | Tested |
| --- | --- | --- |
| Alibaba Cloud DashScope | `https://dashscope.aliyuncs.com/compatible-mode/v1` | Yes, with `qwen-flash` |
| OpenRouter | `https://openrouter.ai/api/v1` | Yes, on the full stack with `openai/gpt-4o-mini`, tool calls included |
| OpenAI | `https://api.openai.com/v1` | Yes, on both stacks with the defaults, `gpt-4o-mini` and `gpt-4o`, tool calls included |
| A local server such as Ollama | `http://host.docker.internal:11434/v1` | No. Set `LLM_API_KEY` to any value |

To use Claude on the light stack, through Anthropic or a service that speaks its Messages API, set:

```sh
LLM_API=anthropic-messages
LLM_BASE_URL=https://api.anthropic.com/v1
LLM_API_KEY=sk-ant-...
FAST_MODEL_ID=claude-haiku-5-5
SMART_MODEL_ID=claude-haiku-5-5
```

OpenRouter names models with a vendor prefix, so set both names with it:

```sh
LLM_BASE_URL=https://openrouter.ai/api/v1
LLM_API_KEY=sk-or-v1-...
FAST_MODEL_NAME=openai/gpt-4o-mini      # compose.all.yml
SMART_MODEL_NAME=openai/gpt-4o-mini
FAST_MODEL_ID=openai/gpt-4o-mini        # compose.yml
SMART_MODEL_ID=openai/gpt-4o-mini
```

OpenRouter holds back credit for the longest reply a request could get, so a low balance answers `402` ("maximum cost exceeds your available credits") for a dearer model even when a cheap one still works.

Multi-step requests depend on the model. A weak model may skip a step or stop to ask first: `gpt-4o-mini` often asks to confirm before it creates a task.

To have Claude answer chat on the full stack, through Anthropic or a service that speaks its Messages API, set these in `.env`. `LLM_BASE_URL` and `LLM_API_KEY` still serve the fast model.

```sh
SMART_PROVIDER=vendor-anthropic
SMART_MODEL_NAME=claude-sonnet-5-5
VENDOR_ANTHROPIC_BASE_URL=https://api.anthropic.com/v1
VENDOR_ANTHROPIC_API_KEY=sk-ant-...
```

There's no spending limit in this stack, so set one at your provider.

## Voice (full stack)

`compose.all.yml` has two kinds of voice, which take speech from different places:

| | Voice message (the microphone in the composer) | Live call (the **Call** button) |
| --- | --- | --- |
| Path | `workbench` → `ai-gateway-agent` → `ai-gateway-llm` → DashScope | `workbench` → LiveKit → the voice worker, `t10-livekit-agent` |
| Speech to text | DashScope realtime, with words shown as they're heard | `STT_PROVIDER`: `openai` (the default) or `qwen` |
| Text to speech | None: the reply is text | `TTS_PROVIDER`: `openai` (the default) or `qwen` |
| Key | `DASHSCOPE_API_KEY` | `OPENAI_SPEECH_API_KEY`, or `LLM_API_KEY` without it, for `openai`. `DASHSCOPE_API_KEY` for `qwen` |

Voice messages need `DASHSCOPE_API_KEY` whichever model provider you use. Live calls can use any of these, set in `.env`:

| Live-call speech | `.env` | Tested |
| --- | --- | --- |
| OpenAI | Nothing when `LLM_API_KEY` is an OpenAI key. Otherwise `OPENAI_SPEECH_API_KEY=sk-...` | Yes, with live captions, using the defaults `gpt-4o-mini-transcribe` and `gpt-4o-mini-tts` |
| DashScope | `STT_PROVIDER=qwen`, `TTS_PROVIDER=qwen`, `QWEN_TTS_VOICE=Cherry` | Yes, with live captions |
| OpenRouter | See below | Yes. No live captions, so the text shows once you stop speaking |

With OpenAI, a reply started 1.5 to 2 seconds after the caller stopped speaking: under a second each to hear, for the model and for the first audio. For live captions the worker sends speech in pieces of 1.5 to 4 seconds, so a word that spans two pieces can be misheard: "Renew the Acme contract" once became "Renew the ACT-ME contract".

```sh
# Live calls through OpenRouter: Whisper hears, Kokoro speaks
STT_PROVIDER=openai
TTS_PROVIDER=openai
OPENAI_SPEECH_BASE_URL=https://openrouter.ai/api/v1
OPENAI_STT_MODEL=openai/whisper-1
OPENAI_TTS_MODEL=hexgrad/kokoro-82m
QWEN_TTS_VOICE=af_alloy    # a Kokoro voice; OpenAI's alloy isn't one
TTS_TIMEOUT_MS=20000       # a sentence sometimes takes 8 seconds, past the default
```

With OpenRouter, a reply started about 4 seconds after the caller stopped speaking: about 2 seconds to hear, 1 for the model and 1 for the first audio. OpenRouter's speech API is batch only, so the worker can't show text while you're still speaking, but it hears each utterance whole.

A key set in the wrong place doesn't fail at start: the call connects, then the worker logs `401` for every utterance. Check with `docker compose -f compose.all.yml logs t10-livekit-agent`.

## Language and time zone

To give everyone one language, set `T10_LANGUAGES=zh-Hans` in `.env` (comma-separate several, the default first). Unset, people choose English or Simplified Chinese on their account page, and every app follows it.

The agents are told the date and time before each answer, so "due tomorrow" works. They use `Asia/Shanghai` unless you set your business's time zone, such as `T10_TIME_ZONE=America/New_York`, in `.env`.

## Partner sign-in

Another app that already signs people in, such as your own portal, can hand them to t10 without a second password. Set `T10_PARTNERS=on` in `.env` to turn it on; a tenant admin then registers the partner. To try it with no partner of your own, also set `T10_FAKE_OIDC=on`: it serves a fake OIDC provider at `http://localhost:28081/dev/fake-oidc` that signs in whoever `login_hint` names. Registering a partner needs the admin's own second factor from the last 15 minutes, so enroll one on the account page first. auth-server's `docs/guides/partner-setup.md` has the steps, and `docs/guides/partner-api.md` is for the partner's developers.

## An environment host, optional

A workflow stage can name an environment class, such as `linux-build` or `macos-xcode`, and a work item at that stage then gets an environment of that class, kept for the item across its stages, where Ti's workspace tools and teammates hosted by t10 work. Environments run on environment hosts: a physical Mac, or a Linux machine with Docker. `compose.env-host.yml` runs a Linux one on this machine, beside a stack `./t10 up` started with `sandbox` on. Nothing runs it unless you do:

```sh
openssl rand -hex 32 > env-host.key
printf %s "$(cat env-host.key)" | shasum -a 256 | cut -c1-64   # goes in site_keys, as local-host:<hash>
# in t10.yaml, under sandbox: site_keys, environment_hosts: local-host and environment_classes (see t10.example.yaml)
./t10 up
T10_ENV_HOST_KEY=$(cat env-host.key) T10_NETWORK=my-t10_default docker compose -f compose.env-host.yml up -d
```

`T10_NETWORK` is the stack's network, `<name in t10.yaml>_default`. Set `SANDBOX_SITE_IMAGE` to the `t10-sandbox` image your release pins. A teammate hosted by t10 can't run on a stack at `127.0.0.1`, since its runner reaches t10 at a public address; a Mac host and the rest are in [t10-deploy's `docs/environment-hosts.md`](https://github.com/tactenai/t10-deploy/blob/main/docs/environment-hosts.md).
