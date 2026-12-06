<p align="center">
  <img src="assets/profile_hero_animated.svg" width="100%" alt="Saeed Ali Systems Architecture HUD"/>
</p>

<p align="center">
  <a href="https://eng-saeed-ali.github.io/Qawam-Studio/">
    <img src="https://img.shields.io/badge/Live%20Interactive%20CPQ%20Demo-Qawam--Studio-10B981?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Interactive CPQ Demo — Qawam-Studio"/>
  </a>
  <a href="https://www.linkedin.com/in/eng-saeed-ali">
    <img src="https://img.shields.io/badge/LinkedIn-Eng--Saeed--Ali-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:saeed.ali.saeed261@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-saeed.ali.saeed261%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali">
    <img src="https://img.shields.io/badge/GitHub-%40Eng--Saeed--Ali-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <img src="https://img.shields.io/badge/Client%20Delivery-5.0%20%2F%205.0%20%E2%98%85%20%C2%B7%20100%25%20On--Time-10B981?style=for-the-badge" alt="5.0 Star Production Record"/>
  <img src="https://img.shields.io/badge/Location-New%20Cairo%2C%20Egypt-F59E0B?style=for-the-badge" alt="Location New Cairo Egypt"/>
</p>

---

## ⚡ The 2026 Deterministic Flagship Trilogy (Built from Zero)

> **Core Systems Thesis (`AI Capability ≠ AI Authority`):** Untrusted external inputs—raw OT wire packets, Arabic/English PDF/OCR invoices, and freight tender webhooks—never touch business invariants directly. Every flagship quarantines intake behind a strict **4-stage zero-float boundary gate**, computes exclusively inside **64-bit hardware integer arithmetic (`R0.1`)**, enforces **NASA JPL Power of 10 & TigerStyle** invariants, and proves bit-exact correctness against an independent **unpruned Brute-Force Oracle across `1,050` seeded instances per engine (`3,150 / 3,150` total)**.

---

### 🛡️ 1. [VectraGate-Core (بَرْزَخ)](https://github.com/Eng-Saeed-Ali/VectraGate-Core) — OT/ICS Protocol Firewall & Logic-Gate DAG Interlock Engine

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%2B17%2F20%20%26%20Python%203.14-06B6D4?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++17/20 and Python 3.14"/>
  <img src="https://img.shields.io/badge/Code%20LOC-6%2C042%20LOC%20(Src%2BTests)-0284C7?style=for-the-badge" alt="6,042 Code LOC"/>
  <img src="https://img.shields.io/badge/Tests%20Passing-104%20%2F%20104%20%2B%20FF--1..FF--9-10B981?style=for-the-badge" alt="104 Tests Passing"/>
  <img src="https://img.shields.io/badge/Oracle%20Parity-1%2C050%20%2F%201%2C050%203--Way-34D399?style=for-the-badge" alt="1,050/1,050 3-Way Parity"/>
  <a href="https://github.com/Eng-Saeed-Ali/VectraGate-Core/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/Release-v1.0.0-F59E0B?style=for-the-badge" alt="Release v1.0.0"/>
  </a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Eng-Saeed-Ali/VectraGate-Core/main/assets/vectragate_hero_banner.png" width="100%" alt="VectraGate-Core Hero Banner"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Eng-Saeed-Ali/VectraGate-Core/main/assets/protocol_dag_interlock.svg" width="100%" alt="VectraGate-Core Protocol Anatomy, DAG Interlock and Circuit Breaker"/>
</p>

