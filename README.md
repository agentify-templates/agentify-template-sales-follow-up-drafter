# agentify-template-sales-follow-up-drafter

**Sales follow-up drafter.** Each rep pastes call notes and gets a draft, so the habit spreads across the sales team.

| | |
| --- | --- |
| Framework | eve (descriptor `eve`) |
| Channels | Website chat |
| Runs on | Amazon Bedrock AgentCore, in your own AWS account |
| Suggested model | Claude Haiku 4.5 on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) |

Create it from https://agentify.fyi/templates/sales-follow-up-drafter

## What you will be asked

When you create the project, Agentify asks for:

- Company name
- Offer summary
- Rep signature

Agentify writes your answers into the agent's system prompt. The prompt is not
in this repository: `prompts/system.md` is a generic placeholder.

## Suggested model

Claude Haiku 4.5 on Amazon Bedrock on Amazon Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`), through Agentify's reserved
`bedrock-default` binding. Pick another model in Agentify; the code does not change.

## Deploy with Agentify

1. Open https://agentify.fyi/templates/sales-follow-up-drafter and sign in.
2. Click **Use this template** and answer the questions above. Agentify makes your
   own copy of this repository and creates the project with the prompt filled in.
3. Deploy. Later pushes to `main` deploy again.

## No keys or secrets

This repository holds no keys, tokens, account ids or secrets, and no `.env`
file. Add credentials in Agentify; they stay in its secret store and reach the
agent as environment variables. The `no-secrets` workflow runs gitleaks on
every push and pull request and fails if anything looks like a key.

## How the agent works

An eve agent scaffolded by Agentify, deployed to Amazon Bedrock AgentCore.

### Layout

- `agent/instructions.md` and `agent/instructions/manifest.ts`: the base
  instructions, then the prompts you write in Agentify, read from
  `agentify.yaml` at the start of each session.
- `agent/agent.ts`: the model: the Bedrock model your Model_Binding names.
- `agent/channels/agentcore.ts`: AgentCore's `/invocations` and `/ping`.
- `agent/sandbox.ts`: the just-bash sandbox.
- `agent/tools/`: add tools here; each file is one tool.

### Models

Bedrock only. The agent signs with its execution role, so no API key is stored
anywhere. The role is granted exactly the bound model.

### Sessions

One AgentCore runtime session is one eve session. eve keeps session state on
the container's disk, so a conversation lasts as long as AgentCore keeps the
session on this container. Nothing persists across containers.

### Sandbox

just-bash: a shell over a virtual filesystem, with no native processes and no
network isolation. There is no python, git, or npm inside it.

### Building and deploying

Agentify builds the container image for this agent from its own container
definition, so this repository has no Dockerfile. A Dockerfile added here is
replaced at build time. Push to the tracked branch to deploy.
