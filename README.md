# Prompt2Plan

An AI-powered project planning web application that transforms plain-text project ideas into structured system architectures, actionable task breakdowns, and milestone schedules.

**Live Demo:** [prompt2plan.onrender.com](https://prompt2plan.onrender.com/)

---

## Features

- **Natural Language to Project Plan:** Describe an idea in plain text and generate a complete development roadmap.
- **Automated System Architecture:** Generates visual system architecture and workflow diagrams rendered via **Mermaid.js**.
- **Task & Milestone Breakdown:** Produces prioritized task lists and phased milestone schedules ready for execution.
- **Context-Aware Retrieval:** Uses **FAISS** vector search to reference relevant architectural patterns and planning templates.
- **Persistent Storage:** Saves generated plans, diagrams, and user sessions in **PostgreSQL**.

---

## Tech Stack

- **Frontend:** React, Mermaid.js
- **Backend:** FastAPI (Python)
- **AI & Vector Search:** LLM Integration, FAISS
- **Database:** PostgreSQL
- **Deployment:** Render

---

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- PostgreSQL database instance
- API key for your LLM provider

### 1. Clone the Repository

```bash
git clone [https://github.com/krishna0712-hub/Prompt2Plan.git](https://github.com/krishna0712-hub/Prompt2Plan.git)
cd Prompt2Plan