- **Real-World OT/ICS Problem Solved:** Hardens Programmable Logic Controllers (PLCs) against malformed industrial frames and unsafe multi-register state transitions by decoding **Modbus TCP (`MBAP`)** and **MQTT v3.1.1 (`PUBLISH`)** wire bytes—blocking **`CVE-2026-54410`** length underflows/overflows, **`CVE-2026-21888`** 5-byte/overlong varint exploits, **`CVE-2026-25627`** framing/wildcard injections, and hazardous actuator states before PLC execution.
- **Silicon & Memory Mechanics:** Header-only native **C++17/20** core (`src/cpp/vectragate_core.hpp`) engineered with `alignas(64)` cache-line structures (`EngineArena`, `DagNodePod`, `SourceSecurityPod`, `PacketEventPod`), **zero post-init heap allocation**, a wait-free 256-slot **`SpscRingBuffer`**, Kahn iterative topological sorting (`0` recursion), branchless bitwise DAG evaluation (`-(int64_t)(cond)`), and atomic scratchpad trial-write rollback.
- **Security & Boundary Defenses:** Quarantines untrusted `vectragate.bundle/v1` JSON payloads behind a **4-stage `<= 4 MiB` depth-8 boundary gate**, enforces **Kleppmann monotonic fencing tokens** (`REPLAY_ATTACK_BLOCKED`), sliding-window integer rate limiting, a **Nygard 3-state circuit breaker** (`CLOSED` / `OPEN` / `HALF_OPEN`), multi-block **`RFC 7693 BLAKE2b-64`** hash chains, in-memory **`DuckDB 2.0` SIEM SQL views**, and **`OWASP 2026 CWE-1236`** formula-neutralized `.xlsx` reports via atomic `.tmp_` + `os.fsync` + `os.replace`.
- **Verification Proof:** Passes **`104 / 104`** automated tests (`pytest -v`), enforces **`FF-1`–`FF-9`** AST & C++ source gates, compiles cleanly under `g++ -std=c++17 -O3 -Wall -Wextra -Wpedantic -Werror`, and proves **bit-for-bit 3-way parity (`Native C++ Binary == Python Core == Independent Oracle`)** across **`1,050 / 1,050`** randomized seeded scenarios.

<p align="center">
  <a href="https://github.com/Eng-Saeed-Ali/VectraGate-Core">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80%20Explore%20Repository-VectraGate--Core-0F172A?style=for-the-badge&logo=github" alt="Explore VectraGate-Core Repository"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/VectraGate-Core/blob/main/BLUEPRINT.md">
    <img src="https://img.shields.io/badge/%F0%9F%93%90%20Architecture%20Blueprint-BLUEPRINT.md-06B6D4?style=for-the-badge" alt="VectraGate-Core Architecture Blueprint"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/VectraGate-Core/blob/main/SPEC.md">
    <img src="https://img.shields.io/badge/%F0%9F%93%9C%20Normative%20Spec-SPEC.md-10B981?style=for-the-badge" alt="VectraGate-Core Normative Spec"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/VectraGate-Core/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/%F0%9F%8F%B7%EF%B8%8F%20Release%20v1.0.0-Verified-F59E0B?style=for-the-badge" alt="VectraGate-Core Release v1.0.0"/>
  </a>
</p>

---

### ⚖️ 2. [Qistas-Core (قِسْطَاس)](https://github.com/Eng-Saeed-Ali/Qistas-Core) — Bilingual Financial Reconciliation & Double-Entry Verification Engine

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python%203.14%20(Zero--Float)-10B981?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.14 Zero-Float"/>
  <img src="https://img.shields.io/badge/Code%20LOC-3%2C641%20LOC%20(Src%2BTests)-059669?style=for-the-badge" alt="3,641 Code LOC"/>
  <img src="https://img.shields.io/badge/Tests%20Passing-110%20%2F%20110%20%2B%20FF--1..FF--8-10B981?style=for-the-badge" alt="110 Tests Passing"/>
  <img src="https://img.shields.io/badge/Oracle%20Parity-1%2C050%20%2F%201%2C050%20Seeds-34D399?style=for-the-badge" alt="1,050/1,050 Oracle Parity"/>
  <a href="https://github.com/Eng-Saeed-Ali/Qistas-Core/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/Release-v1.0.0-F59E0B?style=for-the-badge" alt="Release v1.0.0"/>
  </a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Eng-Saeed-Ali/Qistas-Core/main/assets/qistas_hero_banner.png" width="100%" alt="Qistas-Core Hero Banner"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Eng-Saeed-Ali/Qistas-Core/main/assets/reconciliation_ledger_flow.svg" width="100%" alt="Qistas-Core Bilingual Normalization, 4-Pass Funnel and Double-Entry Ledger Flow"/>
