<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Muhammad%20Wildanun%20Amien&fontSize=38&fontColor=ffffff&desc=IoT%20%E2%80%A2%20Embedded%20Systems%20%E2%80%A2%20Electric%20Vehicles%20%E2%80%A2%20Renewable%20Energy&descAlignY=62&descSize=16" width="100%" alt="Muhammad Wildanun Amien"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=IoT+%26+Embedded+Systems+Engineer+at+Universitas+Jember.;Sensors+%E2%86%92+Firmware+%E2%86%92+Cloud+%E2%86%92+Real-Time+Monitoring.;Electric+Vehicles+(PMSM%2C+BLDC%2C+MCU+Tuning%2C+Liquid+Cooling).;Exploring+Renewable+Energy%3A+Solar+PV+%26+Battery+Systems." alt="Typing animation"/>

<br/>

<img src="https://img.shields.io/badge/Status-Open%20to%20Work%20%26%20Collaboration-22C55E?style=flat-square"/>
<img src="https://komarev.com/ghpvc/?username=wildanamin60&label=Profile%20Views&color=2C5364&style=flat-square"/>
<img src="https://img.shields.io/badge/Universitas%20Jember-Electrical%20Engineering-1E293B?style=flat-square"/>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-wildanun-amien/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/wildadadan/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&to=wildanamin60@gmail.com)

<br/>

<sub>
  <a href="#-about-me">About Me</a> ·
  <a href="#-featured-projects">Featured Projects</a> ·
  <a href="#-beyond-github--competitions-fieldwork--impact">Beyond GitHub</a> ·
  <a href="#%EF%B8%8F-tech-stack--engineering-tools">Tech Stack</a> ·
  <a href="#-github-statistics">GitHub Stats</a>
</sub>

</div>

---

## ⚡ About Me

I'm **Wildan**, an Electrical Engineering undergraduate at **Universitas Jember**, Indonesia.  
My work lives where hardware meets the real world—from hillside sensor networks and smart-agriculture deployments to electric vehicle powertrains and renewable energy systems.

> Most of my work happens **in the lab, workshop, and field** (competitions, community service, and hardware prototyping), so GitHub only shows part of the picture.

