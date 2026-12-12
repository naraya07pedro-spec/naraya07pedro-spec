# Evan Naraya

**Full-Stack Engineer · Web applications, backend systems & AI integrations**

I build web applications and the APIs, data systems and automation behind them, with a focus on reliable workflows, clear interfaces and recoverable failure paths. Open to remote full-time roles and contracts.

[Portfolio](https://evannaraya.com/) · [CV](https://evannaraya.com/cv/) · [LinkedIn](https://www.linkedin.com/in/evannaraya) · [Email](mailto:evannarayahp@gmail.com)

## Start with the evidence for your role

| If you're hiring for | Start here | What you can verify |
| --- | --- | --- |
| Full-stack / frontend | [FieldSync browser walkthrough](https://github.com/naraya07pedro-spec/fieldsync/blob/5a3e685e2c9af4fd8cb2bc5cc8c9b228f0251ac1/docs/demo.md) | An offline edit survives reload; a conflict is visible when the browser reconnects. |
| Backend / applied AI | [Reproduce the Agent Runtime worker-crash scenario](ENGINEERING-EVIDENCE.md#reproduce-one-worker-crash-scenario) · [Test source](https://github.com/naraya07pedro-spec/agent-runtime-python/blob/976d2d8f39133fb6f2c1f5bbe194d0222014eb00/tests/failure_injection/test_process_death.py) | A worker can die after an external action succeeds; recovery must not repeat the action. |
| API integration / automation | [Production Integration Reference reliability review](https://github.com/naraya07pedro-spec/production-integration-reference/blob/e7f7bf68b24beb675557c04e09f7064d411f5dae/docs/RELIABILITY-REVIEW.md) | A signed webhook reserves an event before side effects and treats ambiguous outcomes separately. |

The links point to fixed revisions of synthetic demos or tests, not client production systems.

## Selected engineering projects

Public, runnable engineering references with synthetic data, documented architecture and reproducible review paths.

### Full-stack & backend systems

- **[FieldSync](https://github.com/naraya07pedro-spec/fieldsync)** · TypeScript, Next.js, Fastify, PostgreSQL  
  Offline-first collaboration with IndexedDB queues, durable mutation receipts and explicit conflict resolution. [Browser walkthrough](https://github.com/naraya07pedro-spec/fieldsync/blob/5a3e685e2c9af4fd8cb2bc5cc8c9b228f0251ac1/docs/demo.md)
- **[LedgerCore](https://github.com/naraya07pedro-spec/ledgercore)** · Go, PostgreSQL, Next.js  
  Synthetic double-entry ledger with immutable journals, concurrent posting, reversals and reconciliation. [Verification evidence](https://github.com/naraya07pedro-spec/ledgercore/blob/a2ed72a6709892760ed4aaaaf501e9bca2941580/docs/evidence.md) · [Benchmarks](https://github.com/naraya07pedro-spec/ledgercore/blob/a2ed72a6709892760ed4aaaaf501e9bca2941580/docs/benchmark.md)

### AI application engineering

- **[AgentProof](https://github.com/naraya07pedro-spec/agentproof)** · Python, FastAPI, PostgreSQL, Next.js  
  Versioned agent evaluations, policy-gated tool calls, regression checks and a dashboard for comparing stored runs. [Evidence](https://github.com/naraya07pedro-spec/agentproof/blob/8810c52259819d2c6790fa451a7607f93a29653a/docs/evidence.md) (scripted benchmarks; live providers unverified).
- **[Bounded Agent Runtime](https://github.com/naraya07pedro-spec/agent-runtime-python)** · Python, FastAPI, PostgreSQL  
  Durable agent execution, tenant authorization, human approval and recovery of uncertain external effects. [Architecture](https://github.com/naraya07pedro-spec/agent-runtime-python/blob/976d2d8f39133fb6f2c1f5bbe194d0222014eb00/docs/architecture.md)

### Integrations & automation

- **[Production Integration Reference](https://github.com/naraya07pedro-spec/production-integration-reference)** · TypeScript, PostgreSQL  
  Signed webhooks, atomic deduplication, bounded retries and persisted outcomes. [Reliability review](https://github.com/naraya07pedro-spec/production-integration-reference/blob/e7f7bf68b24beb675557c04e09f7064d411f5dae/docs/RELIABILITY-REVIEW.md)
- **[Speed-to-Lead Engine](https://github.com/naraya07pedro-spec/speed-to-lead-engine)** · Python, FastAPI, SQLite  
  Lead intake, triage, follow-up escalation and response-time reporting; offline demo with optional Twilio and HubSpot adapters. [Architecture](https://github.com/naraya07pedro-spec/speed-to-lead-engine/blob/4fa9bb1931a2e169dae5f884468231ce81902c38/docs/architecture.md)

**[Engineering evidence index](ENGINEERING-EVIDENCE.md)** · CI links, checked revisions, failure-path evidence and limitations.

Also: [Full-Stack AI Operations Console](https://github.com/naraya07pedro-spec/fullstack-ai-operations-console) (workflow approvals and execution history) · [RepoPilot AI](https://github.com/naraya07pedro-spec/repopilot-ai) (experimental review-first coding workflow).

## Professional work

Freelance Full-Stack Engineer since July 2026, self-taught for 4 years before that, building client websites, web applications and business automation. Selected public websites: [Geget Gigit](https://gegetgigit.com), [Prestige Autodetailing](https://prestigeautodetailing.id), [DaddySuperClean](https://daddysuperclean.com), [Rerotian Solo](https://rerotiansolo.netlify.app). Personal project: [WellnessHubID](https://github.com/naraya07pedro-spec/wellnesshubid).

[Client work and evidence scope](CLIENT-WORK.md) describes the PT Geget Gigit and EZUmrah engagements separately from public reference implementations.

## Technical focus

**Frontend:** React, Next.js, TypeScript, JavaScript, responsive web development.  
**Backend & data:** Python, FastAPI, Node.js, Fastify, PostgreSQL, REST APIs, webhooks.  
**Integration & delivery:** n8n, Docker, GitHub Actions, pytest, Playwright.  
**Additional project language:** Go (LedgerCore).
