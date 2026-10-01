<div align="center">

<img src="assets/header.svg" width="100%" alt="Cody Churchwell — Systems Architect, High-Performance Computing & GPU Researcher"/>

<br/>

Systems Architect & High-Performance Computing (HPC) Researcher specializing in GPU kernel acceleration<br/>
for operational weather and physics models, distributed AI agent architectures, and autonomous infrastructure.<br/>
Founder & CTO at **[Sentinel Owl Technologies](https://sentinelowl.org)** · Architect of **[Phosphor OS](https://phosphor-os.org)**.

<br/>

[![Website](https://img.shields.io/badge/sentinelowl.org-0a0e14?style=flat-square&logo=firefox&logoColor=d4a017)](https://sentinelowl.org)&nbsp;&nbsp;
[![Phosphor OS](https://img.shields.io/badge/phosphor--os.org-0a0e14?style=flat-square&logoColor=4ade80&color=0a0e14)](https://phosphor-os.org)&nbsp;&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a0e14?style=flat-square&logo=linkedin&logoColor=d4a017)](https://www.linkedin.com/in/cody-churchwell-69570522a)&nbsp;&nbsp;
[![Email](https://img.shields.io/badge/cto@sentinelowl.org-0a0e14?style=flat-square&logo=gmail&logoColor=d4a017)](mailto:cto@sentinelowl.org)&nbsp;&nbsp;
<img src="https://komarev.com/ghpvc/?username=consigcody94&style=flat-square&color=d4a017&labelColor=0a0e14" alt="profile views"/>

<br/><br/>

<samp>[ 00 · BENCHMARKS ](#00-benchmarks) &nbsp;·&nbsp; [ 01 · GPU / HPC ](#01-high-performance-computing) &nbsp;·&nbsp; [ 02 · CHALLENGES ](#02-engineering-challenges) &nbsp;·&nbsp; [ 03 · PHOSPHOR OS ](#03-phosphor-os) &nbsp;·&nbsp; [ 04 · AI & AGENTS ](#04-ai--agent-infrastructure) &nbsp;·&nbsp; [ 05 · RESEARCH ](#05-computational-research) &nbsp;·&nbsp; [ 06 · STACK ](#06-production-stack)</samp>

</div>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

> [!NOTE]
> **Active Focus** — GPU-accelerating operational NOAA Earth-system kernels on NVIDIA Blackwell (`sm_120`), engineering distributed multi-agent consensus protocols, and operating enterprise compliance and cybersecurity platforms under the Sentinel Owl umbrella.

<br/>

## 00 Benchmarks

> *Empirically validated performance metrics with reproduction evidence and open-source benchmarks.*

```
16.8×  ──  WAVEWATCH III GPU speedup — first GPU parallelization of WW3 DIA
  33×  ──  Compression of RRTMGP gas optics via Tucker tensor decomposition
3.10×  ──  Verified speedup on rte-rrtmgp parallel prefix scan (CRTM 6/6 pass)
109 GB/s ── GSI ensemble memory throughput achieved in operational pipelines
   16  ──  Verified GPU kernels authored across 10+ NOAA open-source repos
7958+  ──  Combinatorial text structures resolved in 841-character palindrome matrix
    8  ──  Production enterprise software platforms unified under Phosphor OS
```

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 01 High-Performance Computing

> *Accelerating core operational atmospheric, oceanographic, and numerical weather prediction pipelines on modern GPU hardware.*

<table>
<tr>
<td width="50%" valign="top">

### [`ww3-dia-gpu`](https://github.com/consigcody94/ww3-dia-gpu)
![CUDA](https://img.shields.io/badge/CUDA-0a0e14?style=flat-square&logo=nvidia&logoColor=4ade80) ![speedup](https://img.shields.io/badge/speedup-16.8×-0a0e14?style=flat-square&labelColor=0a0e14&color=4ade80)

First GPU parallelization of the WAVEWATCH III **Discrete Interaction Approximation (DIA)** — the nonlinear wave-wave term at the computational core of operational wave forecasting.

</td>
<td width="50%" valign="top">

### [`parallel-prefix-rt`](https://github.com/consigcody94/parallel-prefix-rt)
![CUDA](https://img.shields.io/badge/CUDA-0a0e14?style=flat-square&logo=nvidia&logoColor=4ade80) ![verified](https://img.shields.io/badge/verified-3.10×-0a0e14?style=flat-square&labelColor=0a0e14&color=4ade80)

**3.10× verified speedup** on `rte-rrtmgp`, 6/6 pass rate on CRTM radiative transfer benchmarks, and **109 GB/s** memory throughput on GSI ensemble pipelines.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [`tensor-compressed-kdist`](https://github.com/consigcody94/tensor-compressed-kdist)
![Python](https://img.shields.io/badge/Python-0a0e14?style=flat-square&logo=python&logoColor=d4a017) ![compression](https://img.shields.io/badge/compression-33×-0a0e14?style=flat-square&labelColor=0a0e14&color=4ade80)

**33× data compression** of RRTMGP gas optics lookup tables via Tucker tensor decomposition — establishing high-fidelity memory-efficient atmospheric radiation transport.

</td>
<td width="50%" valign="top">

### [`noaa-gpu-kernels`](https://github.com/consigcody94/noaa-gpu-kernels)
![CUDA](https://img.shields.io/badge/CUDA-0a0e14?style=flat-square&logo=nvidia&logoColor=4ade80) ![kernels](https://img.shields.io/badge/verified-16_kernels-0a0e14?style=flat-square&labelColor=0a0e14&color=4ade80)

**16 verified CUDA kernels** authored across 10+ NOAA repositories, complete with reproduction suites and hardware benchmarking on RTX 5070 (`sm_120`).

</td>
</tr>
</table>

<sub>**Ecosystem Work** &nbsp;›&nbsp; [**noaa-gpu-bench**](https://github.com/consigcody94/noaa-gpu-bench) reproducible, citable GPU benchmark database &nbsp;·&nbsp; [**noaa-oss-validation**](https://github.com/consigcody94/noaa-oss-validation) 40 verified findings, 31 issues, and 12 fix pull requests &nbsp;·&nbsp; [**metar-intelligence-platform**](https://github.com/consigcody94/metar-intelligence-platform) real-time METAR ingestion and parsing platform for weather-station telemetry networks</sub>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 02 Engineering Challenges

> *Applied physics, aerospace dynamics, and mission-critical simulation systems.*

<table>
<tr>
<td width="50%" valign="top">

### [`darpa-lift-challenge`](https://github.com/consigcody94/darpa-lift-challenge)
![Physics](https://img.shields.io/badge/Physics_Engine-0a0e14?style=flat-square&logoColor=4ade80&color=0a0e14) ![Status](https://img.shields.io/badge/VTOL-Heavy--Lift-d4a017?style=flat-square&labelColor=0a0e14)

High-fidelity physics simulation and flight dynamics modeling for heavy-lift VTOL UAVs targeting extreme 4:1 payload-to-weight ratios under variable atmospheric conditions.

</td>
<td width="50%" valign="top">

### [`lunarecycle`](https://github.com/consigcody94/lunarecycle)
![NASA](https://img.shields.io/badge/NASA-LunaRecycle-0a0e14?style=flat-square&logoColor=4ade80&color=0a0e14) ![Challenge](https://img.shields.io/badge/Resource-Recovery-d4a017?style=flat-square&labelColor=0a0e14)

Computational system architecture and material conversion models for the NASA LunaRecycle Challenge, engineering closed-loop solid waste processing on lunar surface missions.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [`bountygrid`](https://github.com/consigcody94/bountygrid)
![Intelligence](https://img.shields.io/badge/Graph_Engine-0a0e14?style=flat-square&logoColor=4ade80&color=0a0e14) ![Grid](https://img.shields.io/badge/Spatial-Intelligence-4ade80?style=flat-square&labelColor=0a0e14)

Geospatial coordination engine and graph-based entity correlation platform designed for high-stakes fugitive manhunt and tactical intelligence operations.

</td>
<td width="50%" valign="top">

### [`ai-energy-grid`](https://github.com/consigcody94/ai-energy-grid)
![Python](https://img.shields.io/badge/Simulation-0a0e14?style=flat-square&logoColor=4ade80&color=0a0e14) ![Grid](https://img.shields.io/badge/Power_Grid-Modeling-d4a017?style=flat-square&labelColor=0a0e14)

Three calibrated energy models evaluating power grid equilibrium, renewable generation intermittency, and dynamic market-clearing algorithms under peak load demand.

</td>
</tr>
</table>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 03 Phosphor OS

> *Enterprise software ecosystem unified under a single architecture. Founded through [Sentinel Owl Technologies](https://sentinelowl.org).*

Each platform operates as an independent production application with dedicated CI/CD pipelines, modern infrastructure, and cross-platform integrations.

<table>
<tr>
<td width="33%" valign="top"><b>OWL</b><br/><sub>Enterprise document intelligence — 3.5M+ pages indexed, cross-referenced entity extraction, and semantic graph search.</sub></td>
<td width="33%" valign="top"><b>SENTINEL</b><br/><sub>AI-assisted penetration testing, vulnerability discovery, and automated security posture management.</sub></td>
<td width="33%" valign="top"><b>OPSPULSE</b><br/><sub>Autonomous IT operations command center — real-time monitoring, anomaly alerts, and incident triage.</sub></td>
</tr>
<tr>
<td valign="top"><b>SITEFORGE</b><br/><sub>High-velocity, performant web platforms and automated deployment engines for small enterprises.</sub></td>
<td valign="top"><b>MOLTENLY</b><br/><sub>Omnichannel content transformation pipeline adapting single source assets into 12 targeted channel formats.</sub></td>
<td valign="top"><b>SHIELDSYNC</b><br/><sub>Continuous compliance automation engine streamlining SOC 2, HIPAA, and CMMC audit readiness.</sub></td>
</tr>
<tr>
<td valign="top"><b>AGENTBOX</b><br/><sub>Declarative runtime and orchestration platform for deterministic, production-grade AI agent workflows.</sub></td>
<td valign="top"><b>SMARTVALUE</b><br/><sub>Intelligent edge telemetry and analytics platform for real-time asset evaluation and monitoring.</sub></td>
<td valign="top"><sub>↳ Unified Protocol<br/>→ <a href="https://phosphor-os.org"><b>phosphor-os.org</b></a></sub></td>
</tr>
</table>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 04 AI & Agent Infrastructure

> *Multi-agent orchestration protocols, Model Context Protocol (MCP) tooling, and neural architecture research.*

| Project | Description | Architecture |
|:--|:--|:--|
| **[`sanhedrin`](https://github.com/consigcody94/sanhedrin)** | Decentralized multi-agent consensus and coordination protocol (A2A Protocol) governing multi-LLM deliberations and task execution. | TypeScript / Multi-Agent |
| **[`mcp-toolkit`](https://github.com/consigcody94/mcp-toolkit)** | Monorepo containing 25+ Model Context Protocol (MCP) servers providing tool execution, file access, and cloud APIs to AI agents. | Node.js / MCP Protocol |
| **[`pythia-mcp`](https://github.com/consigcody94/pythia-mcp)** | High-throughput MCP server providing semantic context routing and deep query reasoning for LLMs. | Python / FastMCP |
| **[`wordpress-mcp-modern`](https://github.com/consigcody94/wordpress-mcp-modern)** | Modern, production-grade WordPress MCP server featuring 63 tools, 5 resources, JWT authentication, and Application Passwords. | TypeScript / REST APIs |
| **[`claude-self-study`](https://github.com/consigcody94/claude-self-study)** | Technical deep-dive into transformer mechanics, attention layers, and emergent model capabilities across 34 structured investigations. | Technical Analysis |
| **[`battleship-arena`](https://github.com/consigcody94/battleship-arena)** | Real-time 3D simulation pitting autonomous AI models against each other in strategic, probabilistic naval combat. | WebGL / Agent Arena |

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 05 Computational Research

> *Information theory, combinatorial matrix analysis, and applied cryptanalysis.*

<table>
<tr>
<td width="50%" valign="top">

### [`genesis-protocol`](https://github.com/consigcody94/genesis-protocol)
![Python](https://img.shields.io/badge/Python-0a0e14?style=flat-square&logo=python&logoColor=d4a017) ![Stars](https://img.shields.io/github/stars/consigcody94/genesis-protocol?style=flat-square&color=d4a017&labelColor=0a0e14)

Information-theoretic Base-22 transcoding of the Masoretic Text yielding a **742 KB binary** at **7.4995 bits/byte entropy**. Includes a RISC-V disassembler, emulator, and [live visualization dashboard](https://consigcody94.github.io/genesis-protocol/).

</td>
<td width="50%" valign="top">

### [`star-gauge`](https://github.com/consigcody94/star-gauge)
![HTML](https://img.shields.io/badge/HTML-0a0e14?style=flat-square&logo=html5&logoColor=d4a017) ![Stars](https://img.shields.io/github/stars/consigcody94/star-gauge?style=flat-square&color=d4a017&labelColor=0a0e14)

Combinatorial graph search and translation suite for Su Hui's 4th-century 841-character palindrome poem (*Xuanji Tu*). Discovered and cataloged **7,958+ embedded structural poems**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [`Kangaroo`](https://github.com/consigcody94/Kangaroo)
![C++](https://img.shields.io/badge/C++-0a0e14?style=flat-square&logoColor=4ade80&color=0a0e14) ![Cryptanalysis](https://img.shields.io/badge/Cryptanalysis-secp256k1-d4a017?style=flat-square&labelColor=0a0e14)

Accelerated implementation of Pollard’s Kangaroo algorithm targeting discrete logarithm problems on the `secp256k1` elliptic curve, integrating Pollard 2025 optimizations and spectral mixing.

</td>
<td width="50%" valign="top">

### [`beale-cipher-analysis`](https://github.com/consigcody94/beale-cipher-analysis)
![Analysis](https://img.shields.io/badge/Cryptanalysis-NLP-d4a017?style=flat-square&labelColor=0a0e14)

GPU-accelerated cryptanalytic framework testing 41 reference texts (1.5M+ words) against the historic Beale Ciphers, presenting statistical evidence of algorithmic unsolvability on Ciphers 1 & 3.

</td>
</tr>
</table>

<sub>**Also** &nbsp;›&nbsp; [**quaternion-algebra**](https://github.com/consigcody94/quaternion-algebra) compositional algebraic structures and spatial computing &nbsp;·&nbsp; [**glv-kangaroo-paper**](https://github.com/consigcody94/glv-kangaroo-paper) cycle-free walks on Gallant-Lambert-Vanstone (GLV) equivalence classes</sub>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 06 Production Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cuda,cpp,rust,python,pytorch,bash&perline=6&theme=dark" alt="CUDA, C++, Rust, Python, PyTorch, Bash"/>
<br/><br/>
<img src="https://skillicons.dev/icons?i=linux,docker,postgres,ts,fastapi,git&perline=6&theme=dark" alt="Linux, Docker, PostgreSQL, TypeScript, FastAPI, Git"/>

</div>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 07 Telemetry

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=consigcody94&show_icons=true&hide_border=true&count_private=true&bg_color=0a0e14&title_color=d4a017&icon_color=4ade80&text_color=c0c8d4&ring_color=d4a017" alt="GitHub stats"/>
&nbsp;
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=consigcody94&layout=compact&hide_border=true&langs_count=8&bg_color=0a0e14&title_color=d4a017&text_color=c0c8d4" alt="Top languages"/>

<br/><br/>

<img width="49%" src="https://streak-stats.demolab.com/?user=consigcody94&background=0a0e14&border=d4a017&ring=d4a017&fire=d4a017&currStreakLabel=d4a017&sideLabels=c0c8d4&dates=6e7681&border_radius=15&currStreakNum=4ade80&sideNums=4ade80" alt="Streak"/>

</div>

<br/>

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">

<br/>

**Sentinel Owl Technologies** · **Phosphor OS**
<sub>Precision Systems Architecture · High-Performance Computing · Verifiable Empirical Results</sub>

<br/>

[![Website](https://img.shields.io/badge/Sentinel_Owl-sentinelowl.org-0a0e14?style=for-the-badge&logo=firefox&logoColor=d4a017)](https://sentinelowl.org)&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cody_Churchwell-0a0e14?style=for-the-badge&logo=linkedin&logoColor=d4a017)](https://www.linkedin.com/in/cody-churchwell-69570522a)&nbsp;
[![Email](https://img.shields.io/badge/Email-cto@sentinelowl.org-0a0e14?style=for-the-badge&logo=gmail&logoColor=d4a017)](mailto:cto@sentinelowl.org)

<br/>

</div>
