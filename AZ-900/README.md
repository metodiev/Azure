# AZ-900: Microsoft Azure Fundamentals — exam preparation pack

This folder is the complete exam-preparation path for Exam AZ-900: Microsoft Azure Fundamentals. It follows the official skills outline as of 20 July 2026 and is mapped objective by objective: three study modules cover the three domains, an objective coverage map links every skill to the file that teaches it, and a 60-question practice exam with full explanations turns studying into a measurable readiness check. Everything here is written at the fundamentals level; the sibling tutorial tracks in this repository are deeper than the exam requires and are listed at the end for readers who want implementation depth after passing.

## What is in this folder

Read the study files in order, then use the coverage map and the practice exam to verify readiness.

| File | What it is for |
| --- | --- |
| [README.md](./README.md) | This front page: exam facts, domain weights, three study schedules, and the method for using the practice exam |
| [01-cloud-concepts.md](./01-cloud-concepts.md) | Domain 1 module: cloud computing, cloud models, the shared responsibility model, pricing models, cloud benefits, and service types |
| [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) | Domain 2 module: core architecture, compute, networking, storage, identity, access, and security |
| [03-management-and-governance.md](./03-management-and-governance.md) | Domain 3 module: cost management, governance and compliance, deployment tools, and monitoring |
| [04-objective-coverage-map.md](./04-objective-coverage-map.md) | Objective coverage map: every skill in the outline, the file that covers it, and where to restudy after a wrong answer |
| [05-practice-exam.md](./05-practice-exam.md) | 60 original practice questions with an answer key, explanations, and a score tracker |

```mermaid
flowchart LR
    R["README: study plan and schedules"] --> F1["01-cloud-concepts"]
    R --> F2["02-azure-architecture-and-services"]
    R --> F3["03-management-and-governance"]
    R --> F4["04-objective-coverage-map"]
    F1 --> P["05-practice-exam: 60 questions"]
    F2 --> P
    F3 --> P
    F4 --> P
    P --> B["Book the exam when practice scores reach the target"]
```

## Exam at a glance

- **Level:** fundamentals, with **no prerequisites**. Microsoft describes it as a beginner-level starting point; some familiarity with an area of IT helps, but none is required.
- **Passing score:** **700 out of 1000**. Microsoft does not publish a pass percentage, and the reported score is scaled — it is not a percentage of questions answered correctly.
- **Skills outline:** as of 20 July 2026 the exam measures three domains with published weights of 25–30, 35–40 and 30–35 percent.
- **Logistics:** confirm the current duration, question count, price, available languages, and delivery options (test centre or online proctored) on the official exam page before you book.
- **Official pages:** [Microsoft Certified: Azure Fundamentals](https://learn.microsoft.com/credentials/certifications/azure-fundamentals/) and the [AZ-900 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-900).

> [!IMPORTANT]
> Exam logistics, pricing, and the skills outline change over time. The official study guide is authoritative: always check the current version before scheduling, and treat this pack as a study aid rather than a substitute for it.

## Domain weights

The official ranges are 25–30 percent for cloud concepts, 35–40 percent for architecture and services, and 30–35 percent for management and governance. The pie below uses the midpoints of those ranges — 27.5, 37.5 and 32.5 — purely so the chart renders; they are illustrative, not published values.

```mermaid
pie
    title Domain weights (illustrative midpoints)
    "Describe cloud concepts" : 27.5
    "Describe Azure architecture and services" : 37.5
    "Describe Azure management and governance" : 32.5
```

| Domain | Official weight | Study file | Practice questions |
| --- | --- | --- | --- |
| 1. Describe cloud concepts | 25–30 percent | [01-cloud-concepts.md](./01-cloud-concepts.md) | Q1 to Q16 |
| 2. Describe Azure architecture and services | 35–40 percent | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) | Q17 to Q40 |
| 3. Describe Azure management and governance | 30–35 percent | [03-management-and-governance.md](./03-management-and-governance.md) | Q41 to Q60 |

```mermaid
flowchart TD
    DOM1["Domain 1: Describe cloud concepts"] --> W1["Weight 25 to 30 percent"]
    W1 --> S1["Study file: 01-cloud-concepts"]
    S1 --> QA1["Practice questions 1 to 16"]
    DOM2["Domain 2: Describe Azure architecture and services"] --> W2["Weight 35 to 40 percent"]
    W2 --> S2["Study file: 02-azure-architecture-and-services"]
    S2 --> QA2["Practice questions 17 to 40"]
    DOM3["Domain 3: Describe Azure management and governance"] --> W3["Weight 30 to 35 percent"]
    W3 --> S3["Study file: 03-management-and-governance"]
    S3 --> QA3["Practice questions 41 to 60"]
```

