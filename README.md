<p align="center">
  <img src="assets/header.svg" width="100%" alt="PIKY-505: Adrián Piqueras, systems administration and cybersecurity" />
</p>

<p align="center">
  <a href="https://piky-505.github.io/WEB-PIKY-505/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/adri%C3%A1n-piqueras-rold%C3%A1n-06612a2a1">LinkedIn</a> ·
  <a href="https://github.com/PIKY-505?tab=repositories">Repositories</a>
</p>

## About

I'm PIKY, a sysadmin in training from Madrid.
I finished the SMIR vocational degree in 2025 and I'm now in ASIR at XTART, alongside the cybersecurity specialist program that XTART runs with Accenture (AWS and environment hardening).

My first real sysadmin work was an internship at Metro Ligero Oeste in 2025: maintaining systems and user access, monitoring performance, rolling out OS and app updates, backups, disk cloning, VPN setup and recovering deleted files.

Outside class I lean toward security on both sides. I run attacks in a lab, look at what the telemetry catches, and turn that into detection rules. Daily driver is Fedora, with a homelab behind most of what I build.

Spanish (native) · English (B1)

## Projects

| Project                                                                | What it is                                                                                                                                               | Stack                                            |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| **AETHER** · _private_                                                 | Purple team hub for Fedora. Runs adversary emulation, collects the resulting telemetry, measures time to detect and drafts Sigma and YARA rules from it. | Python 3.12, FastAPI, NATS JetStream, ClickHouse |
| **Agentic Bug Bounty Framework** · _private_                           | Async state machine that drives 19 recon and red-team CLI tools through a bounded ReAct loop, with WAF circuit breakers and CVSS 3.1 scoring.            | Python 3.12, AsyncIO, LLM agents, MCP            |
| [**mini-nortelog-k8s**](https://github.com/PIKY-505/mini-nortelog-k8s) | nginx, whoami, PostgreSQL, Adminer and a Traefik ingress on a local k3d cluster, driven by a Makefile and checked in CI.                                 | Kubernetes (k3d), Traefik, Make, GitHub Actions  |
| [**FXSound_For_Linux**](https://github.com/PIKY-505/FXSound_For_Linux) | Fork of FXSound tuned for Fedora: reworked layout, top-bar controls and presets.                                                                         | Rust, Linux audio                                |
| [**WEB-PIKY-505**](https://github.com/PIKY-505/WEB-PIKY-505)           | My portfolio, with a WebGL background.                                                                                                                   | JavaScript, WebGL, HTML, CSS                     |

HEAD
Coursework: [TROYANET](https://github.com/PIKY-505/TROYANET) · [Red-XTART](https://github.com/PIKY-505/Red-XTART) · [Geo-s-Corp](https://github.com/PIKY-505/Geo-s-Corp)
=======

---

### ️ Core Competencies & Technologies

<div align="center">

#### Systems & Infrastructure

<p>
  <img src="https://img.shields.io/badge/Linux-000000?style=for-the-badge&logo=linux&logoColor=ff0000" alt="Linux" />
  <img src="https://img.shields.io/badge/Fedora-000000?style=for-the-badge&logo=fedora&logoColor=ff0000" alt="Fedora" />
  <img src="https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=ff0000" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-000000?style=for-the-badge&logo=kubernetes&logoColor=ff0000" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Bash-000000?style=for-the-badge&logo=gnubash&logoColor=ff0000" alt="Bash" />
</p>

#### Security & Detection Engineering

<p>
  <img src="https://img.shields.io/badge/Cybersecurity-000000?style=for-the-badge&logo=hackthebox&logoColor=ff0000" alt="Cybersecurity" />
  <img src="https://img.shields.io/badge/Purple_Teaming-000000?style=for-the-badge&logo=shield&logoColor=ff0000" alt="Purple Team" />
  <img src="https://img.shields.io/badge/Detection_Engineering-000000?style=for-the-badge&logo=target&logoColor=ff0000" alt="Detection Engineering" />
  <img src="https://img.shields.io/badge/Git-000000?style=for-the-badge&logo=git&logoColor=ff0000" alt="Git" />
</p>

#### Development & Data

<p>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=ff0000" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-000000?style=for-the-badge&logo=fastapi&logoColor=ff0000" alt="FastAPI" />
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=ff0000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=ff0000" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=ff0000" alt="CSS3" />
  <img src="https://img.shields.io/badge/ClickHouse-000000?style=for-the-badge&logo=clickhouse&logoColor=ff0000" alt="ClickHouse" />
</p>

</div>

---

### Featured Projects

- **[AETHER (Autonomous Purple Team Platform)](https://github.com/PIKY-505/AetherHub)**  
  A closed-loop Purple Team Hub and Detection Engineering platform designed for Fedora Linux. Bridges offensive adversary emulation with defensive telemetry collection, automated MTTD benchmarking, and automated AI synthesis of Sigma and YARA rules.
  - _Stack: Python 3.12, FastAPI, NATS JetStream, ClickHouse, Fedora Linux_

- **[Autonomous Agentic Bug Bounty Framework (FSM Engine v2)](https://github.com/PIKY-505/Agent-Bug-Bounty)**  
  AI-driven vulnerability assessment and automated security research system built on an AsyncIO Finite State Machine (FSM v2) and bounded ReAct tool-calling loops over 19 red-team CLI tools. Features dynamic asset harvesting, sample-floor WAF circuit breakers, Model Context Protocol (MCP) threat intelligence, and deterministic CVSS v3.1 calculations.
  - _Stack: Python 3.12, AsyncIO, ReAct / LLM Agents, Model Context Protocol (MCP), Security Tooling_

- **[mini-nortelog-k8s](https://github.com/PIKY-505/mini-nortelog-k8s)**  
  Kubernetes portfolio project: a fictional logistics company's services (nginx, whoami, PostgreSQL with a persistent volume, Adminer) on a local k3d cluster with 1 server and 2 agents, published through a Traefik Ingress. Fully declarative with Kustomize, driven by a Makefile, and deployed to a fresh k3d cluster by GitHub Actions on every push.
  - _Stack: Kubernetes, k3d / K3s, Traefik, PostgreSQL, Kustomize, Make, GitHub Actions_

- **[FXSound_For_Linux](https://github.com/PIKY-505/FXSound_For_Linux)**  
  Audio DSP tuning and enhanced user interface for Linux (optimized for Fedora Workstation), providing top-bar desktop controls and real-time audio presets.
  - _Stack: Linux, Audio DSP, Shell, Fedora_

- **[WEB-PIKY-505](https://github.com/PIKY-505/WEB-PIKY-505)**  
  High-performance personal web portfolio highlighting software engineering, ASIR network administration projects, and interactive 3D WebGL background environments.
  - _Stack: JavaScript, CSS3/HTML5, WebGL, Responsive Architecture_

- **[TROYANET](https://github.com/PIKY-505/TROYANET)**  
  Cybersecurity and ethical hacking convention web platform, engineered using clean CSS Grid layouts and modern responsive web design standards.
  - _Stack: HTML5, CSS Grid, Responsive Design_

- **[Red-XTART](https://github.com/PIKY-505/Red-XTART)**  
  Simulated enterprise web portal for the XTART infrastructure center, adhering to semantic HTML standards and scalable CSS organization.
  - _Stack: HTML5, Semantic CSS3, Modular Design_

- **[Geo-s-Corp](https://github.com/PIKY-505/Geo-s-Corp)**  
  Intermodular systems infrastructure and development project for ASIR (Administración de Sistemas Informáticos en Red).
  - _Stack: HTML, Systems Administration, Network Architecture_

---

> > > > > > > 9d4803a6ef7e82a8c01ea4d8706a15dc17987810

## Stack

- **Systems:** Linux (Fedora), Windows Server, Active Directory, Bash, Docker, Kubernetes
- **Cloud and networking:** AWS, VPNs, Packet Tracer
- **Security:** detection engineering, purple teaming, ethical hacking, Sigma, YARA
- **Backup and recovery:** Clonezilla, Hiren's Boot, Ventoy, SystemRescue
- **Dev and data:** Python, FastAPI, JavaScript, HTML/CSS, Git, MySQL, MariaDB, ClickHouse
