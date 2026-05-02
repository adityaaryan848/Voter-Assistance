# 🗳️ VAISHALI — Voter Assistance & Information System

<div align="center">

![VAISHALI Banner](bg.png)

**An interactive, web-based platform that simplifies the Indian election process — guiding citizens step-by-step from voter registration to casting their vote.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Cloud_Run-4285F4?style=for-the-badge)](https://vaishali-108594773547.us-central1.run.app)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/adityaaryan848/Voter-Assistance)

</div>

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Why "Vaishali"?](#why-vaishali)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [User Flow](#user-flow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Cloud Deployment](#cloud-deployment)
- [Screenshots](#screenshots)
- [License](#license)

---

## 📖 About the Project

**VAISHALI** is an AI-powered civic education platform designed to demystify the Indian electoral process governed by the **Election Commission of India (ECI)**. It provides personalized, role-based guidance for:

- 🆕 **First-time voters** — Step-by-step registration (Form 6), BLO verification, and polling booth discovery.
- ✅ **Existing voters** — Tools for name correction (Form 8), constituency transfers, and ID replacement.
- 🏛️ **Aspiring candidates** — Nomination filing process, eligibility requirements, and deposit details.

The platform uses a conversational AI assistant, interactive flashcards, a historical timeline, and an eligibility checker — all accessible without any login or backend dependency.

---

## 🏺 Why "Vaishali"?

> *"Democracy is not a modern invention — it has ancient roots in India."*

**Vaishali**, an ancient city in present-day Bihar, is celebrated as the seat of one of the **world's first republics** — the **Licchavi Republic** (*Ganatantra*), dating back to the **6th century BCE**. Its elected assembly predates many modern democratic constitutions by over two millennia.

We chose this name to bridge **India's ancient legacy of self-governance** with the **modern civic duty** of informed participation in elections. The acronym **VAISHALI** stands for:

> **V**oter **A**ssistance & **I**nformation **S**ystem for **H**elping **A**ll **L**earners of **I**ndia

---

## 🌟 Key Features

| Feature | Description |
|---|---|
| **Role-Based Dashboard** | Tailored journeys for New Voters, Existing Voters, and Candidates with a step-by-step progress tracker |
| **AI Chat Assistant** | Conversational bot answering queries about forms, processes, and deadlines using structured, simple language |
| **Myth vs Fact Flashcards** | Interactive 3D flip cards debunking common misconceptions about Indian elections |
| **Eligibility Checker** | Instant verification of age, citizenship, and residency requirements |
| **Election History Timeline** | Key milestones from ECI's establishment (1950) to VVPAT rollout (2014) |
| **Ancient Vaishali Section** | Historical context connecting India's democratic roots to the Licchavi Republic |
| **FAQ Module** | Answers to frequently asked questions about voting, NRI voting, and dispute resolution |
| **Government-Style UI** | Minimalistic, high-contrast design inspired by official government portals |

---

## 🏗️ System Architecture

The application is a **client-side Single Page Application (SPA)** built with vanilla web technologies, containerized with Docker, and served via Nginx on Google Cloud Run.

```mermaid
graph TB
    subgraph "Client Browser"
        A["index.html<br/>(Structure & Semantic Markup)"]
        B["styles.css<br/>(USWDS-Inspired Theme)"]
        C["app.js<br/>(Application Logic & State)"]
        D["Lucide Icons<br/>(CDN)"]
    end

    subgraph "Docker Container"
        E["Nginx Alpine Server"]
        F["default.conf.template<br/>(Dynamic PORT binding)"]
    end

    subgraph "Google Cloud Platform"
        G["Cloud Run<br/>(Serverless Container)"]
        H["Cloud Build<br/>(Docker Image Builder)"]
        I["Artifact Registry<br/>(Container Storage)"]
    end

    A --> E
    B --> E
    C --> E
    F --> E
    E --> G
    H --> I --> G

    style A fill:#005ea2,color:#fff
    style B fill:#005ea2,color:#fff
    style C fill:#005ea2,color:#fff
    style E fill:#112e51,color:#fff
    style G fill:#1a73e8,color:#fff
    style H fill:#1a73e8,color:#fff
    style I fill:#1a73e8,color:#fff
```

---

## 🔄 User Flow

```mermaid
flowchart TD
    START(["🌐 User Visits VAISHALI"]) --> LANDING["Landing Page<br/>Welcome + Why Vaishali"]

    LANDING --> ROLE{"Select Your Role"}

    ROLE -->|"🆕 Register to Vote"| NV["New Voter Journey"]
    ROLE -->|"✅ I am a Voter"| EV["Existing Voter Journey"]
    ROLE -->|"🏛️ Become a Candidate"| CD["Candidate Journey"]
    ROLE -->|"❓ Ask a Question"| AI["AI Assistant Chat"]

    NV --> NV1["Step 1: Verify Eligibility"]
    NV1 --> NV2["Step 2: Fill Form 6 Online"]
    NV2 --> NV3["Step 3: BLO Verification Visit"]
    NV3 --> NV4["Step 4: Receive EPIC Card"]
    NV4 --> NV5["Step 5: Locate Polling Booth"]

    EV --> EV1["Step 1: Check Electoral Roll"]
    EV1 --> EV2["Step 2: Verify EPIC Details"]
    EV2 --> EV3["Step 3: Update via Form 8"]
    EV3 --> EV4["Step 4: Find Polling Booth"]

    CD --> CD1["Step 1: Check Eligibility (25+ years)"]
    CD1 --> CD2["Step 2: Join/Register with Party"]
    CD2 --> CD3["Step 3: File Nomination Papers"]
    CD3 --> CD4["Step 4: Deposit Security Amount"]
    CD4 --> CD5["Step 5: Await Scrutiny & Campaign"]

    AI --> QR{"Quick Reply Options"}
    QR --> Q1["Missing Name?"]
    QR --> Q2["Shifted Constituency?"]
    QR --> Q3["Lost Voter ID?"]
    QR --> Q4["How to Vote?"]

    LANDING --> NAV{"Navigation Menu"}
    NAV --> HIS["📜 History & Milestones"]
    NAV --> FAQ["❓ FAQ Section"]
    NAV --> FC["🃏 Myth vs Fact Flashcards"]
    NAV --> ELIG["✔️ Eligibility Checker Modal"]

    style START fill:#e31c3d,color:#fff
    style ROLE fill:#005ea2,color:#fff
    style NV fill:#2e8540,color:#fff
    style EV fill:#2e8540,color:#fff
    style CD fill:#2e8540,color:#fff
    style AI fill:#2e8540,color:#fff
```

---

## 🧱 Component Architecture

```mermaid
graph LR
    subgraph "UI Components"
        A["Navbar<br/>(Navigation Tabs)"]
        B["Onboarding<br/>(Role Selection Cards)"]
        C["Dashboard<br/>(Progress Tracker)"]
        D["Flashcards<br/>(3D Flip Cards)"]
        E["Chat Interface<br/>(Message Bubbles)"]
        F["History Timeline<br/>(Milestone Cards)"]
        G["FAQ Accordion<br/>(Question Cards)"]
        H["Eligibility Modal<br/>(Form + Result)"]
    end

    subgraph "State Management (app.js)"
        I["currentRole"]
        J["currentStep"]
        K["flashcardIndex"]
        L["chatMessages"]
    end

    subgraph "Data Models"
        M["journeys{}<br/>(Role-based Steps)"]
        N["flashcards[]<br/>(Myth vs Fact)"]
        O["knowledgeBase{}<br/>(AI Responses)"]
    end

    B --> I
    I --> C
    C --> J
    D --> K
    E --> L
    M --> C
    N --> D
    O --> E

    style A fill:#112e51,color:#fff
    style I fill:#005ea2,color:#fff
    style M fill:#2e8540,color:#fff
```

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Structure** | HTML5 | Semantic markup, accessibility |
| **Styling** | Vanilla CSS3 | USWDS-inspired flat design, Times New Roman typography |
| **Logic** | Vanilla JavaScript (ES6+) | SPA routing, state management, AI chat engine |
| **Icons** | Lucide Icons (CDN) | Lightweight, consistent iconography |
| **Background** | AI-Generated Image | Watermark of the New Indian Parliament building |
| **Server** | Nginx Alpine | Static file serving with dynamic port binding |
| **Container** | Docker | Reproducible, portable builds |
| **Hosting** | Google Cloud Run | Serverless, auto-scaling container deployment |

---

## 📁 Project Structure

```
Voter-Assistance/
├── index.html                 # Main HTML — all sections and modals
├── styles.css                 # Complete CSS — USWDS government theme
├── app.js                     # Application logic — routing, chat, state
├── bg.png                     # Background image — New Indian Parliament
├── Dockerfile                 # Container definition — Nginx Alpine
├── default.conf.template      # Nginx config — dynamic PORT for Cloud Run
├── .dockerignore              # Excludes dev files from Docker build
├── .gcloudignore              # Excludes dev files from gcloud upload
├── .gitignore                 # Excludes SDK/installer artifacts from Git
└── README.md                  # Project documentation (this file)
```

---

## 🚀 Getting Started

### Prerequisites
No build tools, Node.js, or Python required — the app is purely static HTML/CSS/JS.

### Run Locally
```bash
# Clone the repository
git clone https://github.com/adityaaryan848/Voter-Assistance.git

# Open in browser
cd Voter-Assistance
# Simply open index.html in any modern browser
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

### Run with Docker
```bash
docker build -t vaishali .
docker run -e PORT=8080 -p 8080:8080 vaishali
# Visit http://localhost:8080
```

---

## ☁️ Cloud Deployment

### Deploy to Google Cloud Run

```bash
# Authenticate
gcloud auth login
gcloud config set project YOUR_PROJECT_ID

# Deploy (one command)
gcloud run deploy vaishali \
  --source . \
  --region us-central1 \
  --allow-unauthenticated
```

### Deployment Pipeline

```mermaid
flowchart LR
    A["Source Code<br/>(GitHub)"] -->|"gcloud run deploy"| B["Cloud Build"]
    B -->|"Dockerfile"| C["Build Docker Image"]
    C --> D["Artifact Registry"]
    D --> E["Cloud Run Service"]
    E --> F["🌐 Live URL<br/>vaishali-*.run.app"]

    style A fill:#181717,color:#fff
    style B fill:#1a73e8,color:#fff
    style C fill:#1a73e8,color:#fff
    style D fill:#1a73e8,color:#fff
    style E fill:#4285F4,color:#fff
    style F fill:#2e8540,color:#fff
```

---

## 🌐 Live Demo

🔗 **https://vaishali-108594773547.us-central1.run.app**

---

## 👤 Author

**Aditya Aryan** — [@adityaaryan848](https://github.com/adityaaryan848)

---

## 📜 License

This project is built for **educational and informational purposes** to simplify the guidelines provided by the **Election Commission of India**. It is not affiliated with or endorsed by the ECI.
