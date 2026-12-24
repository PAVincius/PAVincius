# Vinicius Prates Araújo

**Senior AI Engineer** in Goiânia, Brazil. I build the platforms AI agents run on: what they can know, what they can do, and how we find out when they are wrong.

[LinkedIn](https://www.linkedin.com/in/vinicius-prates-araujo) · [Nebuloz](https://nebuloz.ai)

## What I have built

**MaCall**, Tech Lead and AI Engineer (contact center software)

- LLM voice agents in two architectures, both tested over real phone calls: a cascade (speech-to-text, LLM, text-to-speech) and speech-to-speech with Gemini Live.
- LLM evaluation with golden datasets, LLM judges, regression suites and red teaming, traced in Langfuse.
- An MCP server built to connect the voice agent to the customer's CRM.
- RAG over service knowledge bases, with Qdrant and Redis.

**Azos**, Senior MLOps Engineer (life insurance)

- A document platform that grounds LLM agents in approved content: owner approval, versioning, Vertex AI Search indexing, and retrieval scoped to each agent and business area.
- An MCP server with OAuth that brings that content into Cursor and Claude Code.
- An internal hub to discover, access and monitor AI agents and MCP servers, with role-based access.
- LLM observability: Langfuse on GCP with Terraform, plus a service that ingests conversations and evaluation scores.

**On my own**

- [Nebuloz](https://nebuloz.ai): my company, building software for AI readiness and adoption.
- [HIC OS](https://github.com/PAVincius/hic-os): an open source focus dashboard for macOS, in TypeScript and Python.
- Iris: a RAG assistant for Brazil's insurance contract law (Lei 15.040/2024), running on local models.

## How I build production AI

Each principle links to the public engineering write-ups I measure my own work against.

- **Context is a budget.** I keep the prompt prefix stable so it can be cached, and I add a tool only when the agent needs it. See [Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) and [Dropbox](https://dropbox.tech/machine-learning/how-dash-uses-context-engineering-for-smarter-ai).
- **Retrieval is about access and cost, not only relevance.** Each agent searches only what it is allowed to see, and unchanged text is not embedded twice. See [Notion](https://www.notion.com/blog/two-years-of-vector-search-at-notion).
- **Evals decide, not opinions.** I test prompt and model changes against a golden dataset and an LLM judge. See [GitHub](https://github.blog/ai-and-ml/generative-ai/how-we-evaluate-models-for-github-copilot/) and [Uber](https://www.uber.com/en-US/blog/query-gpt/).
- **Hard limits live in code, not in the prompt.** Answers are checked against their source, actions run only on validated data, and risky cases go to a person. See [DoorDash](https://careersatdoordash.com/blog/large-language-modules-based-dasher-support-automation/) and [Meta](https://ai.meta.com/blog/practical-ai-agent-security/).
- **One agent decides.** I add others for specialized or independent work, and keep the decisions in one place. See [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system) and [Cognition](https://cognition.com/blog/dont-build-multi-agents), including its [2026 follow-up](https://cognition.com/blog/multi-agents-working).
- **Coding agents need a harness.** I use Claude Code daily, with written repository rules, tests and human review around it. See [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents), [Airbnb](https://airbnb.tech/?p=366) and [OpenAI](https://openai.com/index/harness-engineering/).

## Stack

- **AI:** LLM agents, RAG, MCP, Vertex AI, Langfuse, Qdrant, LangGraph, Agno, CrewAI
- **Backend and infrastructure:** Python, FastAPI, PostgreSQL, Redis, Docker, Terraform, GCP
- **Front end:** TypeScript, React, Next.js, Turborepo

I am also finishing a Software Engineering degree at UFG.
