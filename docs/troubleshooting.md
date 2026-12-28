---
title: Troubleshooting and checks
audience: operator
kind: guide
status: current
summary: "What common symptoms mean, how to check a stack without a model key, and how to build the services from your own checkouts."
---

# Troubleshooting and checks

Run every command here from the repository root. With the full stack, add `-f compose.all.yml` to each `docker compose` command.

## Symptoms

| Symptom | Cause |
| --- | --- |
| The `seed` service has exited | Expected: it creates the sample tenant and administrator, then stops |
| `copy .env.example to .env and set it` | `.env` is missing, or a value in it is empty |
| Sign-in fails with a redirect error | Open `http://127.0.0.1:28083`, not `localhost` |
| `port is already allocated` | Something else holds one of the ports. For `check.sh`, stop your own stack first |
| The reply never arrives | Check `docker compose logs agent-pi` for an error from your provider |
| The agent says it did something, but no row appears | The model didn't call a tool. Try a stronger model |
| `402` from OpenRouter | Too little credit for the model's longest reply. Add credit or use a cheaper model |
| A voice message fails at once, and the workbench logs `404` for `/api/agents/…/voice` | The workbench's `AGENT_URLS` names a harness. In `compose.all.yml` every entry must be `ai-gateway-agent` |
| A voice message fails, though the workbench logs `200` for `/api/agents/…/voice` | `DASHSCOPE_API_KEY` is missing from `.env`, or its account can't pay for speech |
| A call connects, but the agent can't hear you or stays silent | The voice worker's speech key is wrong: `logs t10-livekit-agent` shows `401`. See [Voice](configure.md#voice-full-stack) |
| A live-call reply skips a sentence, with `tts failed … context deadline exceeded` | The speech provider is slow. Raise `TTS_TIMEOUT_MS` |

## Check it without a model key

`check.sh` starts a separate copy with a scripted model, sends one turn and one tool call, checks that no identity header reached the model, and removes that copy. `./check.sh scripted/t10.gateway.yaml` does the same for any config, rendered with `./t10`, through `ai-gateway-agent`. `DEV=1 ./check.sh` builds the light stack from sibling checkouts instead. Stop your own stack first if it is running, because both use the same ports:

```sh
docker compose stop
./check.sh
docker compose up -d
```

## Working on the services

To build from your own checkouts, put them beside this folder, using the repo names as folder names:

```sh
docker compose -f compose.yml -f compose.dev.yml up -d --build --wait
```
