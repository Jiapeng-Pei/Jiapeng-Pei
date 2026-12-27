### 👋 Hi, I'm Jasper (Jiapeng Pei)

I'm a software engineer at Microsoft, where I build AI agents inside Microsoft Teams. My main work is on two of them, introduced in [Microsoft's launch post](https://www.microsoft.com/en-us/copilot/blog/2025/09/18/microsoft-365-copilot-enabling-human-agent-teams/):

- **Facilitator** ([demo](https://www.youtube.com/watch?v=biWymgItJ_I&t=394s)): an AI agent for Teams meetings that prepares agendas, takes notes in real time, keeps discussions on track, and turns decisions into follow-up tasks
- **Channel Agent** ([demo](https://www.youtube.com/watch?v=biWymgItJ_I&t=287s)): an AI teammate for each Teams channel that draws on its conversations and meetings to answer questions, summarize threads, and draft status reports

I work across the full agent development lifecycle:

- **Orchestration:** multi-agent delegation, reusable skills and scheduled workflows
- **Evaluation:** LLM-as-Judge scoring of tool selection, parameters and execution quality
- **Responsible AI:** tenant-specific policies and rules for multi-tenant agents, sensitivity-label propagation and privacy protection
- **Backend and reliability:** distributed services on Azure, authorization, failure recovery, monitoring and staged rollout
- **Product:** turning Teams and Power Automate capabilities into skills people can use in natural language

### ⚡ Open-source LLM inference

Outside of work, I contribute to [vLLM](https://github.com/vllm-project/vllm).

**What I'm working on now:** [load-aware routing in vLLM Router](https://github.com/vllm-project/router/pull/796) (![PR status](https://img.shields.io/github/pulls/detail/state/vllm-project/router/796?label=)). When several routers or clients share the same workers, a router that counts only its own requests can pick a worker that is already overloaded. This opt-in feature reads each worker's real queue from vLLM's scheduler metrics instead.

| Traffic the router can't see | Requests that had to queue | P95 time to first token |
|---|---|---|
| Always on one worker | 39% → **0%** | 3.5 s → **45 ms** |
| Switches workers every 11 s | 40% → **20%** | 2.8 s → **2.0–2.4 s** |

Projects I'm working on:

[![vLLM](profile/vllm-project-vllm.svg)](https://github.com/vllm-project/vllm)


[![vLLM Router](profile/vllm-project-router.svg)](https://github.com/vllm-project/router)


[![Dynamo](profile/ai-dynamo-dynamo.svg)](https://github.com/ai-dynamo/dynamo)


[![NVCF](profile/dsx-ai-factory-nvcf.svg)](https://github.com/dsx-ai-factory/nvcf)

### 🛠 My own project

[![LLMSensitiveDataGoverance](profile/jiapeng-pei-llmsensitivedatagoverance.svg)](https://github.com/Jiapeng-Pei/LLMSensitiveDataGoverance)

An offline-first .NET reference implementation for governing sensitive data before and after LLM generation: detection, authorization, redaction, label inheritance and audit metadata.

### 🌱 Beyond code

Value investing, strength training, and reading. 

Warren Buffett and Charlie Munger are my teachers from afar: they taught me the wisdom of time, patience, rationality and integrity.
