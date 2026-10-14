# AI and ML Solution Architecture

> AI architecture is ordinary architecture with three extra constraints: non-deterministic outputs, token-metered cost, and a safety surface that attackers can reach through plain language.

Generative AI applications are distributed systems whose core component returns different results for the same input, so correctness must be measured rather than asserted. This module covers the Azure AI platform layers, a reference RAG architecture, agentic patterns and their limits, model deployment and capacity strategy, AI landing zone security, MLOps and GenAIOps lifecycles, evaluation and observability, token economics, and responsible AI obligations including EU AI Act readiness.

## Learning objectives
- Map the Azure AI platform layers and choose between Foundry Models, Azure AI Search, and Azure Machine Learning for a given requirement.
- Design a RAG application end to end, including ingestion, chunking, hybrid retrieval, re-ranking, grounding and evaluation.
- Decide when agentic patterns add value and when a deterministic workflow is the correct answer.
- Choose model deployments and capacity models with defined fallback behaviour and quota planning.
- Secure an AI workload with private networking, keyless identity, content filtering and defences against prompt injection and data exfiltration.
- Manage AI cost and quality with evaluation metrics, tracing, token accounting, caching and model routing.

## Prerequisites
- [Architecture Design Methodology and the Well-Architected Framework](./02-architecture-design-methodology-and-well-architected.md) for requirements and trade-off discipline.
- [Multi-Region and Global Scale Architecture](./03-multi-region-and-global-scale-architecture.md) if inference must be served from more than one region.
- [Enterprise Landing Zones and Governance at Scale](./01-enterprise-landing-zones-and-governance-at-scale.md) for private networking and policy baselines.
- Working knowledge of HTTP APIs, vector search concepts and identity-based authentication.

## The Azure AI platform layers
```mermaid
flowchart TD
    subgraph EXP["Experience"]
        APP["Chat, copilot and batch experiences"]
    end
    subgraph ORCH["Orchestration and agents"]
        FOUNDRY["Azure AI Foundry<br/>projects, agents, evaluations, tracing"]
        APIM["API Management AI gateway<br/>quota, routing, caching, safety"]
    end
    subgraph MODEL["Models and inference"]
        AOAI["Foundry Models<br/>including Azure OpenAI deployments"]
        AML["Azure Machine Learning<br/>training, registries, managed endpoints"]
    end
    subgraph DATA["Grounding and data"]
        SEARCH["Azure AI Search<br/>hybrid and vector retrieval"]
        STORE["Storage, databases and Fabric"]
        DOC["Document Intelligence<br/>Speech and Language"]
    end
    subgraph SAFE["Safety and governance"]
        CS["Azure AI Content Safety"]
        PURV["Microsoft Purview and Defender for Cloud"]
    end
    APP --> FOUNDRY
    APP --> APIM
    FOUNDRY --> AOAI
    FOUNDRY --> AML
    FOUNDRY --> SEARCH
    SEARCH --> STORE
    FOUNDRY --> DOC
    APIM --> CS
    FOUNDRY --> CS
    SAFE --> GOV["Policy, audit and data residency"]
```

| Layer | Choose it when | Watch for |
| --- | --- | --- |
| Foundry Models including Azure OpenAI | You need frontier reasoning, generation or embedding through managed endpoints | Model version retirement, quota per region and per subscription, regional model availability |
| Azure Machine Learning | You train or fine-tune your own models, or need registries and managed online endpoints | Cluster cost, image and dependency management, longer delivery cycles |
| Azure AI Search | Retrieval over your own content with hybrid and semantic ranking | Index sizing, chunk quality, freshness of the index versus the source |
| Document Intelligence, Speech, Language | Prebuilt extraction, speech and text analytics | Document variety, per-page metering, residency of processing region |
| Azure AI Content Safety | You must filter prompts and completions or detect groundedness risks | Categories and thresholds need tuning to avoid blocking legitimate use |

