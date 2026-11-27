# AGF Cross-Concept Relationship Model

**Last updated:** 2026-03-18

---

## The Question

AGF defines three major architectural areas: Agentic Primitives, Decision Intelligence, and Agentic Observability. How do they relate, what do they share, and where should organizations adopt them separately vs. together?

---

## The Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   AGF Reference Architecture                     │
│                   (19 Primitives, Rings Model)                   │
│                                                                  │
│  The shared vocabulary. Every capability layer builds on this.   │
└──────────────────────────┬──────────────────────────────────────┘
                           │
              ┌────────────┼────────────────┐
              │            │                │
              ▼            ▼                ▼
┌──────────────────┐ ┌──────────────┐ ┌──────────────────────┐
│   Decision       │ │   Agentic    │ │   Applied            │
│   Intelligence   │ │ Observability│ │   Implementations    │
│                  │ │              │ │                      │
│ Governed Decision│ │ SIEM for     │ │ Tools, platforms,    │
│ Flows for risk-  │ │ Agents —     │ │ and governance       │
│ bearing decisions│ │ monitoring,  │ │ programs built on    │
│                  │ │ detection,   │ │ the framework        │
│ Ring 0+1+2       │ │ response     │ │                      │
│ applied to       │ │              │ │                      │
│ decisions        │ │ Event fabric │ │                      │
│                  │ │ + Ring 3     │ │                      │
│                  │ │ intelligence │ │                      │
└────────┬─────────┘ └──────┬───────┘ └──────────────────────┘
         │                  │
         │    ┌─────────────┘
         │    │
         ▼    ▼
    ┌──────────────┐
    │  Symbiotic    │
    │  Relationship │
    │              │
    │  DI produces  │
    │  decisions    │
    │  and emits    │
    │  events       │
    │              │
    │  AO consumes  │
    │  events for   │
    │  monitoring,  │
    │  security,    │
    │  and learning │
    └──────────────┘
```

---

## Relationship Types

### 1. AGF Primitives → Everything (Foundation)

The 19 primitives and Rings Model are the **shared vocabulary and architectural foundation** that all capability layers build on. They are not a product — they are the reference architecture.

- Decision Intelligence references primitives by number (#5, #6, #7, #8, #9, #14, etc.)
- Agentic Observability implements primitives (#10, #11, #15) and monitors all others
- Any commercial implementation selectively implements primitives appropriate to its use case

**Analogy:** The primitives are like TCP/IP — the protocol layer everything else runs on.

### 2. Decision Intelligence ↔ Agentic Observability (Symbiotic)

These are **distinct but symbiotic capability layers:**

| Dimension | Decision Intelligence | Agentic Observability |
|-----------|----------------------|-----------------------|
| **Core question** | How was this decision made? Was it governed? | Is this agent system behaving within governance boundaries? |
| **Ring focus** | Ring 0 + Ring 1 + Ring 2 (Governed Decision Flow) | Event fabric + Ring 3 intelligence + security monitoring |
| **Primary output** | Structured decision artifacts, provenance chains, decision memos | Event streams, correlation signals, audit packages, playbook triggers |
| **Value proposition** | Structured persistence of how decisions are made and why | Unified monitoring, detection, and response for governed agent systems |
| **Data relationship** | DI **produces** decisions and emits events | AO **consumes** those events for quality, security, and governance monitoring |

**The symbiosis:**

- Decision Intelligence is a primary **event source** for Agentic Observability
- Agentic Observability is the **security and quality monitoring layer** for Decision Intelligence
- DI needs AO to detect trust manipulation, evidence poisoning, and quality degradation in its decision pipeline
- AO needs DI-style structured events to correlate decision quality patterns across cases

**Key principle:** They are independently valuable. An organization can deploy Agentic Observability without Decision Intelligence (to monitor any agentic system). An organization can deploy Decision Intelligence without a dedicated Agentic Observability product (using the event fabric built into the primitives). But together, they are significantly more powerful.

### 3. Applied Implementations

Systems and practices built on the framework select primitives appropriate to their risk profile:

| Implementation Pattern | Primary Composition Pattern | Primitives Used |
|-----------------------|---------------------------|----------------|
| **Risk-bearing decision pipeline** | Governed Decision Flow (DI, Ring 0+1+2) | #1, #2, #5, #6, #7, #8, #9, #10, #13, #14 |
| **Governance advisory / assessment** | Framework + role profiles applied to org context | All primitives as diagnostic criteria |
| **Agent monitoring / telemetry layer** | Agentic Observability (event fabric + Ring 3) | #10, #11, #15, #3 |
| **Custom governed workflows** | Variable — depends on risk tier | Selective primitives per use case |

---

## Architectural Boundaries: What They Share vs. Where They Differ

Decision Intelligence and Agentic Observability share the same primitives, Rings Model, event envelope, identity context (#14), Policy as Code (#9), Trust Ladders (#11), and security posture, but serve different operational teams and can be adopted independently.

### What They Share

| Shared Element | How It Manifests |
|---------------|-----------------|
| **Primitives vocabulary** | Both reference the same 19 patterns by number |
| **Rings Model** | Both use the same ring architecture |
| **Event envelope** | DI emits events in the same schema AO consumes |
| **Identity model** | Same identity context (#14) across both |
| **Policy as Code** | Same policy evaluation model (#9) |
| **Trust Ladders** | DI earns trust for decision agents; AO calibrates that trust |
| **Security posture** | Same three-level security model, same zero trust principles |

### What's Different

| Dimension | Decision Intelligence | Agentic Observability |
|-----------|----------------------|-----------------------|
| **Primary audience** | Risk managers, compliance officers, governance leads | Platform engineering, SRE, SOC, CISO |
| **Problem** | "Our risk decisions are manual, slow, and poorly documented" | "We can't see what our agents are doing or prove they're governed" |
| **Core value** | Structured decision persistence — the accumulated graph of how an organization makes decisions | SIEM-for-agents intelligence — correlation across quality, security, and governance domains |
| **Build complexity** | Higher (belief layer, RDG, multi-agent pipeline) | Medium (event ingestion, correlation, dashboards, playbooks) |

---

## The Relationship to the Governance Framework Doc

The top-level governance framework doc (`agentic-governance-framework.md`) describes the organizational operating model — five governance functions (Discover, Assess, Govern, Monitor, Evolve), agent lifecycle management, risk classification, persona model, enterprise integration.

**This sits above both DI and AO.** The governance framework is the organizational wrapper. DI and AO are capability layers that implement parts of it:

- **Discover + Assess** → informed by AO (what agents exist, what are they doing) and DI (risk assessment decisions)
- **Govern** → implemented by DI (governed decision flows) and the primitives (Ring 2, policy, gates)
- **Monitor** → implemented by AO (event-driven monitoring, detection, response)
- **Evolve** → implemented by Ring 3 (learning), Trust Ladders, and the environment optimization loop

---

*This document captures the architectural relationship between AGF's concept areas. For the reference architecture, see [AGF: A Reference Architecture](agf-reference-architecture.md). For the primitives foundation, see [Agentic Primitives](agentic-primitives.md).*
