# 🗺️ Project Map

## 🎯 Product direction

Profitability is the overarching objective. Cost, revenue, and operational decisions are interconnected, so discovery starts by exploring all three together.

```mermaid
flowchart TD
    P[Airline Profitability<br/>Overarching Objective]
    D[Shared Problem Discovery]
    C[Cost Economics & Decisions]
    R[Revenue Economics & Decisions]
    O[Operational & Commercial Interdependencies]
    Q[Problem Prioritization]
    I[Incremental Product Development]
    CI[Cost Intelligence<br/>Initial intended focus]
    X[Further capabilities<br/>guided by evidence]

    P --> D
    D --> C
    D --> R
    D --> O
    C --> Q
    R --> Q
    O --> Q
    Q --> I
    I --> CI
    I --> X
    I -. Learn and reprioritize .-> Q
    CI -. Evaluate alongside revenue effects .-> P
    X -. Evaluate business impact .-> P
```

Cost Intelligence is the initial intended development focus, not a predetermined outcome of discovery. Research findings may change the order and scope of product capabilities.

## 🔬 How we're discovering problems

Secondary and primary research inform one another. The process is iterative, not a one-way handoff.

```mermaid
flowchart TD
    A[Secondary Research]
    B[Initial Knowledge Base]
    C[Primary Research<br/>Airline professionals]
    D[Compare evidence, perspectives<br/>and assumptions]
    E[Refine questions and research]
    F[Problem Prioritization]
    G[Promising problem statements]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> A
    D --> F
    F --> G
    G -. Gaps or weak evidence .-> E
```

Research covers academic and industry sources, airline financial statements, operational data, public datasets, existing products, and professional perspectives. AI-assisted research can help explore material, but important claims must be checked against original sources.

The knowledge base distinguishes verified facts, attributed perspectives, hypotheses, and unanswered questions. A problem is not validated merely because it appears in published material or a small number of interviews.

## 🧭 From discovery to development

Problems are compared by business and financial impact, frequency and severity, stakeholder needs, existing alternatives and their limitations, data availability, and feasibility.

```mermaid
flowchart LR
    A[Evidence and stakeholder insights]
    B[Problem inventory]
    C[Prioritize and validate]
    D[Select a product opportunity]
    E[Build a capability incrementally]
    F[Evaluate business impact]
    A --> B --> C --> D --> E --> F
    F -. New evidence .-> B
```

The aim is sufficient discovery to identify and prioritize promising problems—not exhaustive knowledge of the airline industry.

## 🔁 Project execution framework

```mermaid
flowchart TD
    A[Design Thinking<br/>Problem Discovery & User Research]
    B[Lean Startup<br/>Assumption Validation & MVP]
    C[CRISP-DM<br/>Data & AI Development]
    D[Research & Validation<br/>Evaluation & Learning]

    A --> B --> C --> D
    D -. Feedback & Iteration .-> A
```

## 🛠️ Workspace

```mermaid
flowchart TD
    A[Airline Profitability Management]

    A --> B[GitHub Projects]
    A --> C[GitHub Wiki]
    A --> D[GitHub Repository]

    B --> E[Milestones and Kanban]
    C --> F[Business Research, Evidence<br/>Stakeholder Insights & Decisions]
    D --> G[Documentation, Engineering<br/>and Experiments]

    H[Zotero] --> F
    I[Figma] --> G
    J[VS Code] --> G
    K[Jupyter] --> G
```

- **GitHub Wiki:** central knowledge base for research findings, sources, stakeholder insights, and product decisions.
- **GitHub Projects:** milestone-based planning with Kanban execution.
- **Repository:** project documentation, engineering work, and experiments.