</p>

- **Real-World FinTech Problem Solved:** Eliminates silent Arabic/English OCR reconciliation failures and float rounding drift across MENA payment rails (InstaPay, Fawry, Paymob, Kashier, wire transfers) via a **5-stage Unicode `NFKC` & Bidi canonicalizer** decomposing Presentation Forms-B Lam-Alef (`ﻻ/ﻷ`), stripping `Mn`/`Cf` controls and Tatweel, and unifying Eastern/Persian numerals (`٠-٩`/`۰-۹`) to ASCII digits.
- **Silicon & Algorithmic Mechanics:** Computes exclusively in exact **64-bit integer `cents` and `permille` (`R0.1` / `R0.2`)** with ceiling fee bounds (`ceil_div`), packs all **11 domain value objects** in `@dataclass(slots=True, frozen=True)` memory layouts, and resolves multi-invoice lump-sum settlements (`2..4` invoices) via an iterative explicit-stack **Branch-and-Bound `Subset-Sum` solver** bounded to `10,000` expansions (`0` recursion).
- **Security & Double-Entry Defenses:** Enforces **TigerStyle Double-Entry Conservation (`∑ Debits == ∑ Credits`)** across a **5-account general ledger** for all `9` `MatchKind` outcomes, quarantines untrusted `qistas.bundle/v1` JSON via a **4-stage `<= 4 MiB` depth-8 gate** (`parse_float=str` trap + row-level `RecordRejection`), seals every match into a **`BLAKE2b-64`** audit chain, and exports **`CWE-1236`-hardened `.xlsx`** workbooks with live `=SUM(...)` summary rows + **`DuckDB 2.0`** OLAP summaries.
- **Verification Proof:** Passes **`110 / 110`** automated tests (`pytest -v`), clears **`FF-1`–`FF-8`** AST fitness gates (`0` floats, `0` `/` division, `0` recursion, `<= 60` LOC/fn, `>= 2` assertions/fn) with **`0` `ruff` or `ty` errors**, and matches the independent `itertools.combinations` Brute-Force Oracle across **`1,050 / 1,050`** seeded batches.

<p align="center">
  <a href="https://github.com/Eng-Saeed-Ali/Qistas-Core">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80%20Explore%20Repository-Qistas--Core-0F172A?style=for-the-badge&logo=github" alt="Explore Qistas-Core Repository"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/Qistas-Core/blob/main/BLUEPRINT.md">
    <img src="https://img.shields.io/badge/%F0%9F%93%90%20Architecture%20Blueprint-BLUEPRINT.md-06B6D4?style=for-the-badge" alt="Qistas-Core Architecture Blueprint"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/Qistas-Core/blob/main/SPEC.md">
    <img src="https://img.shields.io/badge/%F0%9F%93%9C%20Normative%20Spec-SPEC.md-10B981?style=for-the-badge" alt="Qistas-Core Normative Spec"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/Qistas-Core/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/%F0%9F%8F%B7%EF%B8%8F%20Release%20v1.0.0-Verified-F59E0B?style=for-the-badge" alt="Qistas-Core Release v1.0.0"/>
  </a>
</p>

---

