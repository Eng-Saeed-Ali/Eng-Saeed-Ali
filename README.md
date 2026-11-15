# Saeed Ali (سعيد علي)

**Computer Engineering Undergraduate (ERU) · Systems & Backend Architecture · Applied Edge AI Researcher**  
📍 New Cairo, Egypt · [LinkedIn](https://www.linkedin.com/in/eng-saeed-ali) · [saeed.ali.saeed261@gmail.com](mailto:saeed.ali.saeed261@gmail.com)

---

### Engineering Focus & Core Design Principles

I design and build deterministic software systems in **Modern C++ (C++17/20)** and **Python (3.12–3.14)** grounded in hardware-level memory awareness, explicit boundary validation, and automated mathematical verification:

- **Deterministic Core vs. Probabilistic Perimeter (`AI Capability ≠ AI Authority`):** Untrusted external inputs (JSON webhooks, OCR/LLM extractions, raw wire packets) are quarantined at a strict 4-stage boundary gate (`<= 4 MiB` byte cap, $O(n)$ nesting scanner, schema isolation) before entering a side-effect-free functional core.
- **Zero-Float 64-Bit Fixed-Point Arithmetic (`R0.1`):** All physical, financial, and temporal quantities (`kg`, `mm`, `m`, integer cents `¢`, permille `‰`, minutes, `ms`) are computed in exact 64-bit hardware integers with AST-enforced bans on IEEE-754 floats and division (`/`) operators.
- **NASA JPL Power of 10 & TigerStyle Discipline:** Acyclic call graphs (`0` recursion), bounded loops (`<= 60` LOC per function, `>= 2` assertions per function), cache-line-aligned static arenas (`alignas(64)`, zero post-init heap allocation in C++), and `@dataclass(slots=True, frozen=True)` memory layouts in Python.
- **Differential Brute-Force Oracle Verification:** Every combinatorial solver and protocol engine is verified against an independent reference oracle across **1,050 seeded randomized test instances** per repository.

---

### Core Systems Engineering Trilogy (`15,877 LOC` · `258 Test Suites` · `3,150 Oracle Seeds`)

| Repository | Domain & Stack | Core Technical Architecture | Verification |
| :--- | :--- | :--- | :--- |
| **[VectraGate-Core (بَرْزَخ)](https://github.com/Eng-Saeed-Ali/VectraGate-Core)** | **OT/ICS Binary Firewall, Logic-Gate DAG & SIEM**<br>`C++17/20` · `Python 3.14` · `DuckDB 2.0` · `openpyxl` | Header-only `alignas(64) EngineArena` (`0` post-init heap) & 256-slot wait-free `SpscRingBuffer`; bitwise `Modbus TCP` & `MQTT v3.1.1` decoders (`CVE-2026-54410`, `CVE-2026-21888`); Kahn iterative topological sort & branchless bitwise `DAG` interlocks (`AND/OR/XOR/NOT/NAND/NOR`); Nygard 3-state circuit breaker, fencing tokens & multi-block `RFC 7693 BLAKE2b-64` chain. | **`104 / 104` tests**<br>`FF-1..FF-9`<br>`1,050/1,050` 3-Way `C++ == Python == Oracle` |
| **[Qistas-Core (قِسْطَاس)](https://github.com/Eng-Saeed-Ali/Qistas-Core)** | **Bilingual Financial Reconciliation & Double-Entry Ledger**<br>`Python 3.14` · `DuckDB 2.0` · `openpyxl` | 5-stage Arabic/English `NFKC` & Bidi normalizer (decomposing `Presentation Forms-B` Lam-Alef `ﻻ/ﻷ`, stripping `Mn/Cf`, converting Eastern/Persian digits); 4-pass matching funnel with iterative explicit-stack Branch-and-Bound `Subset-Sum` (`2..4` invoices); 5-account double-entry ledger (`∑ Debits == ∑ Credits`), `BLAKE2b-64` chain & `CWE-1236`-safe live `=SUM(...)` `.xlsx` exporter. | **`110 / 110` tests**<br>`FF-1..FF-8`<br>`1,050/1,050` Oracle Parity |
| **[OptiFreight-Core](https://github.com/Eng-Saeed-Ali/OptiFreight-Core)** | **Multi-Stop LTL Freight Dispatcher & Physics Optimizer**<br>`Python 3.14` (`100% Stdlib` · `0` External Deps) | Dual deterministic all-pairs `Dijkstra` road network; Event-Space Best-First `Branch-and-Bound` with admissible co-loading upper bounds & exact-tachograph Pareto dominance; $O(1)$ persistent `RouteStep.prev` DAG; doubled-coordinate lever-arm drive-axle torque (`11.5t` EU limit & `EC-B` diminishing-load trap), 3D pallet stackability, rear-door `LIFO` stack & `EU 561/2006` digital tachograph FSM. | **`44 / 44` tests**<br>`FF-1..FF-4b`<br>`1,050/1,050` DFS Oracle Parity |

---

### Academic Research & Publications (Mentored by Prof. Dr. Wael Badawy)

- **Grounded Edge Cybersecurity with Small Language Models (First Author — IEEE ICCI 2026, Paper ID #79):** Evaluated quantized edge SLMs (`Llama-3.2-3B` & `Dolphin3-Cyber-8B`) with dense `MITRE ATT&CK Mobile v19.2` RAG (`1.000 Recall@5`) within a `4.56 GB` VRAM envelope; designed a deterministic AST/Regex policy validator reducing executed unsafe actions from `95.0%` to **`0.0%`**.
- **Retrieval-Augmented Spatial Grounding for Open-World Visual Geolocation (First Author — Under Review at Springer Nature):** Architected an asymmetric CPU–GPU pipeline (`GeoCLIP ViT` on CPU AVX-512 + `Llama-3.2-3B` on GPU within `4.14 GB` VRAM) across 625 OpenStreetMap perturbation trials, identifying the 10-km context-poisoning cliff ($\tau_P = 10\text{ km}$).
- **Evidence Sufficiency & Parametric Fallback in Edge SLMs (First Author — Under Review at Elsevier *Information Fusion*):** Formulated a cross-domain segmented regression meta-framework across $N = 195$ edge-reasoning task instances establishing the universal evidence saturation change-point ($\tau_E = 0.6500$).

---

### Technical Arsenal

- **Languages & Core Systems:** Modern C++ (`C++17/20`, Static Arenas, Lock-Free SPSC Ring Buffers, Win32/POSIX IPC), Python `3.14` (`AsyncIO`, `FastAPI`, `StrEnum`, Slotted Dataclasses, AST Verification), SQL (`DuckDB 2.0 LTS`, `SQLite WAL/FTS5`, `PostgreSQL`), x86 Assembly (`Intel 8086`), MQL5/MQL4.
- **Algorithms & Verification:** Graph Algorithms (`Dijkstra`, `Kahn Topological Sort`, `DAG` Evaluators), Combinatorial Optimization (`Branch-and-Bound`, `Subset-Sum`, `Pareto Dominance`), Property-Based & Differential Oracle Testing (`pytest`, `Hypothesis`, `Astral ruff & ty`).
- **Protocols, Security & Observability:** Binary Wire Protocols (`Modbus TCP`, `MQTT v3.1.1`), TLS Fingerprint Impersonation (`curl_cffi`), Cryptographic Audit Chains (`RFC 7693 BLAKE2b-64`), `OWASP CWE-1236` Defense, `Prometheus` & `Grafana`.