## RAG reference architecture
```mermaid
flowchart LR
    SRC["Source systems<br/>documents, tickets, wikis"] --> ING["Ingestion pipeline<br/>parse, clean, chunk"]
    ING --> EMB["Embedding model<br/>batched"]
    EMB --> IDX["Azure AI Search index<br/>vector, keyword and metadata fields"]
    USR["User"] --> ORCH["Orchestrator with prompt template"]
    ORCH --> RET["Hybrid retrieval<br/>keyword plus vector"]
    RET --> IDX
    IDX --> RERANK["Semantic ranking and re-rank"]
    RERANK --> LLM["Chat model with grounded context"]
    ORCH --> SAFE["Content Safety on prompt and response"]
    SAFE --> LLM
    LLM --> OUT["Answer with citations"]
    OUT --> EVAL["Evaluation and feedback capture"]
```

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant S as AI Search
    participant M as Chat model
    participant E as Evaluation store
    U->>O: Ask a question with conversation context
    O->>S: Hybrid query with filters and top-k
    S-->>O: Candidate chunks with scores and metadata
    O->>O: Re-rank and assemble grounded prompt
    O->>M: Send prompt with citations and token budget
    M-->>O: Answer and usage statistics
    O->>E: Log prompt, answer, citations, token usage
    O-->>U: Answer with source references
    E->>O: Offline evaluation surfaces groundedness gaps
```

Design rules for retrieval: chunk by document structure rather than fixed length, keep metadata for access control filters, store the source identifier for citation, refresh the index through the same pipeline that owns the source, and never rely on the model to enforce authorisation on retrieved content.

> [!IMPORTANT]
> Retrieval must be filtered by the caller's permissions at query time. A shared index without security trimming is a data leak with a friendly interface.

## Agentic patterns and when not to use them
```mermaid
flowchart TD
    START["Task to automate"] --> Q1{"Is the path deterministic and known?"}
    Q1 -->|yes| WF["Use a workflow or orchestration pipeline<br/>not an agent"]
    Q1 -->|no| Q2{"Does the task need external tools or data?"}
    Q2 -->|no| P1["Single model call with structured prompt"]
    Q2 -->|yes| Q3{"Can one agent hold the whole plan?"}
    Q3 -->|yes| P2["Single agent with tool calling<br/>bounded step budget"]
    Q3 -->|no| Q4{"Are the roles genuinely separable?"}
    Q4 -->|yes| P3["Multi-agent orchestration with explicit handoff contracts"]
    Q4 -->|no| P4["Single agent with a richer tool set and a planner"]
    P2 --> HITL["Human in the loop for irreversible actions"]
    P3 --> HITL
```

| Pattern | Use when | Failure mode to design against |
| --- | --- | --- |
| Single model call | Task is bounded and answer quality is measurable | Prompt drift after model version changes |
| Tool calling | The model needs live data or must act on a system | Tool authority too broad, unvalidated arguments, infinite loops |
| Multi-agent orchestration | Distinct skills with separable context and budget | Token explosion, unclear ownership, cascading errors |
| Human in the loop | Irreversible or high-impact actions | Approval fatigue, unclear escalation, no timeout policy |

Do not use agents when the workflow is deterministic, when latency or cost must be tightly bounded, when every step needs a compliance-grade audit trail, or when the tool set would need authority that the use case does not justify.

## Model choice, deployment and capacity
```mermaid
flowchart TD
    R0["Inference requirement"] --> R1{"Volume steady and predictable?"}
    R1 -->|yes| PTU["Provisioned throughput<br/>reserved capacity and predictable latency"]
    R1 -->|no| PAYG["Pay as you go<br/>elastic, shared capacity"]
    PTU --> Q1{"Spiky beyond the provisioned baseline?"}
    Q1 -->|yes| HYB["Provisioned baseline plus pay-as-you-go overflow"]
    Q1 -->|no| MON["Monitor utilization and re-commit periodically"]
    PAYG --> Q2{"Latency sensitive and interactive?"}
    Q2 -->|yes| ROUTE["Route small model first, escalate on low confidence"]
    Q2 -->|no| BATCH["Offline batch processing with higher latency tolerance"]
    ROUTE --> FALL["Fallback chain across deployments and regions"]
    BATCH --> FALL
