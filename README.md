# 🚀 AI Job Match Tracker Automation

An AI-powered job search automation system built using **n8n** that automatically finds Data Analyst opportunities, analyzes job compatibility using **Google Gemini AI**, tracks high-quality matches in Google Sheets, and sends instant Telegram alerts.

---

## 📌 About The Project

Finding relevant jobs manually can take a lot of time. This automation creates a smart job discovery system that reduces manual searching and helps identify opportunities that match a candidate's skills and career goals.

The workflow automatically searches Data Analyst jobs, evaluates job descriptions with AI, generates a match score, highlights important skills, and stores shortlisted jobs for tracking.

---

## ✨ Features

- Automated Data Analyst job search
- AI-powered job compatibility analysis
- Match score generation (0-100)
- High-match job filtering
- Missing skills identification
- Resume keyword suggestions
- Automatic job tracking in Google Sheets
- Telegram instant job notifications
- Scheduled daily workflow execution

---

## 🛠️ Tech Stack

- **n8n** - Workflow Automation
- **JSearch API** - Job Data Collection
- **Google Gemini AI** - Job Analysis & Matching
- **JavaScript** - Data Processing
- **Google Sheets** - Job Tracking
- **Telegram Bot API** - Notifications

---

## 📂 Project Structure

## 📂 Project Structure

```text
AI-Job-Match-Tracker-Automation
│
├── README.md
│
├── screenshots
│   ├── workflow-architecture.png
│   ├── workflow-execution-success.png
│   ├── google-sheets-job-tracker.png
│   └── telegram-job-alert.png
│
└── workflow
    └── AI-Job-Match-Tracker-Automation.json
    
---

## ⚙️ Workflow

```
Schedule Trigger
        ↓
JSearch API
        ↓
Job Data Processing
        ↓
Google Gemini AI Analysis
        ↓
JSON Parsing
        ↓
Merge Job Data + AI Results
        ↓
Match Score Filter
        ↓
Google Sheets Tracker
        ↓
Telegram Notification
```

---

## 📊 AI Job Analysis

For every job opportunity, the AI evaluates:

- Match Score
- Why the job matches
- Missing skills
- Application recommendation
- Resume keywords to highlight

Example:

```
Match Score: 92/100

Why Matches:
Strong alignment with Python, SQL, Power BI and Excel requirements.

Missing Skills:
Tableau
```

---

## 📸 Screenshots

### Workflow Architecture

![Workflow Architecture](screenshots/workflow-architecture.png)

### Successful Execution

![Workflow Execution](screenshots/workflow-execution-success.png)

### Google Sheets Job Tracker

![Google Sheets Tracker](screenshots/google-sheets-job-tracker.png)

### Telegram Job Alert

![Telegram Alert](screenshots/telegram-job-alert.png)

---

## 🎯 Use Case

This project helps job seekers:

- Discover relevant opportunities faster
- Focus on high-match roles
- Reduce manual job searching
- Maintain an organized job tracking system

---

## 🔮 Future Improvements

- Resume-based job matching
- Automatic application tracking
- Weekly email job reports
- LinkedIn job integration
- Job analytics dashboard

---

## 👨‍💻 Author

**Vineet Shukla**

GitHub:  
https://github.com/vineetanalytics

LinkedIn:  
https://www.linkedin.com/in/vineetshukla1206/