### 🚛 3. [OptiFreight-Core](https://github.com/Eng-Saeed-Ali/OptiFreight-Core) — Multi-Stop LTL Freight Dispatcher & 3D Axle-Physics Optimizer

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python%203.14%20(100%25%20Stdlib%20%C2%B7%200%20Deps)-F59E0B?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.14 100% Stdlib Zero Dependencies"/>
  <img src="https://img.shields.io/badge/Code%20LOC-2%2C248%20LOC%20(Src%2BTests)-D97706?style=for-the-badge" alt="2,248 Code LOC"/>
  <img src="https://img.shields.io/badge/Tests%20Passing-44%20%2F%2044%20%2B%20FF--1..FF--4b-10B981?style=for-the-badge" alt="44 Tests Passing"/>
  <img src="https://img.shields.io/badge/Oracle%20Parity-1%2C050%20%2F%201%2C050%20DFS-34D399?style=for-the-badge" alt="1,050/1,050 DFS Oracle Parity"/>
  <a href="https://github.com/Eng-Saeed-Ali/OptiFreight-Core/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/Release-v1.0.0-F59E0B?style=for-the-badge" alt="Release v1.0.0"/>
  </a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Eng-Saeed-Ali/OptiFreight-Core/main/assets/optifreight_hero_banner.png" width="100%" alt="OptiFreight-Core Hero Banner"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Eng-Saeed-Ali/OptiFreight-Core/main/assets/trailer_axle_lifo_physics.svg" width="100%" alt="OptiFreight-Core Semi-Trailer Lever-Arm Axle Physics and LIFO Stack"/>
</p>

- **Real-World Logistics & Physics Problem Solved:** Solves multi-stop European LTL dispatch in **100% Python Standard Library (`0` external runtime dependencies)**, preventing the **`EC-B` diminishing-load axle overload trap** (`11,500 kg` EU tractor drive-axle limit triggered when unloading rear pallets), enforcing 3D pallet stackability (`MEGA` `3,000 mm` / `STANDARD_TILT` `2,700 mm`), rear-door **`LIFO`** bed contiguity, permanent `ADR_HAZMAT` contamination taint (`EC-C`), and **`EU Reg (EC) 561/2006`** tachograph FSM breaks/rests.
- **Silicon & Algorithmic Mechanics:** Uses **64-bit fixed-point integers (`kg`, `mm`, `m`, `¢`, `min`, `‰`)**, dual deterministic all-pairs **`Dijkstra`** shortest-path graphs, **Event-Space Best-First `Branch-and-Bound`** with admissible co-loading upper bounds (`A1`) and exact-tachograph `R0.5` lexicographic Pareto dominance (`A2`, `A10`), and **`O(1)` persistent `RouteStep.prev` DAG** nodes across `10` `@dataclass(slots=True, frozen=True)` structures (`0` `__dict__` overhead).
- **Security & Boundary Defenses:** Enforces **Parse, Don't Validate (`F1`)** regex & type checks (`type(v) is int` blocking Python `bool`-as-`int` spoofing), quarantines external `optifreight.bundle/v1` JSON via a **4-stage `<= 4 MiB` depth-8 boundary gate** rejecting lone UTF-16 surrogates, floats, extra keys, and unhashable IDs into isolated `OfferRejection` records, and validates profit floors via cross-multiplication (`0` division).
- **Verification Proof:** Passes **`44 / 44`** unit, regression, and boundary tests locking **`13` subtle solver/intake defects (`A1`–`A13`)**, enforces **`FF-1`–`FF-4b`** AST zero-float/zero-division & `PYTHONHASHSEED` invariance gates, and proves **`1,050 / 1,050`** bit-exact optimality against an unpruned Brute-Force DFS Oracle.

<p align="center">
  <a href="https://github.com/Eng-Saeed-Ali/OptiFreight-Core">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80%20Explore%20Repository-OptiFreight--Core-0F172A?style=for-the-badge&logo=github" alt="Explore OptiFreight-Core Repository"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/OptiFreight-Core/blob/main/BLUEPRINT.md">
    <img src="https://img.shields.io/badge/%F0%9F%93%90%20Architecture%20Blueprint-BLUEPRINT.md-06B6D4?style=for-the-badge" alt="OptiFreight-Core Architecture Blueprint"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/OptiFreight-Core/blob/main/SPEC.md">
    <img src="https://img.shields.io/badge/%F0%9F%93%9C%20Normative%20Spec-SPEC.md-10B981?style=for-the-badge" alt="OptiFreight-Core Normative Spec"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/OptiFreight-Core/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/%F0%9F%8F%B7%EF%B8%8F%20Release%20v1.0.0-Verified-F59E0B?style=for-the-badge" alt="OptiFreight-Core Release v1.0.0"/>
  </a>
</p>