- 🔭 **Currently leading:** **LADET** (*Landslide Early Detector Tool*) — a LoRa-based landslide early warning system (undergraduate thesis)
- 🏎️ **Electric Vehicles:** Active member of **TITEN EV TEAM** (Universitas Jember's EV research team) — competing in **PLN ICE**, **KMHE**, and **Shell Eco-Marathon**
- 🌾 **Fieldwork & Commercialization:** **PMM AgroTech Innovation** (**SIMAPADI** & **SIHAMA** deployed in Desa Battal, Situbondo) and **AgroPUMA** (commercialized SIHAMA system sold to an SMK)
- ☀️ **Renewable Energy:** Exploring and deepening expertise in **solar PV** and **battery storage systems**

---

## 🚀 Featured Projects

### 1. 🏔️ [LADET — Landslide Early Detector Tool](https://github.com/wildanamin60/ladet)
`Project Lead` · `ESP32` · `LoRa` · `Next.js` · `C++`

Soil moisture, tilt, and vibration sensing on ESP32 nodes transmitted over LoRa to a gateway, paired with a **Next.js** web dashboard for real-time monitoring and alerts.

```mermaid
flowchart LR
    A[Sensor Nodes TX<br/>ESP32 + Soil Moisture, Tilt & Vibration] -->|LoRa TX → RX| B[Gateway<br/>ESP32 + LoRa RX]
    B --> C[Local Alert<br/>Siren / Stack Light]
    B --> D[Next.js API & Backend]
    D --> E[Next.js Web Dashboard<br/>Real-time Monitoring & Status]
    D --> F[Telegram Bot<br/>Early Warning Alerts]
```

---

### 2. 🌾 [AgroPUMA — Agrotech Pengusir Hama](https://github.com/agropuma/agropuma)
`Project Account` · `Commercialized to SMK` · `ESP32` · `Next.js` · `Firebase` · `Telegram`

Smart agriculture pest-repeller system (bird repeller & planthopper/wereng light) built with **ESP32** firmware, a **Next.js** control dashboard, **Firebase** real-time database, **RTC** schedule sync, and **Telegram** notifications. Successfully commercialized and sold to an **SMK**.

```mermaid
flowchart LR
    A[ESP32 Field Unit] -->|Heartbeat / Poll / ACK| B[Next.js API]
    B <--> C[(Firebase)]
    B --> D[Web Control Dashboard]
    B --> E[Telegram Notifications]
```

---

### 3. 🌱 [PMM AgroTech Innovation — SIMAPADI & SIHAMA](https://github.com/pmmagrotechinnovation26/pmmagrotechinnovation)
`Project Account` · `Community Service` · `Desa Battal, Situbondo` · `IoT`

Community service deployment in **Desa Battal, Situbondo**, featuring two field-ready smart agriculture tools: **SIMAPADI** and **SIHAMA**, built to assist local farmers with automated monitoring and pest control.

```mermaid
flowchart LR
    SPS[Solar Power System<br/>Panel Surya + Baterai] --> A
    SPS --> B
    A[SIMAPADI<br/>ESP32 + Sensor Lahan & Lingkungan] --> C[Unified Web Dashboard<br/>Next.js + API]
    B[SIHAMA<br/>ESP32 + Pengusir Burung & Lampu Wereng] --> C
    C <--> D[(Firebase<br/>Realtime DB & Schedule)]
    C --> E[Telegram Bot<br/>Status & Notifikasi]
```

---

### 4. 🏎️ [Electric Go-Kart — PLN ICE 2026 (🥉 3rd Place, Speed Race)](https://gxtelemetry.vercel.app/)
`TITEN EV TEAM` · `PMSM` · `Lithium-Ion` · `Liquid Cooling` · `MCU Tuning`

Developed the high-performance electric powertrain featuring a **PMSM** motor, **Lithium-Ion** battery pack, **liquid cooling** system, and **MCU tuning**, complete with an **on-board go-kart display** and a **real-time web monitoring dashboard**.

---

<details>
<summary><b>🔬 More Projects (Hardware, RF, Simulation & ML)</b></summary>
<br/>

| Project | Domain | Status / Highlights |
|---|---|---|
| **BLDC Motor Controller** | EV / Embedded | **Completed** — Custom motor controller built on Arduino Due |
| **[Predictive Maintenance ML](https://github.com/wildanamin60/predictive-maintenance-ml)** | Machine Learning | Random Forest classifier with Flask API and web frontend |
| **1.8 GHz Microstrip Patch Antenna** | RF / Antenna | Designed and simulated in **CST Studio Suite** for smart farming |
| **Zigbee Sensor Network Simulation** | IoT / Simulation | 16-node melon plantation monitoring simulation in Python |
| **[KNN Classification](https://github.com/wildanamin60/uts-machine-learning-knn)** | Machine Learning | K-Nearest Neighbors implementation in Jupyter Notebook |

</details>

---

## 🏆 Beyond GitHub — Competitions, Fieldwork & Impact

*Because engineering isn't just commits:*

| Category | Event / Program | Role / Achievement |
|---|---|---|
| 🏅 **PLN ICE 2026** | Electric Go-Kart (Speed Race) | 🥉 **3rd Place** (PMSM, Li-Ion, Liquid Cooling, MCU Tuning & Telemetry) |
| ⚡ **KMHE 2026** | Urban Electric Motor Class | **Committee** — Scrutineering Division (Electrical Post); **TITEN EV TEAM** won **Harapan 2** |
| ⚡ **KMHE 2025** | Urban Electric Motor Class | **Core Team** — **7th Place** |
| ⚡ **KMHE 2024** | Urban Electric Motor Class | **Support Team** — **9th Place** |
| 🌍 **Shell Eco-Marathon 2024** | Urban Electric Motor Class | **Support Team** — **4th Place** |
| 🌾 **PMM AgroTech Innovation** | Desa Battal, Situbondo | Field deployment of **SIMAPADI** & **SIHAMA** |
| 🚜 **AgroPUMA** | Smart Agriculture Product | Commercialized & sold **SIHAMA** system to an **SMK** |

---

## 🛠️ Tech Stack & Engineering Tools

<div align="center">

**Software, Web & ML**  
<img src="https://skillicons.dev/icons?i=cpp,python,ts,js,html,nextjs,flask,firebase,git&perline=9" alt="C++, Python, TypeScript, JavaScript, HTML, Next.js, Flask, Firebase, Git"/>

<br/><br/>

**Embedded, Hardware & RF**  
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![LoRa](https://img.shields.io/badge/LoRa-00A3E0?style=for-the-badge)
![CST Studio](https://img.shields.io/badge/CST_Studio-005386?style=for-the-badge)

</div>

---

## 📊 GitHub Statistics

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=wildanamin60&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub Stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wildanamin60&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages"/>
</div>

---

<div align="center">
  <i>"Building systems that leave the breadboard and survive the field."</i>
  <br/><br/>
  <sub>Muhammad Wildanun Amien · Electrical Engineering, Universitas Jember · Indonesia</sub>
  <br/><br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" width="100%" alt=""/>
</div>
