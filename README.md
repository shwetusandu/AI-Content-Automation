# 🚀 AI Content Automation & Approval System

> A production-grade AI-powered social media automation workflow built using Make.com, OpenAI, Telegram Bots, Webhooks, and Google Sheets.

---

# 🌟 Project Overview

This project automates the entire social media content generation and approval lifecycle using AI + workflow automation.

The system:
- Generates AI captions
- Generates reels ideas
- Creates weekly content plans
- Sends Telegram approval requests
- Uses real interactive approval buttons
- Updates approval status automatically
- Stores all workflow data in Google Sheets

Designed as a real-world automation solution for:
- Fitness Studios
- Coaches
- Marketing Agencies
- Content Teams
- Creators
- Small Businesses

---

# 🎯 Infographic Overview

![](docs/images/AI-Content-Automation.png)

---

# 🧠 Key Features

## ✅ AI Caption Generation
Automatically generates:
- Hooks
- CTAs
- Emojis
- Hashtags
- Audience-tailored captions

---

## ✅ AI Reels Idea Generation
Creates:
- Viral reel ideas
- Trend-inspired concepts
- Audience-specific content

---

## ✅ Weekly Content Calendar
Builds:
- 7-day social media plan
- Balanced content strategy
- Engagement-focused schedule

---

## ✅ Telegram Approval Workflow
Interactive Telegram buttons:

```text
[✅ APPROVE]   [❌ REJECT]
```

Approvals update Google Sheets automatically.

---

## ✅ Human-in-the-Loop AI
Real approval system before publishing.

---

## ✅ Google Sheets Logging
Tracks:
- Content IDs
- Captions
- Approval status
- Topics
- Platforms
- Reels ideas

---

# 🏗️ System Architecture

```text
Webhook Trigger
      ↓
Input Validation
      ↓
OpenAI - Weekly Content Planner
      ↓
JSON Parsing
      ↓
Iterator
      ↓
Google Sheets Logging
      ↓
OpenAI - Caption Generator
      ↓
JSON Parsing
      ↓
OpenAI - Reels Generator
      ↓
JSON Parsing
      ↓
Telegram Approval Workflow
      ↓
Approval Handler Scenario
      ↓
Google Sheets Status Update
```

---

# ⚙️ Tech Stack

| Category | Tool |
|---|---|
| Automation | Make.com |
| AI | OpenAI GPT-4o-mini |
| Messaging | Telegram Bot |
| Storage | Google Sheets |
| API Testing | Postman |
| Triggering | Webhooks |
| Parsing | JSON Parser |
| Logic | Routers + Iterators |

---

# 🔥 Workflow Highlights

## Scenario 1 — AI Content Generation

### Modules Used

| Step | Module |
|---|---|
| 1 | Webhook Trigger |
| 2 | Router |
| 3 | OpenAI - Weekly Planner |
| 4 | Sleep |
| 5 | Telegram Alert |
| 6 | JSON Parse |
| 7 | Iterator |
| 8 | Set Variables |
| 9 | Google Sheets |
| 10 | OpenAI - Caption Generator |
| 11 | Sleep |
| 12 | JSON Parse |
| 13 | OpenAI - Reels Generator |
| 14 | Sleep |
| 15 | JSON Parse |
| 16 | Google Sheets |
| 17 | Telegram Approval Message |

![AI Content Automation Workflow](docs/images/AI-Content-Automation-Workflow.png)

![Google Sheet Weekly Calendar](docs/images/AI-Content-Automation-Weekly-Calendar-DB.png)

![Google Sheet Content Query](docs/images/AI-Content-Automation-Content-Query-DB.png)

![Telegram Message for New content](docs/images/Telegram-Message-for-Fresh-Content.png)

---

## Scenario 2 — Telegram Approval Workflow

### Modules Used

| Step | Module |
|---|---|
| 1 | Telegram Watch Updates |
| 2 | Router |
| 3 | Set Variables |
| 4 | Google Sheets Search |
| 5 | Router |
| 6 | Google Sheets Update Row |
| 7 | Telegram Status Message |

![AI Content Automation Approval Workflow](docs/images/AI-Content-Automation-Reel-Approval-Workflow.png)

![Telegram Callback for Content](docs/images/Telegram-Message-After-Content-Reviewed.png)

![Telegram Callback Error](docs/images/Telegram-Message-for-Error.png)
---

# 📩 Telegram Approval UX

## Approval Request

```text
📢 Fresh Content Awaiting Review

🕒 Generated:
06-May-2026 07:00 PM

Please approve or reject the generated AI content using the buttons below.
```

---

## Approval Completion

```text
🚀 Content Review Completed

✅ Decision:
APPROVE_CNT194533

👤 Reviewed By:
Admin User

📌 Workflow Status Updated in Google Sheets
```

---

# 📊 Google Sheets Structure

![Google Sheets](docs/supporting-docs/AI_Content_Automation_DB.xlsx)

---

# 🧠 AI Content Automation Prompts

![Prompts](prompts/prompt.md)

---

# 🔐 Security Features

- API Key Protected Webhooks
- Telegram Callback Validation
- Structured JSON Parsing
- Approval Layer Before Publishing

---

# 🛠️ Error Handling

Implemented:
- Error Routes
- API Validation
- JSON Validation
- Sleep Modules for Rate Limits
- Google Sheets Logging
- Telegram Error Notifications

---

# 📈 Business Value

## Results

✅ Saves 80%+ content creation time  
✅ Reduces manual approvals  
✅ Improves posting consistency  
✅ Increases operational efficiency  
✅ Creates scalable AI automation system  

---

# 🧪 Sample Webhook Payload

```json
{
  "business_name": "Fit Studio",
  "business_type": "Fitness Studio",
  "audience": "Women 25-40",
  "tone": "Motivational",
  "platform": "Instagram",
  "topic": "Weight Loss Motivation"
}
```

![Input from Postman](docs/images/Postman-to-Signal-Input.png)

---

# 🧩 Core Concepts Demonstrated

- AI Workflow Automation
- Prompt Engineering
- Human Approval Systems
- Telegram Bot Automation
- API Integrations
- JSON Parsing
- Routers & Filters
- Iterators
- State Tracking
- Callback Query Handling
- Error Handling
- Scalable Workflow Design

---

# 📂 Recommended Repository Structure

```text
AI-Content-Automation/
│
├── make-blueprints/
├── prompts/
├── screenshots/
├── docs/
├── README.md
└── sample-data/
```

---

# 🚀 Future Enhancements

- Canva AI Image Generation
- Social Media Auto Publishing
- Analytics Dashboard
- Airtable Integration
- Multi-user Approval System
- Notion Integration
- Engagement Tracking

---

# 🏆 Why This Project Stands Out

Unlike beginner automation demos, this system includes:

- Interactive approval buttons
- Stateful workflow tracking
- Human-in-the-loop AI
- Structured JSON parsing
- Modular architecture
- Production-style approval handling

This makes it a real-world automation portfolio project rather than a simple AI demo.

---

# ⭐ Final Outcome

A scalable AI-powered content operations system capable of:
- generating
- approving
- tracking
- managing

social media content workflows end-to-end using AI automation.

---

# 📬 Contact

If you'd like to collaborate, discuss AI automation, or explore workflow engineering opportunities, feel free to connect.

---

## 🔥End of AI Compliance Auditor

---