---

### 🎨 4. [Qawam-Studio (قَوَام استوديو)](https://github.com/Eng-Saeed-Ali/Qawam-Studio) — Multi-Vertical RTL/LTR Commerce & Zero-Float 2D-Nesting CPQ Suite

<p align="center">
  <img src="https://img.shields.io/badge/Stack-HTML5%20%C2%B7%20CSS3%20%C2%B7%20Vanilla%20JS%20(0%20Deps)-06B6D4?style=for-the-badge&logo=javascript&logoColor=white" alt="HTML5 CSS3 Vanilla JS Zero Dependencies"/>
  <img src="https://img.shields.io/badge/Code%20LOC-5%2C285%20LOC%20(App%2BVerifier)-0284C7?style=for-the-badge" alt="5,285 Code LOC"/>
  <img src="https://img.shields.io/badge/QA-0%20Impeccable%20%C2%B7%20100%25%20Playwright%20PASS-10B981?style=for-the-badge" alt="0 Impeccable Findings and 100% Playwright E2E PASS"/>
  <a href="https://eng-saeed-ali.github.io/Qawam-Studio/">
    <img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-059669?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo on GitHub Pages"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/Qawam-Studio/releases/tag/v1.1.0">
    <img src="https://img.shields.io/badge/Release-v1.1.0-F59E0B?style=for-the-badge" alt="Release v1.1.0"/>
  </a>
</p>

<p align="center">
  <a href="https://eng-saeed-ali.github.io/Qawam-Studio/">
    <img src="assets/qawam_studio_showcase.png" width="100%" alt="Qawam-Studio Multi-Vertical RTL/LTR Commerce and 2D-Nesting CPQ Showcase"/>
  </a>
</p>

- **Real-World Commercial Problem Solved:** Unifies three distinct bilingual (`RTL/LTR`) commercial verticals in one zero-bundler web platform—**`RAWNAQ`** (luxury laser-engraving atelier), **`MIQYAS`** (illuminated signage & millimeter-exact `0 deg / 90 deg` 2D sheet/roll cutting-waste CPQ lab), and **`MADAR`** (B2B hardware spec comparator & wholesale tier tender builder)—eliminating SaaS overhead, floating-point pricing drift, and manual quoting delays.
- **CPQ & Frontend Mechanics:** Engineered in **`5,285` code LOC** across zero-dependency `HTML5`, `CSS3`, Vanilla `ES6+` JavaScript, and a Python Playwright verifier (`verify_qawam.py`), featuring live Desktop/Mobile App viewport switching, interactive SVG LED glow and compound `<path>` 2D sheet/roll nesting layouts, and consolidated integer `SAR` + `15% VAT` `@media print` A4/PDF proforma tax invoices.
- **Design System & Accessibility Craft:** Built on calibrated `2+1` WCAG AA color tokens (primary CTA contrast **`5.94:1`–`7.08:1`**), clean native Arabic RTL typography (`letter-spacing: 0`), responsive Desktop (`1440x900`) and Mobile (`390x844`) viewports, and `14` studio product visuals with zero horizontal overflow.
- **Verification Proof:** Cleared **`0` `impeccable detect` findings** across all `6` Desktop and Mobile passes and achieved **`100%` headless Chrome Playwright E2E `PASS`** (`0` console, page, or network errors), deployed live via GitHub Pages (`HTTP 200`).

<p align="center">
  <a href="https://eng-saeed-ali.github.io/Qawam-Studio/">
    <img src="https://img.shields.io/badge/%F0%9F%8C%90%20Launch%20Live%20CPQ-Qawam--Studio-10B981?style=for-the-badge&logo=githubpages&logoColor=white" alt="Launch Live Qawam-Studio CPQ Demo"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/Qawam-Studio">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80%20Explore%20Repository-Qawam--Studio-0F172A?style=for-the-badge&logo=github" alt="Explore Qawam-Studio Repository"/>
  </a>
  <a href="https://github.com/Eng-Saeed-Ali/Qawam-Studio/releases/tag/v1.1.0">
    <img src="https://img.shields.io/badge/%F0%9F%8F%B7%EF%B8%8F%20Release%20v1.1.0-Verified-F59E0B?style=for-the-badge" alt="Qawam-Studio Release v1.1.0"/>
  </a>