## Recommended study paths

Three schedules follow; all assume no cloud experience. Each row names the file to read, the practice-exam questions to attempt from [05-practice-exam.md](./05-practice-exam.md), and a checkpoint that tells you whether to move on. Read the domain files in order — 01, then 02, then 03 — and use [04-objective-coverage-map.md](./04-objective-coverage-map.md) whenever a checkpoint falls short.

### Two-week intensive (2 to 3 hours per day)

| Days | Read | Practice questions | Checkpoint |
| --- | --- | --- | --- |
| 1–2 | [Cloud concepts](./01-cloud-concepts.md) | Q1 to Q8, untimed | Explain the public, private and hybrid models plus IaaS, PaaS and SaaS from memory |
| 3–4 | [Architecture: core components and compute](./02-azure-architecture-and-services.md) | Q17 to Q25 | Describe regions, availability zones and the resource hierarchy without notes |
| 5–6 | [Architecture: networking](./02-azure-architecture-and-services.md) | Q26 to Q30 | Sketch a virtual network with two subnets and explain peering, VPN Gateway and ExpressRoute |
| 7–8 | [Architecture: storage and identity](./02-azure-architecture-and-services.md) | Q31 to Q40 | List the storage services, tiers and redundancy options, then contrast Entra ID with Entra Domain Services |
| 9–10 | [Management and governance](./03-management-and-governance.md) | Q41 to Q50 | Explain the difference between Azure Policy, RBAC and resource locks |
| 11–12 | [Management and governance](./03-management-and-governance.md) plus weak topics from the [coverage map](./04-objective-coverage-map.md) | Q51 to Q60 | Score 80 percent or better on both management-and-governance question sets |
| 13–14 | [Coverage map](./04-objective-coverage-map.md) targeted review | Full 60 questions, timed, no notes | 48 or more out of 60, then book the exam |

### Four-week balanced (about 1 hour per day)

| Week | Read | Practice questions | Checkpoint |
| --- | --- | --- | --- |
| 1 | [Cloud concepts](./01-cloud-concepts.md) | Q1 to Q16 | 13 or more of 16 correct |
| 2 | [Architecture: core components, compute and networking](./02-azure-architecture-and-services.md) | Q17 to Q30 | 11 or more of 14 correct |
| 3 | [Architecture: storage, identity and security](./02-azure-architecture-and-services.md) | Q31 to Q40 | 8 or more of 10 correct |
| 4 | [Management and governance](./03-management-and-governance.md), then a full attempt | Q41 to Q60, then all 60 timed | 48 or more out of 60, then book the exam |

### Eight-week new-to-IT (about 1 hour per day, five days per week)

| Week | Read | Practice questions | Checkpoint |
| --- | --- | --- | --- |
| 1 | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md), then [Cloud concepts](./01-cloud-concepts.md) | None — focus on reading | Explain what cloud computing is and the three cloud models |
| 2 | [Cloud concepts](./01-cloud-concepts.md): cloud models and the shared responsibility model | Q1 to Q5 | 4 or more of 5 correct |
| 3 | [Cloud concepts](./01-cloud-concepts.md): cloud service types, pricing and benefits (finish the file) | Q6 to Q16 | 9 or more of 11 correct |
| 4 | [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md), [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) and [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md), then [Architecture](./02-azure-architecture-and-services.md) core components and compute | Q17 to Q25 | 7 or more of 9 correct |
| 5 | [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md), then [Architecture](./02-azure-architecture-and-services.md) networking | Q26 to Q30 | 4 or more of 5 correct |
| 6 | [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md) and [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md), then [Architecture](./02-azure-architecture-and-services.md) storage, identity and security | Q31 to Q40 | 8 or more of 10 correct |
| 7 | [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) and [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md), then [Management and governance](./03-management-and-governance.md) cost and governance | Q41 to Q47 | 6 or more of 7 correct |
| 8 | [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md), then [Management and governance](./03-management-and-governance.md) tools and monitoring, plus a [coverage map](./04-objective-coverage-map.md) review | Q48 to Q60, then all 60 timed | 48 or more out of 60, then book the exam |

All three plans follow the same loop:

```mermaid
flowchart LR
    A["Read the domain file"] --> B["Attempt the matching practice questions"]
    B --> C["Check the answer key and explanations"]
    C --> D{"Score at or above target?"}
    D -- "No" --> E["Find the topic in 04-objective-coverage-map"]
    E --> A
    D -- "Yes" --> F["Move to the next domain"]
    F --> G["Full 60-question timed attempt when all three domains are done"]
```

## How to use the practice exam

[05-practice-exam.md](./05-practice-exam.md) contains 60 questions, one mark each: 16 for Domain 1, 24 for Domain 2 and 20 for Domain 3. Attempt them without notes, then score yourself out of 60. Aim for **80 percent or better** — 48 of 60 — before booking. The real exam reports a scaled score with 700 as the passing mark, not a percentage, so treat your practice percentage as a readiness signal rather than a prediction.

For every wrong answer, open [04-objective-coverage-map.md](./04-objective-coverage-map.md) and locate the objective and the module it points to, restudy that module, and re-answer the questions you missed. Repeat until a full timed attempt clears the target.

```mermaid
flowchart TD
    A["Answer all 60 questions without notes"] --> B["Mark one point for each correct answer"]
    B --> C["Score out of 60 and note each domain total"]
    C --> D{"80 percent or higher?"}
    D -- "No" --> E["Review every wrong answer in Part C of the practice exam"]
    E --> F["Reread the linked study file or module"]
    F --> G["Re-answer the questions you missed"]
    G --> D
    D -- "Yes" --> H["Book the exam and keep a light review going"]
```

## Study checklist

The gates below are the readiness loop in order: concepts read, coverage map self-assessed, practice score above target, weak areas restudied, and only then the exam booked.

```mermaid
journey
    title Readiness gates before booking
    section Study
      Read the three domain files: 3: Student
      Self-assess against the coverage map: 3: Student
    section Practice
      First full practice attempt: 2: Student
      Restudy every weak area: 3: Student
      Second attempt at the target score: 5: Student
    section Book
      Confirm logistics on the official exam page: 4: Student
      Book the exam: 5: Student
```

## Where to go deeper

AZ-900 is a fundamentals exam; the sibling tracks in this repository are deeper than it requires. If you want implementation depth after passing, continue with them.

| Track | Start with | What it adds beyond AZ-900 |
| --- | --- | --- |
| Level 1 — Beginner | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) | Hands-on fundamentals with a first end-to-end deployment |
| Level 2 — Intermediate | [Virtual machines in depth](../02-intermediate/01-virtual-machines-in-depth.md) | Operating production services: networking, storage, databases, monitoring |
| Level 3 — Advanced | [Infrastructure as code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md) | Automation, Kubernetes, serverless, DevOps and security architecture |
| Level 4 — Expert | [Enterprise landing zones and governance at scale](../04-expert/01-enterprise-landing-zones-and-governance-at-scale.md) | Enterprise governance, multi-region design, FinOps and AI platforms |

The beginner track is the closest continuation and includes: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md), [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md), [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md), [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md), [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md), [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md), [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md), [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md), [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md), and [Hands-on: your first deployment](../01-beginner/10-hands-on-first-azure-deployment.md).

```mermaid
flowchart TD
    L0["This pack: AZ-900 fundamentals"] --> L1["01-beginner: cloud foundations and first deployment"]
    L1 --> L2["02-intermediate: operating production services"]
    L2 --> L3["03-advanced: design and automation at scale"]
    L3 --> L4["04-expert: enterprise architecture"]
```

## Further reading

- [Microsoft Certified: Azure Fundamentals](https://learn.microsoft.com/credentials/certifications/azure-fundamentals/) — official exam page with scheduling, pricing, languages and delivery options.
- [Study guide for Exam AZ-900](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-900) — the authoritative skills outline and change log.
- [Free official practice assessment](https://learn.microsoft.com/credentials/certifications/exams/az-900/practice/assessment?assessment-type=practice&assessmentId=23) — Microsoft Learn questions in the exam style; run it after the practice exam in this pack.
- [Exam scoring and score reports](https://learn.microsoft.com/credentials/certifications/exam-scoring-reports) — how scaled scores and the 700 passing mark work.
- [Describe cloud concepts learning path](https://learn.microsoft.com/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/) — Microsoft Learn training for Domain 1.
- [Describe Azure architecture and services learning path](https://learn.microsoft.com/training/paths/azure-fundamentals-describe-azure-architecture-services/) — Microsoft Learn training for Domain 2.
- [Describe Azure management and governance learning path](https://learn.microsoft.com/training/paths/describe-azure-management-governance/) — Microsoft Learn training for Domain 3.
