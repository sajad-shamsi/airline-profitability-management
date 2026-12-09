# 🗺️ Project Map

## 🎯 Shared path — Profitability

Profitability is the overarching objective. Research and problem discovery are shared across cost, revenue, and the decisions connecting them.

```mermaid
flowchart TD
    P[Profitability<br/>Main Path]
    P1[P1 · Research<br/>Secondary research & initial knowledge base]
    P2[P2 · Design Thinking<br/>Stakeholder research, discovery & prioritization]
    P3[P3 · Integrated Profit Optimization<br/>Connect cost and revenue capabilities]
    P4[P4 · Research & Validation<br/>Business, technical & scientific evaluation]

    P --> P1 --> P2 --> P3 --> P4
    P4 -. Findings and gaps .-> P1
    P4 -. Revisit problems and assumptions .-> P2
```

### P1 · Research

Build the initial knowledge base through secondary research: airline economics, cost and revenue structures, industry practices, financial and operational drivers, existing solutions, and open research questions. Record sources and distinguish established facts from hypotheses and unknowns.

### P2 · Design Thinking

Use stakeholder interviews and other primary research to challenge the initial picture, refine the knowledge base, discover and define problems, and prioritize opportunities across all three areas. Secondary and primary research may overlap.

### P3 · Integrated Profit Optimization

Bring validated cost and revenue capabilities together. Additional discovery, validation, modeling, and development may be needed to understand interactions and improve decisions at the profitability level.

### P4 · Research & Validation

Evaluate business impact, technical performance, usability, scientific validity, and potential academic contribution. Findings may send the project back to earlier research or design work.

## 🌿 Product branches

After shared discovery, cost and revenue opportunities can be validated and developed as separate but connected product branches.

```mermaid
flowchart TD
    D[Shared Discovery<br/>P1 + P2]
    D --> C1[C1 · Cost Intelligence<br/>Lean Startup]
    D --> R1[R1 · Revenue Intelligence<br/>Lean Startup]
    C1 --> C2[C2 · CRISP-DM & Development]
    R1 --> R2[R2 · CRISP-DM & Development]
    C2 --> I[P3 · Integrated Profit Optimization]
    R2 --> I
    I --> V[P4 · Research & Validation]
    V -. Learning loop .-> D
    V -. Re-test assumptions .-> C1
    V -. Re-test assumptions .-> R1
```

### Branch 1 — Cost Intelligence

- **C1: Lean Startup** — Validate cost-management opportunities, test solution hypotheses, and define the MVP.
- **C2: CRISP-DM & Development** — Apply data understanding, preparation, modeling, software development, and evaluation where justified.

### Branch 2 — Revenue Intelligence

- **R1: Lean Startup** — Validate revenue-management opportunities, test solution hypotheses, and define the MVP.
- **R2: CRISP-DM & Development** — Apply data understanding, preparation, modeling, software development, and evaluation where justified.

Cost Intelligence is the initial intended development priority, not a fixed product commitment. Research may change the order or scope of either branch. Capabilities should be built incrementally.

## 🔁 Execution logic

- Research and problem discovery are conducted jointly across cost, revenue, and profitability.
- Product-specific validation and development branch out after shared discovery.
- Design Thinking, Lean Startup, and validation can overlap, recur, and inform one another.
- CRISP-DM is applied when analytical or machine-learning requirements make it useful—not by default.
- Cost and revenue capabilities converge in integrated profitability work.
- Evaluation feeds new evidence back into research, discovery, and product hypotheses.

## 🛠️ Workspace

- **GitHub Projects:** one Kanban board for execution, using milestones to represent the main path and product branches.
- **GitHub Wiki:** central knowledge base for sources, research findings, stakeholder insights, and decisions.
- **Repository:** project documentation, code, and experiments.
- **Zotero:** literature and source management.
- **Figma, VS Code, and Jupyter:** design, engineering, and analysis as needed.