</p>

---

## 🛡️ Engineering Doctrine & Production Track Record

<p align="center">
  <img src="assets/production_architecture_hud.svg" width="100%" alt="Engineering Doctrine and Production Track Record HUD"/>
</p>

| System / Repository | Engineering Domain & Stack | Silicon, Security & Operational Guarantees | Verification & Delivery |
| :--- | :--- | :--- | :--- |
| **[VectraGate-Core (بَرْزَخ)](https://github.com/Eng-Saeed-Ali/VectraGate-Core)** | **OT/ICS Binary Firewall & DAG Interlock**<br>`C++17/20` · `Python 3.14` · `DuckDB 2.0` · `OpenPyXL` | `alignas(64)` zero-heap arena, 256-slot wait-free `SpscRingBuffer`, Modbus/MQTT CVE decoders, Kahn DAG rollback, Nygard breaker & `BLAKE2b-64` chain | `104 / 104` tests · `FF-1..FF-9`<br>`1,050 / 1,050` 3-Way Parity (`v1.0.0`) |
| **[Qistas-Core (قِسْطَاس)](https://github.com/Eng-Saeed-Ali/Qistas-Core)** | **Bilingual FinTech Reconciliation & Ledger**<br>`Python 3.14` · `DuckDB 2.0` · `OpenPyXL` | 5-stage Arabic/English `NFKC` normalizer, iterative B&B `Subset-Sum`, 5-account double-entry conservation, `CWE-1236` `.xlsx` & `BLAKE2b-64` chain | `110 / 110` tests · `FF-1..FF-8`<br>`1,050 / 1,050` Oracle Parity (`v1.0.0`) |
| **[OptiFreight-Core](https://github.com/Eng-Saeed-Ali/OptiFreight-Core)** | **3D LTL Freight & Axle-Physics Optimizer**<br>`Python 3.14` (`100% Stdlib` · `0` External Deps) | Dual `Dijkstra`, Event-Space B&B, `O(1)` persistent `RouteStep.prev` DAG, `11.5t` lever-arm drive-axle physics, `LIFO` & `EU 561/2006` tachograph FSM | `44 / 44` tests · `FF-1..FF-4b`<br>`1,050 / 1,050` DFS Parity (`v1.0.0`) |
| **[Qawam-Studio (قَوَام)](https://github.com/Eng-Saeed-Ali/Qawam-Studio)** | **Multi-Vertical RTL/LTR Commerce & 2D-Nesting CPQ**<br>`HTML5` · `CSS3` · `Vanilla JS` (`0` Deps) · `Playwright` | 3 distinct bilingual storefronts (`RAWNAQ` / `MIQYAS` / `MADAR`), `0 deg / 90 deg` 2D sheet/roll nesting CPQ, integer `SAR` + `15% VAT` `@media print` invoices & WCAG AA (`5.94:1–7.08:1`) | `5,285` code LOC · `0` `impeccable`<br>Playwright E2E `PASS` · [Live Demo](https://eng-saeed-ali.github.io/Qawam-Studio/) (`v1.1.0`) |
| **[Enterprise-Trade-Copier-Fleet](https://github.com/Eng-Saeed-Ali/Enterprise-Trade-Copier-Fleet)** | **Kernel IPC & Multi-Terminal Fleet**<br>`MQL5/MQL4` · `C++` · `Win32 Registry` · `PowerShell` | Bypassed Windows Server `win32k.sys` `65,536` GDI handle ceiling via Desktop Heap tuning & `< 0.1ms` Shared-Memory `FILE_COMMON` IPC (`< 10%` CPU across `53` active terminals) | Production Fleet Deployed<br>`5.0 ★` Verified Client Delivery |
| **[Amz-Hunt](https://github.com/Eng-Saeed-Ali/Amz-Hunt)** | **Anti-Bot Telemetry & Observability**<br>`Python AsyncIO` · `curl_cffi` · `aiosqlite` · `Prometheus` · `Grafana` | Hexagonal `AsyncIO` pipeline with Chrome 124 `TLS 1.3 JA3/JA4` impersonation, zero-budget real-time deal detection, Docker stack, `Prometheus` & 10-panel `Grafana` | `7 / 7` Phases Complete<br>Real-Time Alerting & Metrics |
| **[Enterprise-IoT-Edge-Mesh-System](https://github.com/Eng-Saeed-Ali/Enterprise-IoT-Edge-Mesh-System)** | **Decentralized Industrial Edge Mesh**<br>`ESP32 FreeRTOS` · `C++ painlessMesh` · `Python` · `Firebase` | Non-blocking hardware-ISR `painlessMesh` sensor/actuator nodes (OLED, RFID access lockdown, DHT22/MQ-135 gas alerts) + Python serial SSL/TLS cloud offload gateway | Zero-Blocking Firmware<br>Multi-Node Mesh & Cloud Bridge |

---

## 🧰 Categorized Systems & Toolchain Arsenal

<p align="center">
  <strong>Core Languages &amp; Low-Level Systems</strong><br/>
  <img src="https://img.shields.io/badge/C%2B%2B17%2F20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++17/20"/>
  <img src="https://img.shields.io/badge/Python%203.14-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.14"/>
  <img src="https://img.shields.io/badge/x86--64%20Assembly-0F172A?style=for-the-badge&logo=intel&logoColor=38BDF8" alt="x86-64 Assembly"/>
  <img src="https://img.shields.io/badge/SQL-0284C7?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell"/>
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"/>
</p>

<p align="center">
  <strong>Data Engines, Storage &amp; Executive Reporting</strong><br/>
  <img src="https://img.shields.io/badge/DuckDB%202.0%20LTS-FFF000?style=for-the-badge&logo=duckdb&logoColor=0F172A" alt="DuckDB 2.0 LTS"/>
  <img src="https://img.shields.io/badge/SQLite%20WAL%20%2F%20FTS5-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite WAL / FTS5"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/OpenPyXL%20(.xlsx)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="OpenPyXL .xlsx"/>
  <img src="https://img.shields.io/badge/JSON%20Schema-1E293B?style=for-the-badge&logo=json&logoColor=FBBF24" alt="JSON Schema"/>
</p>

<p align="center">
  <strong>Industrial Protocols, Security &amp; Static Governance</strong><br/>
  <img src="https://img.shields.io/badge/Modbus%20TCP-06B6D4?style=for-the-badge" alt="Modbus TCP"/>
  <img src="https://img.shields.io/badge/MQTT%20v3.1.1-660066?style=for-the-badge&logo=mqtt&logoColor=white" alt="MQTT v3.1.1"/>
  <img src="https://img.shields.io/badge/BLAKE2b--64-10B981?style=for-the-badge" alt="BLAKE2b-64"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest"/>
  <img src="https://img.shields.io/badge/Astral%20Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=0F172A" alt="Astral Ruff"/>
  <img src="https://img.shields.io/badge/Astral%20ty-7C3AED?style=for-the-badge" alt="Astral ty"/>
  <img src="https://img.shields.io/badge/GNU%20objdump%20%26%20GDB-334155?style=for-the-badge&logo=gnu&logoColor=white" alt="GNU objdump and GDB"/>
</p>

<p align="center">
  <strong>High-Concurrency Backends, IoT &amp; Observability</strong><br/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/AsyncIO-2563EB?style=for-the-badge&logo=python&logoColor=white" alt="AsyncIO"/>
  <img src="https://img.shields.io/badge/ESP32%20FreeRTOS-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32 FreeRTOS"/>
  <img src="https://img.shields.io/badge/Windows%20Server%20IPC-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server IPC"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"/>
  <img src="https://img.shields.io/badge/Git%20%26%20GitHub%20CLI-181717?style=for-the-badge&logo=github&logoColor=white" alt="Git and GitHub CLI"/>
</p>
