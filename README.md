<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=7AA2F7&center=true&vCenter=true&width=650&lines=Hi+there%2C+I'm+Sinem+%F0%9F%91%8B;IoT+%2F+Firmware+Security+Researcher;Low-level+systems+enthusiast;Honeypot+builder+%F0%9F%8D%AF;Reverse+engineering+%26+CTF+player" alt="Typing SVG" />

<p>
  <a href="https://www.linkedin.com/in/sinem-coskun"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://medium.com/@sinemcoskun"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" /></a>
  <a href="mailto:sinemcoskun270@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=sinemcskun&style=for-the-badge&color=7aa2f7&label=VISITORS" />
</p>

</div>

---

```bash
sinem@aybu:~$ whoami
```
```yaml
name:      Sinem Coşkun
location:  Ankara, Turkey 🇹🇷
role:      M.Sc. Student @ Ankara Yıldırım Beyazıt University (Software Engineering)
focus:     [IoT/firmware security, low-level systems, threat intelligence]
currently: Researching attacker behavior, poking at kernels, reversing binaries
past:      Defense-industry intern @ MS Spektral (C++/Qt, C#, security tooling)
community: Ex-Vice Captain @ BiltekCyber · Blog writer @ Pawnsec
motto:     "If it runs on silicon, I want to know how it breaks."
```

---

## 🧰 Tech Arsenal

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=c,cpp,py,cs,js,ts,bash&perline=7" />

**Frameworks & Libraries**

<img src="https://skillicons.dev/icons?i=qt,dotnet,django,flask,nextjs,sklearn&perline=6" />

**Systems, Infra & Data**

<img src="https://skillicons.dev/icons?i=linux,kali,docker,raspberrypi,postgres,mysql,sqlite,git&perline=8" />

**Security · Reverse Engineering · Parallel Computing**

<img src="https://img.shields.io/badge/Ghidra-E33A2C?style=flat-square&logo=ghidra&logoColor=white" />
<img src="https://img.shields.io/badge/IDA-1B1B1B?style=flat-square" />
<img src="https://img.shields.io/badge/binwalk-444?style=flat-square" />
<img src="https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white" />
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" />
<img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" />
<img src="https://img.shields.io/badge/Suricata-EF6C00?style=flat-square" />
<img src="https://img.shields.io/badge/Cowrie-8B5CF6?style=flat-square" />
<img src="https://img.shields.io/badge/Sysmon-0078D4?style=flat-square" />
<img src="https://img.shields.io/badge/gem5-2E7D32?style=flat-square" />
<img src="https://img.shields.io/badge/MPI-5C6BC0?style=flat-square" />
<img src="https://img.shields.io/badge/OpenMP-00897B?style=flat-square" />
<img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" />
<img src="https://img.shields.io/badge/8086_Assembly-555?style=flat-square" />

</div>

---

## 🗂️ Featured Projects

> 👆 *Click a project to open it!*

<details>
<summary><b>🍯 Honeypot Behavioral Intelligence</b> — session-level ML for IoT threat classification</summary>
<br>

A Raspberry Pi–based hybrid honeypot that lures attackers in and learns from what they do.

- 🪤 **Cowrie + Honeytrap + Suricata** behind a secure **MQTT/TLS** pipeline
- 📊 **1.5M+ events** turned into **61K+ behavioral sessions**
- 🤖 Random Forest & XGBoost for attacker classification — **F1 0.990** (bot detection), **macro-F1 0.952** (9-class attack categorization)
- 🧹 Audited for label leakage: 52 features → 24
- 🎭 Fine-tuned **Phi-3 with QLoRA** on real Cowrie logs for adaptive deception responses

`Python` `Docker` `Raspberry Pi` `SQLite` `XGBoost` `Scikit-learn` `Phi-3` `QLoRA`
</details>

<details>
<summary><b>👻 Microarchitectural Evaluation of KPTI (Meltdown) using gem5</b></summary>
<br>

How much does protecting against Meltdown actually cost?

- 🔬 Full-system simulation of **Kernel Page Table Isolation** in gem5
- ⏱️ KPTI overhead: **~1.8%** (compute-bound), **3.42%** (syscall-heavy, no PCID) → **<1% with PCID**
- 💥 Ran a concurrent **Meltdown PoC** on simulated x86_64, baseline vs. KPTI kernels

`C` `Linux Kernel` `gem5` `x86_64`
</details>

