# EcoGen Insight – AI Sustainability Intelligence Platform

EcoGen Insight is an end-to-end framework and prototype designed to help **Allianz and its enterprise customers evaluate, manage, and reduce the environmental impact of Generative AI applications**.

As Generative AI adoption accelerates across industries, its energy consumption, carbon emissions, and water footprint are growing rapidly—often without visibility or governance. EcoGen Insight addresses this challenge by introducing a structured, measurable, and actionable approach to **sustainable AI usage**, aligned with ESG principles and emerging regulations.

---

##  Problem Statement (ESG Focus)

**Environmental Impact of Generative AI**

Develop a framework or tool to assist Allianz and its customers in evaluating and managing the environmental impact, energy consumption, and CO₂ footprint of Generative AI applications.

### Objectives
- Provide **transparent metrics** to measure AI-related environmental impact  
- Enable **data-driven strategies** to reduce energy use and emissions  
- Support **responsible and compliant AI adoption**  
- Promote environmentally sustainable AI practices across Allianz and its clients  

### Expected Outcome
Enhanced sustainability practices within Allianz and among its customers, positioning Allianz as a leader in **responsible and sustainable GenAI adoption**.

---

##  Why This Matters

Training and running large Generative AI models consumes significant electricity and contributes to global carbon emissions. With increasing regulatory pressure (EU AI Act) and investor focus on ESG disclosures (GRI, TCFD, CDP), organizations must move beyond ad-hoc measurements toward **governed, auditable, and optimized AI sustainability frameworks**.

EcoGen Insight bridges this gap by transforming AI sustainability from a compliance challenge into a **strategic advantage**.

---

##  Solution Overview

EcoGen Insight is built on a **Three-Layer Sustainability Framework**:

### 1️ MEASURE – Environmental Intelligence Engine
- Tracks carbon emissions (gCO₂e), energy usage (kWh), and water impact
- Performs lifecycle analysis, including embodied carbon from hardware
- Enables model-to-model comparison on unified sustainability metrics
- Provides real-time dashboards and sustainability scores

### 2️ OPTIMIZE – AI Efficiency Engine
- Routes AI requests to the most energy-efficient model
- Supports model right-sizing, quantization, caching, and green deployment
- Reduces AI energy consumption by **30–60% without performance loss**
- Uses AI workflows to automate sustainable decision-making

### 3️ GOVERN – ESG Reporting & Policy Management
- Automates ESG and regulatory reporting (GRI, TCFD, CDP, EU AI Act, CSRD)
- Introduces carbon budgets and sustainability scorecards
- Maintains audit trails for transparency and compliance
- Enables role-based views for technical and executive stakeholders

---

##  Implementation & Prototype

This repository contains:
- A **working AI workflow** that demonstrates intelligent model selection
- A **lightweight frontend** to visualize interactions
- Backend logic to estimate sustainability savings
- Design assets and presentation materials used during the Allianz Tech Championship

The prototype focuses on **feasibility, logic, and impact**, not production deployment.

---

##  What the Demo Shows

- A user submits a Generative AI query
- An AI **Model Selector Agent** analyzes query complexity
- The system selects the **most efficient LLM** capable of handling the task
- The selected model generates the response
- Estimated **energy, cost, and carbon savings** are calculated against a baseline

This demonstrates how sustainability can be embedded directly into AI workflows.

---

##  Technology Stack

- **n8n** – AI workflow orchestration and agent routing  
- **OpenRouter** – Unified access to multiple LLMs (GPT-4, GPT-3.5, Llama, Mistral, etc.)  
- **Python / FastAPI** – Backend integration and sustainability calculations  
- **HTML / JavaScript** – Lightweight frontend prototype  
- **Figma / Lovable** – UI and wireframe design  
- **GitHub** – Version control and project documentation  

The stack is aligned with enterprise-grade, cloud-native architectures commonly used in large organizations like Allianz.

---

##  Demo, UI & Presentation

- **UI / Wireframe Demo:**  
  👉 https://carrot-guitar-68395510.figma.site/login

- **Presentation Slides:**  
  👉https://www.canva.com/design/DAG5rUiAzt0/h8jqYRcLgRNEJchhm_WUrg/edit?utm_content=DAG5rUiAzt0&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

📌 Note: Some files (videos) are large and may not preview directly on GitHub.
Please use the **Download** option to view them locally.
