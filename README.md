# AgentCore Managed Harness News Sample — The Pulse

A sample AgentCore managed harness project that runs a scheduled news digest agent ("The Pulse") on Amazon Bedrock AgentCore and posts the results to Telegram.

The agent is scheduled with EventBridge Scheduler, invoked via a Lambda trigger, and uses AgentCore Memory to retain context across runs. It's a realistic end-to-end example of building a recurring, long-running agent on AWS.

## What's in here

```
AgentCore-News-Sample/
├── agentcore/
│   ├── agentcore.json          # Project config (runtimes, memories, etc.)
│   ├── aws-targets.json        # AWS account + region to deploy into
│   ├── cdk/                    # CDK infrastructure (@aws/agentcore-cdk)
│   │   ├── bin/cdk.ts          # CDK entry — synthesizes both stacks
│   │   ├── lib/cdk-stack.ts    # AgentCore stack (agent, memory, roles)
│   │   ├── lib/scheduler-stack.ts  # Scheduler + Lambda trigger
│   │   └── lambda/pulse-trigger/   # Lambda that invokes the harness
│   └── .llm-context/           # Type definitions for AI coding assistants
└── app/thepulse/
    ├── harness.json            # Agent harness config (memory, tools, model)
    └── system-prompt.md        # Agent system prompt
```

## Prerequisites

- **Node.js** 20.x or later
- **AWS credentials** configured (`aws configure` or environment variables)
- **AgentCore CLI** — [install instructions](https://github.com/aws/agentcore-cli)
- **A Telegram bot token** stored in AWS Secrets Manager (instructions below)

## Setup

### 1. Update your deployment target

Edit `agentcore/aws-targets.json` and replace `YOUR_AWS_ACCOUNT_ID` with your AWS account ID.

```json
[
  {
    "name": "default",
    "description": "Default target (us-west-2)",
    "account": "123456789012",
    "region": "us-west-2"
  }
]
```

### 2. Create a Telegram bot secret

Create a bot via [@BotFather](https://t.me/botfather) on Telegram and note the bot token. Then store it in AWS Secrets Manager:

```bash
aws secretsmanager create-secret \
  --name thepulse/telegram \
  --secret-string '{"botToken":"<YOUR_BOT_TOKEN>","chatId":"<YOUR_CHAT_ID>"}' \
  --region us-west-2
```

Note the returned `ARN` — you'll need it in step 4.

### 3. Deploy the agent

```bash
agentcore deploy
```

This creates the AgentCore harness, memory, and IAM roles. On the first deploy, the scheduler stack is skipped because the harness ARN and runtime ARN aren't known yet.

### 4. Deploy the scheduler

After the harness is deployed, set the Telegram secret ARN and re-run the deploy:

```bash
export TELEGRAM_SECRET_ARN="arn:aws:secretsmanager:us-west-2:123456789012:secret:thepulse/telegram-XXXXXX"
agentcore deploy
```

The scheduler stack will now synthesize and deploy. The Lambda trigger gets least-privilege IAM permissions scoped to the exact harness ARN and its backing runtime ARN (both read from `deployed-state.json` — no wildcards). The scheduler invokes the trigger on its configured cadence, and the trigger calls the harness.

### Optional: custom session ID

By default the scheduler uses a fixed session ID so memory persists across runs. Override it with:

```bash
export PULSE_SESSION_ID="thepulse-my-custom-session-id-0000"
```

## Running locally

```bash
agentcore dev        # Run the agent locally with hot reload
agentcore invoke     # Invoke the deployed harness
agentcore logs       # Tail CloudWatch logs
agentcore traces     # View OTel traces
```

## Tearing down

```bash
cd agentcore/cdk
npx cdk destroy --all
```

Then manually delete the Secrets Manager secret and the AgentCore memory if you're done with the sample.

## Documentation

- [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/)
- [AgentCore CLI](https://github.com/aws/agentcore-cli)
- [AgentCore CDK Constructs](https://github.com/aws/agentcore-l3-cdk-constructs)
