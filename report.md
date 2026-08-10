# Mini Project Report: AI Placement Preparation Agent

**Course:** B.Tech (CSE – AI)  
**Project Type:** Individual Mini Project  
**Submission Deadline:** 10 August 2026  
**Technologies Used:** Docker, n8n, Google Gemini API, Google Sheets, Gmail API, GitHub  

---

## 1. Executive Summary / Project Objective
The **AI Placement Preparation Agent** is an autonomous AI system designed to streamline placement preparation for engineering students. Instead of searching multiple portals for aptitude questions, coding problems, interview tips, or resume reviews, this workflow automatically generates, logs, and delivers personalized daily resources straight to students' inboxes every morning at 9:00 AM.

---

## 2. Project Architecture & Workflow

```
                        +----------------------+
                        |   Cron Schedule /    |
                        |    Manual Trigger    |
                        +----------+-----------+
                                   |
                                   v
                        +----------+-----------+
                        |    Google Sheets     |
                        |  (Student Database)  |
                        +----------+-----------+
                                   |
                                   v
                        +----------+-----------+
                        |  n8n Loop Controller |
                        +----------+-----------+
                                   |
          +------------------------+------------------------+
          |                        |                        |
          v                        v                        v
+---------+---------+    +---------+---------+    +---------+---------+
|   Gemini API      |    |   Gemini API      |    |   Gemini API      |
| (Aptitude Q&A)    |    | (Coding Problem)  |    |  (Interview Tip)  |
+---------+---------+    +---------+---------+    +---------+---------+
          |                        |                        |
          +------------------------+------------------------+
                                   |
                                   v
                        +----------+-----------+
                        | Merge & Format Node  |
                        +----------+-----------+
                                   |
          +------------------------+------------------------+
          |                                                 |
          v                                                 v
+---------+---------+                             +---------+---------+
|   Google Sheets   |                             |   Gmail Service   |
| (Update History)  |                             | (Send HTML Email) |
+-------------------+                             +-------------------+
```

---

## 3. Core Capabilities & Modules

1. **Aptitude Question Generator**: Calls Google Gemini API to generate daily quantitative/logical questions complete with solutions.
2. **Coding Problem Generator**: Delivers fresher-level coding problems complete with sample inputs, outputs, and explanations.
3. **Interview Tip Generator**: Shares daily actionable advice for HR and technical interview success.
4. **Motivational Coach**: Appends daily inspiring quotes to encourage consistent study habits.
5. **Resume ATS Evaluator**: Analyzes uploaded PDF resumes, parses skills, flags weaknesses, recommends improvements, and calculates an ATS score.

---

## 4. Key Implementation Steps

1. **Dockerized Environment**: Deployed n8n using Docker Desktop containerization with persistent volumes.
2. **n8n Workflow Design**: Created nodes for Webhook/Cron triggers, HTTP Request nodes for Gemini API, Google Sheets integration, Code nodes for HTML formatting, and Gmail integration.
3. **Google Sheets Database**: Formatted `PlacementAgent` sheet storing student profiles and tracking generated daily prep content.

---

## 5. Learning Outcomes
- **Agentic AI & Prompt Engineering**: Building structured multi-step prompts for generative AI.
- **Workflow Automation (n8n)**: Orchestrating API calls, state logic, loops, and data transformation.
- **Containerization**: Deploying local automated services with Docker & Docker Compose.
- **Cloud Integrations**: Connecting Google AI Studio, Google Sheets, and Gmail via OAuth2 & REST APIs.
