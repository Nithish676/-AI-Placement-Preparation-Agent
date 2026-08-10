# 🤖 AI Placement Preparation Agent

[![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Gemini AI](https://img.shields.io/badge/Google_Gemini-API_Integration-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://aistudio.google.com/)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets-Database-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](https://sheets.google.com)
[![Course](https://img.shields.io/badge/Course-B.Tech_(CSE--AI)-007ACC?style=for-the-badge)](#)

> An **AI-powered Placement Preparation Assistant** built using **n8n**, **Docker**, **Google Gemini API**, **Google Sheets**, and **Gmail**. Automatically generates daily Aptitude questions, Coding challenges, Interview tips, Motivational quotes, and ATS Resume feedback for students.

---

## 📌 Project Overview

Instead of manually searching for aptitude questions, coding problems, interview tips, or resume feedback every day, the **AI Placement Preparation Agent** automates the entire preparation cycle. 

Every morning at **9:00 AM**, the agent triggers a workflow that:
1. Reads student records from **Google Sheets**.
2. Queries the **Google Gemini API** to generate tailored:
   - 📊 **1 Aptitude Question & Solution**
   - 💻 **1 Coding Problem (with Sample Input/Output & Explanation)**
   - 💡 **1 HR/Technical Interview Tip**
   - 🌟 **1 Motivational Quote**
3. Stores all generated content into **Google Sheets**.
4. Sends a beautifully formatted HTML email to each student via **Gmail**.
5. *(Optional)* Processes uploaded PDF Resumes to generate instant **ATS Compatibility Scores & Detailed Feedback**.

---

## 🏗️ System Architecture

```
                                  Student
                                     │
                                     ▼
                              Gmail / Web Form
                                     │
                                     ▼
                                n8n Trigger
                                     │
                    ┌────────────────┴────────────────┐
                    │                                 │
                    ▼                                 ▼
              Google Sheets                      Gemini API
            (Student Database)                (Generate Content)
                    │                                 │
                    └────────────────┬────────────────┘
                                     ▼
                              Process Response
                                     │
                                     ▼
                               Gmail Service
                                     │
                                     ▼
                                  Student
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| **Docker** | Containerizes and runs n8n server locally |
| **n8n** | Visual workflow automation engine |
| **Google Gemini API** | AI-driven content generation and ATS resume evaluation |
| **Google Sheets** | Central database for student records & daily history |
| **Gmail Service / SMTP** | Delivers automated HTML emails to students |
| **Python / JavaScript** | Helper scripts for testing API connectivity |

---

## 📁 Recommended Folder Structure

```
Placement-Agent/
│
├── docker-compose.yml           # Docker Compose file to run n8n
├── README.md                    # Project documentation & execution guide
├── workflow.json                # Main exportable n8n workflow (Daily Agent)
├── prompt.txt                   # Master prompts for Gemini API
│
├── prompts/                     # Individual modular prompts
│   ├── aptitude_prompt.txt
│   ├── coding_prompt.txt
│   ├── interview_tip_prompt.txt
│   ├── motivational_prompt.txt
│   └── resume_ats_prompt.txt
│
├── workflows/                   # Importable JSON workflows for n8n
│   ├── daily_placement_agent.json
│   └── resume_feedback_agent.json
│
├── GoogleSheet/                 # Sheet configuration & sample data
│   ├── sample_students.csv
│   └── setup_guide.md
│
├── scripts/                     # API testing scripts
│   ├── test_gemini.py
│   └── test_gemini.js
│
└── report.md                    # Mini-project report template
```

---

## 🚀 Step-by-Step Installation & Setup

### Phase 1 – Install Docker
1. Download & Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Verify installation:
   ```bash
   docker --version
   ```
   *Expected Output: `Docker version 28.x.x` or similar.*

---

### Phase 2 – Run n8n Using Docker

#### Option A: Using Docker Compose (Recommended)
Navigate to the project root and run:
```bash
docker compose up -d
```

#### Option B: Direct Docker Command
* **Windows (Command Prompt / PowerShell):**
  ```cmd
  docker volume create n8n_data
  docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
  ```
* **Mac / Linux:**
  ```bash
  docker volume create n8n_data
  docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
  ```

Open your browser and navigate to: **`http://localhost:5678`** to create your local n8n account.

---

### Phase 3 – Obtain Google Gemini API Key
1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Click **Create API Key**.
3. Copy your API Key (`AIza...`).
4. Test your API key using the included script:
   ```bash
   python scripts/test_gemini.py --api-key YOUR_GEMINI_API_KEY
   ```

---

### Phase 4 – Create & Configure Google Sheet
1. Open [Google Sheets](https://sheets.google.com) and create a sheet named **`PlacementAgent`**.
2. Add the following columns to **Sheet1**:
   - `Name`
   - `Email`
   - `Date`
   - `Aptitude`
   - `Coding`
   - `Interview Tip`
   - `Motivational Quote`
3. Populate student entries (or import `GoogleSheet/sample_students.csv`).

---

### Phase 5 – Configure Gmail in n8n
Inside n8n (`http://localhost:5678`):
1. Go to **Credentials** -> **New Credential**.
2. Search for **Gmail OAuth2 API** (or **SMTP** using Gmail App Passwords).
3. Connect and authorize your email account.

---

### Phase 6 – Import & Run n8n Workflows

1. Open n8n Dashboard.
2. Click **Workflows** -> **Import from File**.
3. Select [`workflows/daily_placement_agent.json`](workflows/daily_placement_agent.json).
4. Set the environment variable `GEMINI_API_KEY` in n8n or replace `{{$env.GEMINI_API_KEY}}` with your actual key in the HTTP Request nodes.
5. Link your **Google Sheets** and **Gmail** credentials.
6. Click **Execute Workflow** (Manual Trigger) or enable the **Schedule Trigger** (runs daily at 9:00 AM).

---

## 📧 Sample Email Delivered to Student

```text
Subject: Today's Placement Preparation - 2026-08-10

Hello Rahul Sharma,

Today's Aptitude Question:
Question: What is 25% of 200?
Answer: 50
Explanation: (25/100) * 200 = 50.
---------------------------------------
Coding Question:
Title: Reverse an Array
Input: 1 2 3 4
Output: 4 3 2 1
Explanation: Use two pointers to swap elements from both ends.
---------------------------------------
Interview Tip:
Maintain eye contact and structure your responses using the STAR methodology.
---------------------------------------
Motivational Quote:
"Success comes from consistent preparation. Best Wishes!"
```

---

## 📑 Resume Feedback Workflow

The project also includes an automated ATS Resume Feedback agent:
1. Import [`workflows/resume_feedback_agent.json`](workflows/resume_feedback_agent.json) into n8n.
2. Students upload their `Resume.pdf`.
3. The workflow extracts binary text, queries Gemini API for:
   - Technical Skills detected
   - Weaknesses & missing keywords
   - Actionable Suggestions
   - ATS Match Score (0–100)
4. Sends detailed evaluation report back to the student's email.

---

## 🎯 Learning Outcomes
- **Agentic AI Architecture**
- **Workflow Automation using n8n**
- **Containerization using Docker**
- **REST API & Gemini LLM Integration**
- **Google Sheets & Gmail API Automation**
- **Prompt Engineering for Structured JSON Output**

---

## 📝 Submission Guidelines
- **Project Type:** Individual Mini Project (B.Tech CSE - AI)
- **Deadline:** 10 August 2026
- Ensure all workflows are tested and verified before uploading to GitHub.

---
*Built with ❤️ for AI Placement Preparation.*
