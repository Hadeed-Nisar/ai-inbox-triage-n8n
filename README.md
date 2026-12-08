# AI Inbox Triage & Human-in-the-Loop Automation

An intelligent email automation workflow built with **n8n**, **Google Gemini**, **Supabase**, **Slack**, and **Jira**. This system acts as an autonomous customer support agent—classifying incoming emails, auto-replying to FAQs using RAG (Retrieval-Augmented Generation), creating tickets for complex issues, and escalating uncertain queries to a human via Slack.

![Main Workflow Canvas](screenshots/workflow-canvas.png)

## Core Features

*   **Structured AI Classification:** Uses Google Gemini to classify emails into `billing`, `bug`, `sales`, `spam`, or `faq`. It extracts Order IDs, assesses urgency, and assigns a confidence score.
*   **Thread Deduplication:** Prevents double replies by checking and applying a custom `Auto-Answered` Gmail label to the entire thread.
*   **RAG Auto-Reply:** Queries a Supabase Vector Store (pgvector) containing a `docs` folder to automatically generate and send factual replies to simple customer FAQs.
*   **Jira Ticketing:** Automatically creates a Jira issue for actionable emails (bugs, billing, sales) so the internal team can track and resolve the problem.
*   **Human-in-the-Loop (HITL):** If the AI's confidence drops below 0.7, the workflow pauses and sends a Slack message with a **Wait Node Webhook Resume URL**. The workflow only continues after a human clicks the "Approve" link.

---

## Architecture & Workflow Branches

The workflow is split into two separate n8n files:
1.  **`ingestion_docs.json`** (Run once/scheduled): Reads a `.txt` or `.pdf` file from Google Drive, splits it into chunks, and embeds it into the Supabase database.
2.  **`main_triage.json`** (Active): The main email processing workflow.

### The 4 Branches of the Main Workflow:
1.  **Deduplication Check:** If the email thread has the `Auto-Answered` label, the workflow stops (`No Operation` node).
2.  **Slack Approval (Confidence < 0.7):** Sends a Slack message and pauses at a Wait node.
3.  **RAG FAQ Reply (Confidence ≥ 0.7 & `is_simple_faq` = true):** Retrieves documents from Supabase, generates a reply via Gemini, sends the email, and labels the thread.
4.  **Jira Ticket (Confidence ≥ 0.7 & `is_simple_faq` = false):** Creates a Jira issue, maps the Order ID/Category, and labels the thread.

---

## Tech Stack

*   **Automation:** [n8n](https://n8n.io/)
*   **LLM & Embeddings:** Google Gemini (`gemini-3-flash-preview` / `gemini-embedding-001`)
*   **Vector Database:** Supabase (PostgreSQL + pgvector)
*   **Integrations:** Gmail, Slack (Webhooks), Jira Software Cloud, Google Drive.

---

## How to Import and Use

1.  **Prerequisites:** You need an n8n instance (self-hosted or cloud) and active accounts for Gmail, Google Gemini, Supabase, Jira, and Slack.
2.  **Import:** Download the `.json` files from the `workflows/` folder and import them into your n8n canvas.
3.  **Set Up Credentials:** 
    *   Reconnect your Gmail, Google Drive, Gemini, Supabase, Slack, and Jira credentials inside n8n.
    *   Create a Gmail label named `Auto-Answered`.
    *   Create a Slack channel named `#inbox-approvals` and invite your bot.
4.  **Database Setup (Supabase):** 
    *   Enable the `vector` extension.
    *   Create a table named `documents` with the following SQL:
        ```sql
        create table documents (
          id bigserial primary key,
          content text,
          metadata jsonb,
          embedding vector(3072)
        );
        ```
    *   Create the `match_documents` function (see the ingestion workflow).
5.  **Run Ingestion:** Open the `Ingestion` workflow, select your FAQ document in the Google Drive node, and click **Execute Workflow**.
6.  **Activate:** Turn on the `main_triage` workflow and send a test email to yourself!

---

## Proof of Concept

### 1. The AI Triage Canvas
![Canvas](screenshots/workflow-canvas.png)

### 2. Jira Ticket Auto-Creation
*The AI extracts the category, order ID, and urgency, and automatically generates a Jira ticket.*
![Jira Ticket](screenshots/jira-ticket.png)

### 3. Slack Human-in-the-Loop
*When the AI is unsure, it pauses the workflow and asks for human approval.*
![Slack Approval](screenshots/slack-approval.png)