```

| Decision | Option | Consequence |
| --- | --- | --- |
| Capacity model | Pay as you go | Simple and elastic, subject to shared capacity limits and variable latency |
| Capacity model | Provisioned throughput | Predictable latency and cost for steady load, requires utilisation management |
| Model tier | Small or mid model | Lower cost and latency, weaker reasoning; usually sufficient with good retrieval |
| Fallback | Secondary deployment or region | Resilience during quota exhaustion, needs identical prompt contracts and evaluation |

Quota is regional and per subscription, and it must be planned like vCPU: measure peak tokens per minute, request quota increases ahead of launches, and keep a documented fallback model so a single deployment is never the only path.

## AI landing zone and security
| Control area | Design | Reason |
| --- | --- | --- |
| Network isolation | Foundry and Azure OpenAI deployments with private endpoints, no public inference path, Azure AI Search behind private link | Removes the primary exfiltration and abuse path |
| Identity | Managed identity and keyless access for workloads; no API keys in configuration | Keys leak through logs, repositories and support bundles |
| Data access | Index-level security trimming using the caller's identity or a security filter | Prevents prompt-based access to content the user cannot read |
| Content safety | Prompt shields, content filters and custom categories tuned with false-positive measurement | Blocks harmful content while avoiding denial of legitimate use |
| Prompt injection defence | Treat retrieved content as untrusted input, constrain tools, validate tool arguments, isolate the model from raw command execution | Indirect injection through documents is the most realistic attack |
| Exfiltration control | Egress restrictions, allow-listed tools, no model-driven outbound browsing unless required | Prevents data being sent to attacker-controlled endpoints |
| Residency | Region-pinned deployments with matching storage and search regions | Keeps prompts, completions and indexes inside the jurisdiction |

> [!CAUTION]
> Never grant an agent credentials that outlive its task or exceed the least privilege required for its tools. Model-driven tool calling with broad standing permissions converts a prompt injection into an infrastructure compromise.

## MLOps and GenAIOps lifecycle
```mermaid
stateDiagram-v2
    [*] --> DataAndFeatures
    DataAndFeatures --> TrainOrFineTune: classical ML
    DataAndFeatures --> PromptAndRetrievalDesign: generative AI
    TrainOrFineTune --> Register: model registry
    PromptAndRetrievalDesign --> Evaluate: dataset and rubric
    Register --> Evaluate
    Evaluate --> Deploy: quality and safety gates passed
    Evaluate --> DataAndFeatures: gates failed
    Deploy --> Monitor
    Monitor --> DetectDrift: data or behaviour drift
    DetectDrift --> DataAndFeatures: retrain or redesign
    Monitor --> Rollback: regression in production
    Rollback --> Deploy
    Monitor --> [*]
```

Both lifecycles share gates, registries and monitoring; they differ in what is versioned. Classical ML versions data, features, code and model artefacts. Generative AI versions prompts, retrieval configuration, index schema, model version and evaluation datasets, because any of those can change behaviour without a code change.

## Evaluation and observability
- Measure groundedness, relevance, coherence, fluency and safety with evaluation datasets that include your hardest real cases, not synthetic ones.
- Run evaluations as a gate in the deployment pipeline and block promotion when a metric regresses beyond a defined tolerance.
- Trace every request end to end, capturing retrieval results, prompt, model version, token usage and latency, so quality defects can be attributed to retrieval or generation.
- Capture token accounting per feature and per tenant; it is the only way to attribute cost and detect prompt growth.
- Collect user feedback and mine low-rated interactions into the evaluation set, so quality improves as an engineering loop rather than a hope.
- Alert on safety filter hit rate, refusal rate and retrieval latency, which are the earliest signals of quality degradation.

## Cost management for AI
```mermaid
quadrantChart
    title AI cost levers by saving potential and effort
    x-axis "Low implementation effort" --> "High implementation effort"
    y-axis "Low saving potential" --> "High saving potential"
    quadrant-1 "Plan and fund"
    quadrant-2 "Do now"
    quadrant-3 "Do if trivial"
    quadrant-4 "Evaluate later"
    "Prompt and context trimming": [0.15, 0.75]
    "Response caching": [0.35, 0.60]
    "Small model routing": [0.45, 0.70]
    "Retrieval tuning": [0.55, 0.68]
    "Batch for offline work": [0.30, 0.45]
    "Distillation and fine tuning": [0.85, 0.55]
    "Provisioned capacity commitments": [0.70, 0.80]
