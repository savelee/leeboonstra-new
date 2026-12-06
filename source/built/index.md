---
title: Built — Shipped AI Systems, Patents, Books & Keynotes
subtitle: Staff AI Software Engineer & Prompt Engineer (Google Cloud OCTO) · Amsterdam / Remote · Gemini, Physical AI, Agentic Systems, Conversational AI · leeboonstra.dev
description: Selected AI systems, patents, O'Reilly and Apress books, viral Google/Kaggle whitepapers, and international conference keynotes built by Lee Boonstra, Staff AI Software Engineer (Google Cloud OCTO) based in Amsterdam / Remote.
nocomments: true
layout: built
class: Built
---

A curated overview of production AI systems, patents, published books, global whitepapers, executive AI strategy, and conference keynotes I have built and led as a **Staff AI Software Engineer & Tech Lead** in **Google Cloud's Global Office of the CTO (OCTO)** — advising Fortune 500 C-suite/CTO stakeholders, leading multi-engineer pods through zero-to-one R&D-to-product graduation, and setting org-wide AI engineering standards from the **Amsterdam area (working remote globally)**.

## Executive AI Strategy, Org Design & Governance

Technical leadership essays for CTOs, VPs of Engineering, and product executives navigating build-vs-buy, AI ROI, engineering culture, and model risk:

- **[Learning the Hard Way: When Agents Build Agents (And the Culture Changes It Requires)](/ai-development/engineering-management/developer-workflow/learning-the-hard-way-when-agents-build-agents/)** — Org design, code review governance, and engineering culture shifts required when moving teams to autonomous coding agents.
- **[Blaming the Developer for the AI Bill? You’re Managing Software Like It’s 1996.](/ai-development/engineering-management/developer-workflow/tokens/)** — AI unit economics, token ROI, and executive engineering management metrics for agentic delivery.
- **[The Myth of the Neutral Default: Why Generative AI Reflects Our Blind Spots](/ai-development/responsible-ai/mlfairness/)** — Model risk, evaluation governance, and responsible AI auditing in production enterprise systems.

---

## Shipped AI Systems & Technical Proof

### Real2Sim Procedural 3D Robotics Engine (Physical AI)
Engineered an automated 6-stage Real2Sim procedural physics generator to unblock Reinforcement Learning (RL) policy training for autonomous robotics. Synthesized 3D meshes, collision primitives, and friction matrices in **Blender 5.2+** from 2D vision extraction with **Gemini** critic loops, exporting scene graphs into **MuJoCo (MJCF)** and **Isaac Sim** for GPU-accelerated simulation in **MJWarp**.
- **Measured impact:** **95%** spatial ingestion accuracy and **100%** collision-free physics pass rate.

### Deterministic Spanner GQL GraphRAG (Knowledge Graphs & Agents)
Architected a deterministic GraphRAG engine executing compiled Graph Query Language (**GQL**) on **Google Cloud Spanner Property Graphs** with a 3-tier database isolation model (Standard, Extension, Proprietary) and SQL-to-GraphSQL translation for global logistics supply chains.
- **Measured impact:** Eliminated multi-hop vector retrieval hallucinations and graduated the architecture into Core Engineering to upgrade Google's **Data Engineering Agent (DEA)**.
- **Deep dive:** [Reimagining the Supply Chain: Why Vector RAG Fails in Physical Operations (And How Agentic Knowledge Graphs Fix It)](/ai-architecture/knowledge-graphs/agents/graphsql/)

### Wendy's Nationwide GenAI Drive-Thru Speech Engine
Led a cross-functional engineering pod (5 engineers) partnering with Wendy's executive leadership to launch a nationwide GenAI voice platform. Invented and patented the **Speech Utterance Finalizer** (`US20250078820A1`) to eliminate human deliberation audio fragmentation in noisy real-time voice pipelines.
- **Measured impact:** **+20%** order accuracy, **-15%** customer wait time, **>1B** PR impressions, and recipient of the **Google Cloud Customer Empathy Award**.

### MultiDocAI — Time-Aware Legal Reasoning (Brazilian Supreme Court)
Architected a time-aware legal document reasoning pipeline for the Brazilian Supreme Court (STF), converting open-ended LLM generation into a constrained JSON-Schema ETL pipeline with auditable provenance.
- **Measured impact:** **87%** initial recall and precision up to **1.0**, regaining STF as a Tier-1 partner.

