# 🚀 AI Job Match Tracker Automation

An AI-powered job search automation system built using **n8n Workflow Automation** and **Google Gemini AI** that automatically finds Data Analyst opportunities, evaluates job compatibility, tracks high-quality matches, and sends instant notifications.

---

# 📌 Project Overview

Finding relevant jobs manually can be time-consuming.

This automation creates an intelligent job discovery system that searches Data Analyst roles, analyzes job descriptions using AI, calculates compatibility scores, identifies skill gaps, and maintains a centralized job tracker.

The workflow works like an AI career assistant that helps candidates discover better-matching opportunities faster.

---

# ✨ Features

- Automated Data Analyst job search
- AI-based job compatibility analysis
- Match score generation (0-100)
- Skill gap identification
- Resume keyword suggestions
- High-match job filtering
- Google Sheets job tracking
- Telegram job notifications
- Scheduled workflow execution

---

# 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| JSearch API | Job Data Collection |
| Google Gemini AI | Job Analysis & Matching |
| JavaScript | Data Processing |
| Google Sheets | Job Tracking Database |
| Telegram Bot API | Real-time Notifications |

---

# 🔄 Workflow

```
Schedule Trigger
        ↓
JSearch API
        ↓
Job Data Processing
        ↓
Google Gemini AI Analysis
        ↓
JSON Data Processing
        ↓
Match Score Filtering
        ↓
Google Sheets Tracker
        ↓
Telegram Notification
```

---

# 🤖 AI Job Analysis

For every job opportunity, Gemini AI evaluates:

- Job compatibility score
- Matching skills
- Missing skills
- Application recommendation
- Resume keywords to highlight

Example:

```
Job Role:
Junior Data Analyst

Match Score:
92/100

Matched Skills:
Python, SQL, Excel, Power BI

Missing Skills:
Tableau

Recommendation:
Strong Match - Apply
```

---

# 🏗️ System Architecture

```
Data Source
     ↓
JSearch API

Automation Layer
     ↓
n8n Workflow

AI Intelligence
     ↓
Google Gemini AI

Storage
     ↓
Google Sheets

Notification
     ↓
Telegram Bot
```

---

# 📂 Project Structure

```
AI-Job-Match-Tracker-Automation
│
├── README.md
│
├── workflow
│   └── AI-Job-Match-Tracker-Automation.json
│
└── screenshots
    ├── workflow-architecture.png
    ├── workflow-execution-success.png
    ├── google-sheets-job-tracker.png
    └── telegram-job-alert.png
```

---

# ⚙️ Setup Instructions

1. Import the n8n workflow JSON file.
2. Configure required credentials:
   - JSearch API
   - Google Gemini API
   - Google Sheets
   - Telegram Bot
3. Activate the workflow.
4. Run the scheduled automation.

---

# 📸 Screenshots

## Workflow Architecture

![Workflow](screenshots/workflow-architecture.png)

## Workflow Execution

![Execution](screenshots/workflow-execution-success.png)

## Google Sheets Tracker

![Tracker](screenshots/google-sheets-job-tracker.png)

## Telegram Alert

![Telegram](screenshots/telegram-job-alert.png)

---

# 🎯 Use Cases

- Automated job discovery
- Career opportunity tracking
- AI-based job filtering
- Resume optimization support
- Recruitment workflow assistance

---

# 🔮 Future Improvements

- Resume-based job matching
- Automatic application tracking
- Personalized application messages
- Job analytics dashboard
- LinkedIn job integration

---

# 👨‍💻 Author

**Vineet Shukla**

GitHub:
https://github.com/vineetanalytics

LinkedIn:
https://www.linkedin.com/in/vineetshukla1206/