```

| Lever | Mechanism | Trade-off |
| --- | --- | --- |
| Prompt and context trimming | Fewer input tokens per call | Risk of losing grounding context, needs evaluation |
| Response caching | Reuse identical or semantically similar answers | Staleness and personalisation limits |
| Small model routing | Cheap model first, escalate on low confidence | Routing logic complexity, double cost when escalation is common |
| Retrieval tuning | Fewer, better chunks | Requires quality measurement to avoid accuracy loss |
| Batch processing | Higher latency tolerance for lower cost | Not suitable for interactive features |
| Distillation | Smaller specialised model trained from a larger one | Upfront effort, maintenance of the distilled model |
| Provisioned commitments | Reserved capacity for steady volume | Requires accurate utilisation forecasting |

Unit economics for AI are cost per resolved conversation, per document processed or per successful task, not cost per token. Publish that metric alongside quality metrics, because optimising tokens while quality drops is not optimisation.

## Responsible AI and regulatory readiness
```mermaid
journey
    title Responsible AI controls across the lifecycle
    section Design
        Risk classification and impact assessment: 2: Architect, Compliance
        Data provenance and licensing review: 2: Data owner
    section Build
        Evaluation datasets and safety gates: 4: ML engineer
        Human oversight design: 3: Product owner
    section Operate
        Monitoring for drift and misuse: 4: Operations
        Transparency and user disclosure: 3: Product owner
    section Assure
        Evidence retention and audit: 4: Compliance
        Incident response for AI harm: 3: Security operations
```

- Classify each AI use case by risk; obligations scale with the risk category, and high-risk categories require documented human oversight, data governance and technical documentation.
- Keep a model card and system documentation for every deployed model or agent, including intended use, limitations and evaluation results.
- Disclose AI involvement where users could reasonably expect a human, and provide a route to human review for consequential decisions.
- Retain evaluation evidence, prompt and model versions, and decision logs, because regulators ask for traceability rather than accuracy claims.
- Prepare for the EU AI Act by mapping obligations to your existing control framework: risk management, data governance, technical documentation, record keeping, transparency, human oversight, accuracy and cybersecurity.

> [!NOTE]
> AI regulation is still evolving across jurisdictions. Treat the mappings in this module as a control framework starting point and verify current obligations against official sources and your legal team rather than assuming a fixed scope.

## Hands-on lab: evaluate a grounded assistant and measure its cost
Objective: deploy a grounded assistant workload, run an evaluation, and produce a cost and quality report.

```bash
# 1. Create the AI project and a private inference path
az cognitiveservices account create --name aoai-contoso-eu --resource-group rg-ai \
  --kind OpenAI --sku S0 --location swedencentral \
  --custom-domain aoai-contoso-eu --yes
az cognitiveservices account deployment create --name aoai-contoso-eu --resource-group rg-ai \
  --deployment-name chat-small --model-name gpt-4o-mini --model-version "latest" \
  --sku-name Standard --sku-capacity 120

