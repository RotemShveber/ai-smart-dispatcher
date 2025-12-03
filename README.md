# 🤖 AI Smart Dispatcher: Event-Driven Task & Meeting Router

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status Badge">
  <img src="https://img-shells.s3.us-west-2.amazonaws.com/ai_logic.svg" alt="AI Logic Badge">
  <img src="https://img.shields.io/badge/Language-Natural_Language_Processing-blue" alt="Language Badge">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License Badge">
</p>

## 📜 Project Overview

This project implements an **Event-Driven Automation Agent** designed to ingest commands in natural language, analyze user intent using an LLM, and execute precise logical routing to structured actions. The agent splits incoming commands between **Meetings** (Google Calendar) and **Tasks** (Google Sheets) based on the AI's classification.

---

## 💻 Tech Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Workflow Engine** | n8n (Low-Code/No-Code) | Orchestration and logical flow management. |
| **LLM** | OpenAI API (GPT-4o-mini) | Core analysis, intent classification, and entity extraction. |
| **Trigger** | Webhook (HTTP POST) | Asynchronous entry point for receiving data. |
| **Action 1** | Google Calendar API | Creating calendar events via OAuth2. |
| **Action 2** | Google Sheets API | Task management via appending rows. |
| **Environment** | Docker | Local self-hosted runtime environment. |

---

## ⚙️ Core Architecture

The workflow is designed to ensure a seamless transition from raw, unstructured text to a structured, executable action:

1.  **Ingestion:** Webhook receives a POST/JSON (`{"text": "command"}`).
2.  **AI Analysis:** The LLM processes the `text` using a **Strict System Prompt** to perform **Schema Enforcement**, outputting hardened JSON.
3.  **Parsing Layer:** The **Code in JavaScript** node uses `JSON.parse()` to convert the LLM's string output into a usable JSON object.
4.  **Logical Dispatch:** The **If** node checks the `type` field and routes the data to the correct platform (Calendar or Sheets).

---

## 🚀 Local Setup and Installation Instructions

### 1. Prerequisites

Ensure the following are installed and configured:

* **Docker:** Essential for running the n8n environment locally.
* **OpenAI API Key**
* **Google OAuth2 Credentials:** You must have a Google Cloud Project with **Calendar, Sheets, and Drive APIs** enabled. Configure a Client ID / Secret and authorize a Test User for authentication.

### 2. Running the n8n Environment (via Docker)

Execute the following command in your terminal to deploy the n8n container. This command maps the application port (`5678`) and ensures **data persistence** using a Docker Volume (`n8n_data`).

```bash
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n