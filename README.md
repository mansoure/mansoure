### Open-source systems for enterprise AI agents

I lead the [Concordia Data Systems (CoDS) Lab](https://www.emansour.com). We build open-source systems that let AI agents work on an organization's data safely, correctly, and at low cost.

Since I founded the lab in 2019, we have released more than 15 open-source systems and benchmarks, with papers at SIGMOD, VLDB, ICDE, EMNLP, EACL, and CCS. Nine of them, seven systems and two benchmarks, are from 2025 onward and focus on LLMs and AI agents.

**Fix the model, engineer the harness, govern the knowledge.**

[![Lab stars](https://img.shields.io/github/stars/CoDS-GCS?style=flat&label=lab%20stars)](https://github.com/CoDS-GCS)

### Why architecture matters

We tested nine agent frameworks with the same LLM and tasks ([MAFBench](https://github.com/CoDS-GCS/MAFBench), SIGMOD 2027). Orchestration alone changes latency by more than 60x. Communication topology moves coordination success from above 90% to below 30%. No framework supports controlled revision of what agents know. We build the systems that close these gaps.

### Agentic systems

| Program | Systems | What they deliver |
|---|---|---|
| **Governed memory and knowledge** | [MemState](https://github.com/CoDS-GCS/MemState), [Chatty-KG](https://github.com/CoDS-GCS/Chatty-KG) (SIGMOD 2026), [KG-WISE](https://github.com/CoDS-GCS/KG-WISE) (ICDE 2026) | Agent memory that can be revised, and structured recall. Chatty-KG raises F1 from 39 to 80 |
| **Agent harnesses for data** | [ReSequel](https://github.com/CoDS-GCS/ReSequel) (VLDB 2026), [CatDB](https://github.com/CoDS-GCS/CatDB) (VLDB 2025), [RAGvis](https://github.com/google/ragvis) (EMNLP 2025) | LLM output checked against the actual data, not by the LLM itself. ReSequel is up to 16x faster than native PostgreSQL, MySQL, and DuckDB |
| **Agent security** | [OCR-APT](https://github.com/CoDS-GCS/OCR-APT) (CCS 2025), built on [MEGR-APT](https://github.com/CoDS-GCS/MEGR-APT-code) (TIFS 2024) | Attack stories reconstructed from audit logs |
| **Benchmarks** | [MAFBench](https://github.com/CoDS-GCS/MAFBench) (SIGMOD 2027), [Chatty-Gen](https://github.com/CoDS-GCS/Chatty-Gen) (SIGMOD 2025) | Diagnosis of multi-agent frameworks, and dialogue benchmarks for under one dollar |

### Industry impact

- **Google:** teams at Google and Kaggle adopted [KGLiDS](https://github.com/CoDS-GCS/kglids) (ICDE 2024). The follow-on system, [RAGvis](https://github.com/google/ragvis), was built with Google researchers and is released in Google's GitHub organization.
- **R&D partners:** IBM Research, National Research Council Canada, National Bank of Canada, RBC Borealis AI, and Qohash.
- **MIT CSAIL:** technical lead at QCRI on three joint projects, E-Store, Data Civilizer, and Solid, with Michael Stonebraker, Samuel Madden, and Tim Berners-Lee.
- **Funding:** research programs of CAD 2.8M, with agent research funded through 2030 by NSERC.
- **Talent:** graduates now at Verily, IBM, Snowflake, National Bank of Canada, and Mila.

### Community leadership

- General Co-Chair, IEEE ICDE 2026
- Demonstration PC Co-Chair, VLDB 2027
- Editor, ACM SIGMOD Blog
- Lead of the Agentic Systems session, Dagstuhl Seminar 26161

### Work with us

I welcome R&D partnerships, joint proposals, and invited talks on agent memory, agent harnesses, and agent security. Contact me through my [website](https://www.emansour.com) or [LinkedIn](https://www.linkedin.com/in/emansour).

[Google Scholar](https://scholar.google.com/citations?user=dqgckDgAAAAJ) | [ORCID](https://orcid.org/0000-0001-6851-6351) | [All repositories](https://github.com/CoDS-GCS)