# 2. Confirm the deployment is not publicly reachable
az cognitiveservices account show --name aoai-contoso-eu --resource-group rg-ai \
  --query "{publicNetworkAccess: properties.publicNetworkAccess, endpoint: properties.endpoint}"

# 3. Inspect quota before a launch
az cognitiveservices usage list --location swedencentral --output table

# 4. Query token usage for cost attribution from application telemetry
az monitor app-insights query --app ai-notif-prod --analytics-query \
  "customMetrics | where name == 'gen_ai.usage.input_tokens' | summarize total=sum(value) by bin(timestamp, 1h)" \
  --output table
```

Extension: run a Foundry evaluation against a golden dataset containing at least fifty real questions, record groundedness and relevance baselines, then re-run after a prompt change and compare before promoting it.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Measure quality in the pipeline | Non-deterministic output cannot be verified by inspection | Block promotion when an evaluation metric regresses beyond tolerance |
| Trim retrieval, not just prompts | Most cost and hallucination problems originate in context | Chunk deliberately, re-rank, cap chunk count |
| Keep keys out of the design | API keys leak through logs and repositories | Use managed identity and keyless authentication |
| Plan quota like capacity | Regional quota exhaustion stops launches | Project peak tokens per minute and request increases early |
| Define fallback behaviour | Single deployments fail during demand spikes | Document a fallback model, region and degraded experience |
| Version everything that changes behaviour | Prompts and index schema change output without code changes | Treat prompts and retrieval configuration as versioned artefacts |
| Log token usage per feature | Cost cannot be attributed otherwise | Emit token metrics with tenant and feature dimensions |
| Limit agent authority | Model-driven actions can be manipulated | Scope credentials per task and validate every tool argument |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Confident but wrong answers | Retrieval returns irrelevant chunks and the model fills gaps | Improve chunking and re-ranking, require citations, add groundedness gates |
| Sudden cost spike | Prompt growth, retries or a new feature with large context | Alert on tokens per request and add context budgets per feature |
| Users see documents they cannot access | Index has no security trimming | Filter retrieval by caller identity and test with a restricted account |
| Agent performs an unintended action | Over-privileged tool credentials and no argument validation | Reduce scope, require approval for irreversible actions |
| Quality drops after a model upgrade | Automatic version rolling with no regression test | Pin versions and gate upgrades behind evaluations |
| Evaluation suite always passes | Golden dataset too easy or answered by the model's pretraining | Refresh with difficult real cases and adversarial prompts |
| Latency exceeds the interactive budget | Large context plus large model on the request path | Route to smaller models, cache, stream, move work off the path |

## Knowledge check
1. **Q:** Why must retrieval be filtered by the caller's permissions? **A:** Because a shared index without security trimming lets any user retrieve content they are not authorised to see, and the model will happily summarise it.
2. **Q:** When is a deterministic workflow better than an agent? **A:** When the steps are known in advance, when latency and cost must be tightly bounded, or when every step requires an audit trail.
3. **Q:** What is the main trade-off between provisioned throughput and pay as you go? **A:** Provisioned throughput gives predictable latency and cost for steady volume but requires utilisation management, while pay as you go is elastic but subject to shared capacity variability.
4. **Q:** Which artefacts must be versioned in a generative AI lifecycle that are not versioned in classical ML? **A:** Prompts, retrieval and index configuration, model versions and evaluation datasets, because each can change behaviour without any code change.
5. **Q:** Why is cost per token a poor primary metric for AI cost management? **A:** Because it ignores quality and volume: reducing tokens while answers degrade lowers a metric while damaging the business outcome, whereas cost per resolved task captures both.

## Further reading
- [Azure AI Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)
- [Azure OpenAI in Foundry Models](https://learn.microsoft.com/en-us/azure/ai-services/openai/)
- [Retrieval augmented generation in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview)
- [Azure AI Content Safety](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/)
- [Cloud Adoption Framework for AI](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/ai/)

## Next steps
- [Next: Cost Optimization and FinOps](./05-cost-optimization-and-finops.md)
