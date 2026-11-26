# Cody Churchwell

**System Administrator at Federal Working Group, supporting NOAA's ASOS Operations and Monitoring Center**
ServiceNow · Infrastructure monitoring · Cloud and AI · iOS development · Remote, Rockville, MD

[![LinkedIn](https://img.shields.io/badge/LinkedIn-cody--churchwell-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cody-churchwell-69570522a)
[![App Store](https://img.shields.io/badge/App_Store-19_apps-111111?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/us/developer/cody-churchwell/id1896740316)
[![Onmind Studios](https://img.shields.io/badge/onmindstudios.com-111111?style=flat-square&logo=safari&logoColor=white)](https://onmindstudios.com)
[![Website](https://img.shields.io/badge/cody.sentinelowl.tech-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://cody.sentinelowl.tech)

---

## About

I keep a nationwide weather observation network running. At NOAA's ASOS Operations and Monitoring Center I handle ServiceNow incident management for about 1,000 Automated Surface Observing System stations, built the NWS Status Command Center for real-time monitoring of ASOS, NEXRAD radar and connected systems, and led the migration from ScienceLogic EM7 to ServiceNow.

Outside the day job I build software: GPU kernels for open-source weather models, multi-agent AI tooling, and iPhone apps. In 2026 I shipped 19 apps and games to the App Store as a solo developer.

- 9+ years in IT, from field service and structured cabling to federal IT modernization
- Active Public Trust clearance
- B.S. Information Technology (SNHU), Master's (UMGC, 2026)

---

## Day job highlights

| Area | Work |
|:--|:--|
| Monitoring | NWS Status Command Center: one view of every ASOS station, NEXRAD radar and connected system |
| ITSM | EM7 to ServiceNow migration: controller training guide, Performance Analytics dashboards, deployment docs |
| Reporting | Modernizing ASOS Monthly Performance Reports and moving them to cloud infrastructure |
| Data | Liaison to NCEI on modernizing the ASOS data feed; built asos-tools, an ASOS data web app on Hugging Face |

---

## Open-source GPU research on NOAA models

Independent personal research on NOAA's public open-source code, with reproduction steps and honest negative results in each repo.

| Project | Result |
|:--|:--|
| [`ww3-dia-gpu`](https://github.com/consigcody94/ww3-dia-gpu) | Up to 16.8x speedup of the WAVEWATCH III Discrete Interaction Approximation, bit-identical output |
| [`parallel-prefix-rt`](https://github.com/consigcody94/parallel-prefix-rt) | 3.10x on the rte-rrtmgp full flux solver, 15/15 stress tests passing |
| [`tensor-compressed-kdist`](https://github.com/consigcody94/tensor-compressed-kdist) | 33x compression of RRTMGP gas optics tables with Tucker decomposition, 0.079% error |
| [`noaa-gpu-kernels`](https://github.com/consigcody94/noaa-gpu-kernels) | 16 CUDA kernels across 10+ NOAA repositories, validated against CPU reference code |
| [`noaa-gpu-bench`](https://github.com/consigcody94/noaa-gpu-bench) | Reproducible benchmark database for those kernels |
| [`noaa-oss-validation`](https://github.com/consigcody94/noaa-oss-validation) | 40 verified findings, 31 issues and 12 fix PRs filed upstream |
| [`L.I.L.I.T.H.`](https://github.com/consigcody94/L.I.L.I.T.H.) | Open-source 90-day forecasting model trained on NOAA GHCN station data, runs on consumer GPUs |

---

## AI and automation

| Project | What it does |
|:--|:--|
| [`sanhedrin`](https://github.com/consigcody94/sanhedrin) | Multi-agent coordination over the A2A protocol, routing work between Claude, Codex, Gemini and local models |
| [`wordpress-mcp-modern`](https://github.com/consigcody94/wordpress-mcp-modern) | Model Context Protocol server for WordPress with JWT and Application Password auth |
| [`mcp-toolkit`](https://github.com/consigcody94/mcp-toolkit) | Collection of MCP servers for AI agents |
| [`backupforge`](https://github.com/consigcody94/backupforge) | Backup and disaster recovery CLI written in Rust |
| Phosphor OS | AI workforce platform in development for small business and federal markets ([phosphor-os.org](https://phosphor-os.org)) |

I also designed and built a multi-tenant federal contracting intelligence platform: FastAPI and PostgreSQL backend, React web app, and native iOS and Android clients. It ingests about 70 procurement feeds, scores opportunities with machine learning and runs self-hosted on Proxmox behind a Cloudflare Tunnel.

---

## iOS apps

19 apps and games live on the [App Store](https://apps.apple.com/us/developer/cody-churchwell/id1896740316), built with SwiftUI, SpriteKit and StoreKit 2.

- **Onmind: Private Offline AI**: an assistant that runs entirely on device ([repo](https://github.com/consigcody94/onmind))
- **StationWX**: weather station data
- **StudyForge**: smart flashcards
- **The Lost Moth**: one-thumb arcade game with Game Center leaderboards
- Utilities including Hexvault, Babelvault, PhotoCloak, ClipWave, Collate and TaxVault

---

## Tools I use

**Platforms:** ServiceNow, ScienceLogic EM7, Microsoft 365 (Entra ID, Intune, Exchange Online, Teams, SharePoint), Proxmox, Linux, Docker
**Languages:** Python, Swift, CUDA, TypeScript, Rust, Go, C++, Kotlin
**Security and compliance:** NIST, FISMA, FedRAMP, CMMC, phishing simulation
**AI:** LLM integration, MCP servers, multi-agent orchestration, PyTorch, Hugging Face

---

<sub>Open to remote roles in systems administration, IT engineering and forward deployed engineering. Reach me on [LinkedIn](https://www.linkedin.com/in/cody-churchwell-69570522a).</sub>