### Headless Agentic Platforms & RCE360 Omnichannel Architecture
Designed headless streaming agentic platforms exposing managed enterprise agents via APIs, alongside directing technical architecture for **RCE360** (622k LOC omnichannel reference platform across Twilio, Business Messages, and Assistant) that shifted the Google Cloud Contact Center AI (CCAI) product roadmap toward CCaaS.
- **Deep dives:** [Headless Gemini Enterprise: Exposing Managed Agents via a Streaming API](/ai-architecture/agentic-platform/agents/gemini-enterprise-agents/) · [Learning the Hard Way: When Agents Build Agents](/ai-development/engineering-management/developer-workflow/learning-the-hard-way-when-agents-build-agents/)

---

## Patents & Intellectual Property

I hold multiple patent filings, invention disclosures, and defensive publications at Google covering transactional speech agents, secure multi-agent trust boundaries, and deterministic knowledge graphs:

- **[US20250078820A1 — Scalable High-Accuracy Transactional Agents](https://patents.google.com/patent/US20250078820A1/en?inventor=Lee+Boonstra)** (USPTO / Google IP): High-performance transactional Conversational AI and Speech Utterance Finalizer for multi-turn GenAI voice interfaces.
- **GP-310555-00-US — Communicating Across a Trust Boundary using a Digital Sibling** (Google IP): Secure messaging protocols, cross-domain authentication schemas, and isolated execution boundaries for multi-agent handoffs.
- **IDF-326887 — AI Agents Working Across Trust Boundaries: The Digital Sibling** (Invention Disclosure): Runtime agent coordination and decentralized state replication across enterprise trust domains.
- **Defensive Publication — Layered Data-Matching Method for Industry Standards Knowledge Graphs** (Google IP): Deterministic graph schema alignment and SQL-to-GraphSQL translation for logistics supply chains.

---

## Books & Global Whitepapers

- **[The Definitive Guide to Conversational AI with Dialogflow and Google Cloud](https://link.springer.com/book/10.1007/978-1-4842-7014-1)** *(Apress / Springer, 420 pages)* — Industry reference textbook on conversational architecture, NLU modeling, and production voice/chat systems (**21,000+** online accesses, **25** academic citations; ISBN `978-1-4842-7014-1`). 100% of personal royalties donated to *Stichting Meer Dan Gewenst*.
- **[Hands-on Sencha Touch 2: A Real-World App Approach](https://www.oreilly.com/library/view/hands-on-sencha-touch/9781449339395/)** *(O'Reilly Media)* — Practical engineering handbook on high-performance mobile web architectures and MVC design.
- **[Prompt Engineering Whitepaper (Google / Kaggle)](https://www.kaggle.com/whitepaper-prompt-engineering)** — Viral engineering reference guide with **400,000+ unique downloads** and **550,000+ views** worldwide.
- **[Spec-Driven Development Whitepaper](/images/leeboonstra-specdriven-development.pdf)** — Foundational guide to specification-driven agentic software engineering, test-driven gates, and deterministic LLM guardrails (**300,000+ developer readers** in 1H 2026).

See the full bibliography on [Writing & Publications](/writing/).

---

## International Keynote Speaking

I have delivered keynotes and technical deep-dives at **50+ major international conferences**—including **Google I/O**, **Google Cloud Next**, **WeAreDevelopers**, and **Google Cloud Summit**—speaking to live developer and engineering leadership audiences of up to **5,000 attendees**.

Explore past events, slide decks, and recorded talks on [Speaking](/speaking/) and [Videos](/videos/).

---

## Code, Resume & Contact

- **Full Bio & Experience:** [Staff AI Engineer Bio & Resume](/about/)
- **Printable ATS Resumes:** [Staff+ IC Track (Frontier Labs)](/about/print/) · [Executive Track (Director / Head of AI / VP)](/about/print-executive/)
- **Machine-Readable Resume:** [resume.json](/about/resume.json) · [resume.md](/about/resume.md)
- **Open Source:** [GitHub (savelee)](https://github.com/savelee) · [Hugging Face (savelee)](https://huggingface.co/savelee)
- **Connect:** [LinkedIn](https://www.linkedin.com/in/leeboonstra/) · [Contact](/contact/)