<details>
<summary><b>🧬 Firmware CVE Classification with NLP & Transformers</b></summary>
<br>

- 📚 **7,975 NVD firmware CVEs** classified into 10 CWE-derived classes
- 🏆 **SecBERT macro-F1 0.82** vs. 0.75 for a TF-IDF + LinearSVC baseline

`Python` `BERT` `SecBERT` `NLP`
</details>

<details>
<summary><b>🕸️ Parallel Knowledge Graph Processing Engine</b></summary>
<br>

- ⚡ Hybrid **MPI/OpenMP** engine over a CSR graph for large-scale scientific literature
- 🔎 Parallel BFS, distributed graph partitioning, C++ query engine with weighted ranking
- 🚀 SIMD-accelerated JSON ingestion with **simdjson**

`C++` `MPI` `OpenMP` `simdjson`
</details>

<details>
<summary><b>🏓 Pong on the 8086</b> — because why not?</summary>
<br>

A fully playable Pong game written in pure **8086 Assembly**, running in DOSBox. Retro hardware, real registers, zero abstractions. 🕹️
</details>

---

## 🛤️ The Journey So Far

```mermaid
timeline
    title Sinem's Timeline
    2021 : 🎓 Started B.Sc. Software Engineering @ AYBU
    2023 : 🛡️ Vice Captain @ BiltekCyber
         : ✍️ Security writer @ Pawnsec
         : 🚩 STM CTF
    2024 : 🌐 Fullstack Intern @ 4Dimension
         : 🚩 STM CTF again
    2025 : 🛰️ Software Intern @ MS Spektral
         : 🐧 Linux Kernel Development training
    2026 : 🍯 Honeypot thesis project
         : 🎓 B.Sc. done (GPA 3.43)
         : 📖 Started M.Sc. Software Engineering
```

---

## 🎮 Pick Your Path

<details>
<summary>🔴 <b>Red pill</b> — I'm here to talk offense</summary>
<br>

You've found the reverse engineer. I've spent CTF nights in **Ghidra, IDA, dnSpy, ILSpy, binwalk and QEMU**, and I've taught web security (SQLi, XSS, CSRF) to 20+ students a year at BiltekCyber. Let's break something together. 🔓
</details>

<details>
<summary>🔵 <b>Blue pill</b> — I'm here to talk defense</summary>
<br>

You've found the honeypot builder. I watch attackers so you don't have to — **Suricata, Cowrie, Sysmon**, and ML models that tell bots from humans. Also wrote about **Splunk, Osquery and Qualys** on Pawnsec. 🛡️
</details>

<details>
<summary>🟢 <b>Green pill</b> — I'm here to talk low-level</summary>
<br>

You've found the kernel nerd. Linux kernel modules, gem5 simulations, Meltdown PoCs, 8086 Assembly and MPI/OpenMP. If it's close to the metal, count me in. ⚙️
</details>

<details>
<summary>🚩 <b>Find the flag</b></summary>
<br>

<details>
<summary>Are you sure? It's a CTF, after all... 👀</summary>
<br>

<details>
<summary>Okay, last chance to turn back 🛑</summary>
<br>

```
FLAG{y0u_f0und_m3_n0w_l3ts_c0nn3ct}
```
Submit it to my [LinkedIn](https://www.linkedin.com/in/sinem-coskun) inbox for bonus points 😄
</details>
</details>
</details>

---

## 🌱 Currently Exploring

- 🧠 IoT / firmware security research (M.Sc.)
- 🐧 Linux kernel internals & memory management
- 🔍 Firmware reverse engineering
- 🕵️ Threat intelligence & attacker behavior modeling

---

## 📈 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=sinemcskun&show_icons=true&theme=tokyonight&hide_border=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sinemcskun&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=sinemcskun&theme=tokyonight&hide_border=true" />

</div>

---

## 🤔 Fun Facts

- 🕹️ I'm a huge fan of retro computing and love tinkering with old hardware and software (hence Pong on the 8086).
- 🍯 My honeypot has met more attackers than most people meet in a lifetime.
- 👻 I've run Meltdown on purpose. In a simulator. Responsibly.

---

<div align="center">

**Feel free to check out my repositories, and reach out if you want to collaborate or just chat about security & low-level stuff!** 💬

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,100:bb9af7&height=100&section=footer" width="100%" />

</div>
