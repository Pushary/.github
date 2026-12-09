# Your AI agent asks. The right person answers, from their phone.

Pushary sends your AI agents' approvals and questions to your phone, Mac or dashboard, and the answer goes back to the session.

[Try an approval in your browser](https://pushary.com/try?utm_source=github&utm_medium=org-profile&utm_campaign=agent&utm_content=first-approval). Pick Approve or Deny on the demo phone and see the answer reach the agent. You can try it without an account.

## Answer ChatGPT or Claude from your phone

Add [Pushary to ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6abc2ebca100819198c8619e9a697ee3) or [connect Pushary to Claude](https://claude.ai/directory/pushary). Sign in with the Pushary account you paired with your phone. In a new chat, try this:

> Ask me on my phone whether I want the short version. Wait for my answer, then tell me what I chose.

Answer the notification and check that your choice comes back in the same chat. If you miss a question, Pushary can call while it’s still open when calls are enabled and your calling rules allow it. For pairing and tool permissions, see the [ChatGPT setup guide](https://pushary.com/docs/agents/guides/chatgpt?utm_source=github&utm_medium=org-profile&utm_campaign=agent&utm_content=chatgpt-setup) or the [Claude setup guide](https://pushary.com/docs/agents/guides/claude-desktop?utm_source=github&utm_medium=org-profile&utm_campaign=agent&utm_content=claude-setup).

## Connect a coding agent

For your own coding agent, [start an Agent trial](https://pushary.com/sign-up?from=agent&plan=agent&utm_source=github&utm_medium=org-profile&utm_campaign=agent&utm_content=personal-setup) or use your existing Pushary account. Run this on the computer where your agent runs.

```bash
npx -y pushary@latest setup
```

One command connects Claude Code, Codex, Cursor, Gemini CLI, [OpenCode](https://pushary.com/opencode-notifications?utm_source=github&utm_medium=org-profile&utm_campaign=opencode-skill&utm_content=setup), Hermes and more. Start with the [skill and agent integrations](https://github.com/Pushary/pushary-skill), or the [Cursor plugin](https://github.com/Pushary/cursor-plugin), [VS Code plugin](https://github.com/Pushary/vscode-plugin), [Claude plugin source](https://github.com/Pushary/claude-plugin) or [Claude Cowork plugin](https://github.com/Pushary/cowork-plugin). Hermes users can install the [Pushary plugin](https://github.com/Pushary/hermes-plugin-pushary). Choose one Pushary installation per app. The plugin source is MIT-licensed; phone delivery needs a [hosted Pushary plan](#plans).

## Plans

Each plan starts with a 3-day trial for new customers. During the trial, Agent, Agent Pro and Team include 5 call minutes.

| Plan | Price | Who it is for |
| --- | --- | --- |
| [Agent](https://pushary.com/pricing?utm_source=github&utm_medium=org-profile&utm_campaign=agent&utm_content=plans) | $9.99 a month | One person and every AI agent they run. Approve, deny or answer from your phone or Mac. 10 call minutes a month. |
| [Agent Pro](https://pushary.com/pricing?utm_source=github&utm_medium=org-profile&utm_campaign=agent-pro&utm_content=plans) | $19.99 a month | Everything in Agent, plus unlimited notifications, budgets and priority support. 20 call minutes a month. |
| [Team](https://pushary.com/teams?utm_source=github&utm_medium=org-profile&utm_campaign=team&utm_content=plans) | $59 a month for 5 people, $12 for each extra person | A shared record of what your team's agents asked and who answered, with export. 60 call minutes a month. |
| [Partner](https://pushary.com/partners?utm_source=github&utm_medium=org-profile&utm_campaign=partner&utm_content=plans) | From $99 a month | Companies that ship an AI agent to their own users. Your users approve what it does from their phone. |

Missed the push? On Agent, Agent Pro and Team, Pushary can call you, by default a minute or two after the push, and read the request. Calls cover Claude Code, Codex, Gemini CLI, Hermes and the other agents listed on the calls page, not yet Cursor, VS Code, OpenCode or OpenClaw. You approve it, say no or tell the agent what to do. Calls need a confirmed phone number and work in English, German, French and Dutch. [How phone calls work](https://pushary.com/docs/agents/phone-calls?utm_source=github&utm_medium=org-profile&utm_campaign=calls&utm_content=plans).

## Pushary for Teams

Each person's agents ask that person. An owner can send a chosen step, such as `git push` to the `infra` repository, to a lead or a role instead, with one routing rule that covers Claude Code, Codex, Cursor and Gemini CLI. The team gets one record of whose agent asked and who answered. [See how it works](https://pushary.com/teams?utm_source=github&utm_medium=org-profile&utm_campaign=team&utm_content=teams).

## Build customer approvals into your own product

The framework adapters are MIT-licensed. Real phone delivery uses the hosted Pushary Partner service. Your customer installs the app; they do not need a Pushary account or paid plan.

| Your framework | Start here |
| --- | --- |
| Mastra | [Agent approvals, questions and persisted resume](https://github.com/Pushary/pushary-mastra) |
| Vercel AI SDK | [Question tools and enforced tool approvals](https://github.com/Pushary/pushary-ai-sdk) |
| LangGraph / LangChain | [Checkpointed reviews in TypeScript and Python](https://github.com/Pushary/pushary-langgraph) |
| OpenAI Agents SDK | [Questions and tool approval interruptions](https://github.com/Pushary/pushary-openai-agents) |
| Claude Agent SDK | [Phone approval hooks for agent tools](https://github.com/Pushary/pushary-claude-agent-sdk) |
| Eve | [Question tools and an installable extension](https://github.com/Pushary/pushary-eve) |
| Durable workflows | [Persist a decision and resume after review](https://github.com/Pushary/pushary-durable) |
| CrewAI | [Ask for a customer decision from a task](https://github.com/Pushary/pushary-crewai) |
| Pydantic AI | [Question tools and approval handling](https://github.com/Pushary/pushary-pydantic-ai) |
| Haystack | [Questions inside a pipeline](https://github.com/Pushary/pushary-haystack) |
| n8n | [Send updates and wait for an answer](https://github.com/Pushary/n8n-nodes-pushary) |

[Try the browser demo](https://pushary.com/try?utm_source=github&utm_medium=org-profile&utm_campaign=partner&utm_content=demo) · [Read the integration guide](https://pushary.com/docs/agents/adapters?utm_source=github&utm_medium=org-profile&utm_campaign=partner&utm_content=guide) · [Start Partner onboarding](https://pushary.com/sign-up?from=agent&plan=partner&utm_source=github&utm_medium=org-profile&utm_campaign=partner&utm_content=partner-start)

For Python examples, start with the [Python recipe hub](https://github.com/Pushary/pushary-python).

The browser demo uses temporary state and does not prove native push delivery. Repository examples explain how to run locally and connect a real test phone. Your application keeps ownership of authentication, execution, persistence and recovery.

## Help improve an integration

Open an issue or pull request in the relevant repository. Useful contributions include a small runnable example, a reproducible bug and clearer integration instructions. Read the [contribution guide](https://github.com/Pushary/.github/blob/main/CONTRIBUTING.md). Accepted patches are ported to the source packages and credited when shipped.

Pushary's public repositories contain integration and plugin source. The hosted service is not an open-source backend.
