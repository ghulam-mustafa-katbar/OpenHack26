<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/openhack26-banner.svg">
  <img src="assets/openhack26-banner.svg" alt="OpenHack'26 — Think. Build. Push." width="100%">
</picture>

# OpenHack'26

**A 24-hour student-led build challenge by the Department of Software Engineering**

MUET SZAB Campus, Khairpur · 13–14 October 2026

[Explore Challenges](PROBLEMS.md) · [Read the Rules](RULES.md) · [Submit a Project](SUBMISSION_GUIDELINES.md) · [View Judging](JUDGING.md)

![Duration](https://img.shields.io/badge/24_HOURS-A3FF12?style=for-the-badge&labelColor=09051A&logo=clockify&logoColor=white)
![Edition](https://img.shields.io/badge/2ND_EDITION-7C3AED?style=for-the-badge&labelColor=09051A)
![Team](https://img.shields.io/badge/TEAM_SIZE-2%E2%80%933-D946EF?style=for-the-badge&labelColor=09051A)
![AI](https://img.shields.io/badge/AI-ALLOWED_%26_ENCOURAGED-A3FF12?style=for-the-badge&labelColor=09051A)
![GitHub](https://img.shields.io/badge/TECH_PARTNER-GitHub-FFFFFF?style=for-the-badge&labelColor=09051A&logo=github)

</div>

---

## The Challenge

OpenHack'26 turns a real problem into a working technology solution. Teams choose a problem statement, validate an approach, build a prototype, and deliver a clear demonstration within 24 hours.

> **Outcome over theory:** a functional prototype, a documented repository, and a team that can explain the decisions behind its solution.

```mermaid
flowchart LR
    P["Problem"] --> R["Research"]
    R --> I["Idea"]
    I --> D["Design"]
    D --> B["Build"]
    B --> T["Test"]
    T --> X["Deliver"]

    classDef standard fill:#09051A,stroke:#7C3AED,color:#FFFFFF
    classDef outcome fill:#09051A,stroke:#A3FF12,color:#FFFFFF
    class P,R,I,D,T standard
    class B,X outcome
```

---

## Event Snapshot

| | |
|---|---|
| **Format** | 24-hour hackathon |
| **Edition** | Second edition |
| **Organizer** | Department of Software Engineering, MUET SZAB Campus |
| **Venue** | MUET SZAB Campus, Khairpur |
| **Dates** | 13–14 October 2026 |
| **Participants** | University and college students |
| **Team size** | 2–3 students |
| **Technology partner** | GitHub |

---

## Challenge Categories

| Category | Focus |
|---|---|
| **HealthTech** | Access, prevention, care and health management |
| **EdTech** | Learning, productivity, careers and skills |
| **AgriTech & Food** | Agriculture, irrigation, supply and markets |
| **Climate & Resilience** | Climate, floods, waste, pollution and disasters |
| **Smart Communities** | Mobility, civic services, safety and accessibility |

**15 problem statements · 5 categories · 3 challenges per category**

Browse every problem and its complexity level in [`PROBLEMS.md`](PROBLEMS.md).

---

## Difficulty Profile

| Level | Expected scope |
|---|---|
| **Medium** | Web/mobile application, APIs, database and basic AI |
| **Hard** | Multiple data sources, AI/ML and meaningful application logic |
| **Challenge** | Real-time data, AI/ML, maps, IoT, optimization or system integration |

---

## Build With Your Stack

There is no forced framework or programming language. Choose tools that help the team deliver a complete, understandable solution.

<table>
  <tr>
    <td align="center"><strong>Language</strong><br><sub>Any suitable language</sub></td>
    <td align="center"><strong>Framework</strong><br><sub>Web or mobile</sub></td>
    <td align="center"><strong>AI</strong><br><sub>Models and tools</sub></td>
    <td align="center"><strong>APIs</strong><br><sub>Public or private</sub></td>
  </tr>
  <tr>
    <td align="center"><strong>Open source</strong><br><sub>Libraries and assets</sub></td>
    <td align="center"><strong>GitHub</strong><br><sub>Collaboration and delivery</sub></td>
    <td align="center"><strong>Cloud</strong><br><sub>Hosting and services</sub></td>
    <td align="center"><strong>Data</strong><br><sub>Databases and datasets</sub></td>
  </tr>
</table>

> [!IMPORTANT]
> AI is allowed and encouraged. Teams must understand every implementation, architecture, library and technical decision they present.

---

## Mentorship

Mentors support teams throughout the event in product, design and engineering.

| Area | Support |
|---|---|
| **Technical** | Implementation and debugging |
| **Architecture** | System design and technical decisions |
| **AI/ML** | Models and responsible integration |
| **Product** | Problem and solution validation |
| **UI/UX** | Usability and interface design |
| **Presentation** | Demo and pitch preparation |

**Mentors guide. Teams build.**

---

## Pre-Submission Checklist

- [ ] Core feature works and is demonstrable
- [ ] Solution addresses the selected problem
- [ ] Test data and outputs are reasonable
- [ ] Interface is understandable
- [ ] Team can explain the implementation
- [ ] Prototype can be demonstrated offline or online
- [ ] Repository README is complete
- [ ] AI and open-source usage is disclosed

---

## Submission Format

Each team creates a folder under `submissions/` using the registered team name.

```text
submissions/
└── Your-Team-Name/
    └── README.md
```

<details>
<summary><strong>Required project README sections</strong></summary>

```markdown
# Project Name

## Problem Statement
## Our Solution
## Technologies Used
## Key Features
## How It Works
## Setup and Installation
## Challenges Faced
## Future Improvements
## AI / Open-Source Disclosure
## Team Members
```

</details>

Demo videos, presentations and live deployment links are collected through the official project submission form.

Full instructions: [`SUBMISSION_GUIDELINES.md`](SUBMISSION_GUIDELINES.md)

---

## Judging

Projects are evaluated with the official criteria in [`JUDGING.md`](JUDGING.md).

| Criterion | Weight |
|---|---:|
| Technical implementation | 25% |
| Problem and impact | 20% |
| Innovation | 20% |
| Usability and design | 15% |
| Feasibility | 10% |
| Demo and presentation | 10% |
| **Total** | **100%** |

Judges may review the GitHub repository, README, working prototype, submitted materials and technical explanation.

---

## Participant Journey

```mermaid
flowchart TD
    A["Register"] --> B["Form team"]
    B --> C["Join group"]
    C --> D["Attend workshop"]
    D --> E["Choose problem"]
    E --> F["Build"]
    F --> G["Get mentorship"]
    G --> H["Test"]
    H --> I["Submit"]
    I --> J["Demo"]
    J --> K["Get evaluated"]

    classDef standard fill:#09051A,stroke:#7C3AED,color:#FFFFFF
    classDef milestone fill:#09051A,stroke:#A3FF12,color:#FFFFFF
    class A,B,C,D,E,G,H,I,J standard
    class F,K milestone
```

---

## Repository Guide

```text
OpenHack26/
├── assets/
│   ├── banner.png
│   ├── openhack26-banner.svg
│   ├── divider.png
│   └── logo.png
├── README.md
├── PROBLEMS.md
├── RULES.md
├── SUBMISSION_GUIDELINES.md
├── JUDGING.md
├── AI_AND_OPEN_SOURCE.md
├── MENTORSHIP.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── submissions/
```

---

## Essential Documents

| Document | Purpose |
|---|---|
| [`PROBLEMS.md`](PROBLEMS.md) | Official challenge statements |
| [`RULES.md`](RULES.md) | Participation and conduct rules |
| [`SUBMISSION_GUIDELINES.md`](SUBMISSION_GUIDELINES.md) | Submission process |
| [`JUDGING.md`](JUDGING.md) | Evaluation criteria |
| [`AI_AND_OPEN_SOURCE.md`](AI_AND_OPEN_SOURCE.md) | AI and open-source policy |
| [`MENTORSHIP.md`](MENTORSHIP.md) | Mentorship information |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Community standards |

---

## What Participants Gain

- A portfolio-ready project built under a real deadline
- Experience with team-based software delivery
- Practical use of AI and open-source technology
- Direct mentorship and technical feedback
- A stronger GitHub profile and project story
- Improved presentation and demonstration skills

<div align="center">

### Find a real problem. Build a meaningful solution. Make it work.

**OpenHack'26 · MUET SZAB Campus, Khairpur**

<sub>Built with GitHub · Powered by Students · Driven by Problems</sub>

</div>
