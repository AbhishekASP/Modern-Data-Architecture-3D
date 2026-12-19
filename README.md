# Data City: an enterprise data architecture in 3D

An interactive 3D model that shows how data moves through a large organisation, from the systems where it is created to the people and AI tools that use it. The architecture is drawn as a city: every system is a building, every data flow is a road, and governance is the wall around it all.

**Try it:** open [`index.html`](index.html) in a browser, or use the live version: `https://abhishekasp.github.io/data-architecture-3d/`

![Overview of the data city]
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/6a8a4f08-b255-4cd1-a2cb-32537bd41501" />


Demo video (41 seconds): [`docs/demo.mp4`](docs/demo.mp4)

---

## Why I built this

In large organisations, a simple question often takes days to answer: **where does this data come from, where does it go, and who is responsible for it?**

At the same time, AI is changing what a data architecture needs to contain. New parts such as vector databases, GPU clusters and AI agents are being added on top of the existing landscape.

Architecture diagrams usually live in slides that only data teams read. This project tries a different approach: a visual map that anyone can explore, so the whole picture is easier to understand, for engineers, managers and business users alike.

## What you can do

- **Explore in 3D:** rotate, zoom and fly between the six layers using the tabs.
- **Click any system:** see what it is, how its data is stored, where its servers run, which team owns it, typical tools, and what it **receives** and **sends**. Connected systems light up.
- **Filter like a BI slicer:** choose a business area (Finance, Sales, Operations, HR, Product), a responsible team, a location (on-premises, cloud, SaaS, edge) or a data type. Matching systems are highlighted, and the panel lists where that data lives.
- **See the people:** data architects, data engineers, data stewards, analysts, data scientists, AI engineers, IT and plant engineers, executives and business users stand where they work. Click a group to see their role and tools.
- **Compare before and after AI:** switch between a classic data platform and one with the AI layer, or play the "AI shift" to watch the AI layer being built step by step.
- **Day and night view.**

## The six layers

| Layer | What it contains |
|---|---|
| 1. Sources | On-premises data centre, SAP ERP (S/4HANA), master data (SAP MDG), SQL databases, SAP BW, SaaS apps (CRM, HR), documents and email (Microsoft 365), OT historian and plant devices |
| 2. Ingestion | Batch pipelines (ETL/ELT), streaming (Kafka, event hubs), integration platform (APIs) |
| 3. Data platform | Data lake, lakehouse (bronze → silver → gold), data warehouse, compute, semantic layer |
| 4. AI layer | Embedding models, vector database, retrieval (RAG), GPU cluster, models and LLMs, feature store, model registry, AI agents, guardrails |
| 5. People and apps | Executives, analysts, data scientists, employees and customers |
| 6. Governance and security | Data catalog and lineage, access and security, data quality monitoring |

Dashed borders show **where the servers actually are**: the company data centre, SaaS vendor clouds, plants and the OT network, the cloud region, and users' devices.

![The AI layer](docs/ai-layer.jpg)

## What AI has added to the data architecture

1. **Embedding models:** documents that used to sit in folders are turned into numbers that capture their meaning.
2. **Vector databases:** search used to need the exact word; now it can find information by meaning.
3. **Retrieval (RAG):** AI looks up the right company documents before it answers.
4. **GPU clusters:** special servers run AI models next to the classic ones.
5. **Large language models:** models can now read and write text in plain language.
6. **AI agents:** they answer questions and take simple actions, with a person approving the important steps.
7. **Guardrails:** every AI answer is checked, so people only see data they are allowed to see.

The message behind the model: **AI works best when the foundation underneath it (sources, pipelines, storage and governance) is strong.**

![Clicking a system shows its connections](docs/connections.jpg)

## How to run it

No installation or build step is needed.

- **Locally:** download the repository and open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). An internet connection is needed, because the 3D library and fonts load from a CDN.
- **On GitHub Pages:** in the repository, go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. After a minute the model is live at `https://abhishekasp.github.io/data-architecture-3d/`.

It runs best on a laptop or desktop. On phones, a lighter mode switches on automatically.

## How it is built

- A single HTML file with plain JavaScript and CSS: no framework, no build tools.
- 3D rendering with [three.js](https://threejs.org/) (r147), loaded from jsDelivr.
- All buildings, people and data flows are generated in code from small data tables (systems, connections, roles), so the model is easy to change or extend.
- Labels are placed so they never overlap, and the scene uses simple performance tricks (instanced meshes, static shadows) to stay smooth.

```
index.html      the complete interactive model
docs/           screenshots and the demo video
README.md       this file
```

## Accuracy and limits

- This is a **reference model**, not the architecture of any real company. It is based on how large organisations, for example in energy and industry, typically combine SAP, cloud data platforms and AI.
- Product names (SAP, Databricks, Snowflake, Microsoft Fabric, Kafka and others) are common examples, not recommendations.
- Data flows show the direction and type of data, not real volumes.

## About

Created by **Abhishek Pillai**, data engineer / data analyst with a background in data management, master data and SAP data migration (M.Sc. Computer Science, University of Bonn).

The concept, structure and content come from my experience in data management. The code was developed with the help of Claude (Anthropic) as an AI coding assistant.

Feedback and ideas are welcome: open an issue or connect with me on LinkedIn.

## License

MIT License. See [LICENSE](LICENSE).
