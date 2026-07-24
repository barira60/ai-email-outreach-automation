# 🚀 AI Email Outreach Automation

An AI-powered email automation workflow built with **n8n**, **Google Gemini**, **Google Sheets**, and **Gmail**. The workflow automatically generates personalized business outreach emails, sends them through Gmail, and updates the Google Sheet with the email status and AI-generated content.

---

## 📌 Features

- 📄 Reads recipient data from Google Sheets
- 🤖 Generates personalized email subject and content using Google Gemini
- 📧 Sends emails automatically via Gmail
- 📝 Updates Google Sheets with:
  - Email Status
  - Sent Date
  - AI Generated Subject
  - AI Generated Body
- 🎯 Supports different business categories (Healthcare, Education, SaaS, Restaurants, etc.)
- ⚡ Fully automated workflow built in n8n

---

## 🛠️ Tech Stack

- n8n
- Google Gemini 2.5 Pro
- Google Sheets API
- Gmail API
- JavaScript (Code Node)

---

## 🔄 Workflow

```text
Schedule Trigger
        │
        ▼
Google Sheets (Get Rows)
        │
        ▼
AI Agent (Google Gemini)
        │
        ▼
Code Node (Email Formatting)
        │
        ▼
Gmail (Send Email)
        │
        ▼
Google Sheets (Update Status)
```

---

## 📂 Google Sheet Structure

| Column | Description |
|--------|-------------|
| Email | Recipient email address |
| Category | Business category |
| Status | Email status (not sent / sent) |
| Sent Date | Date & time email was sent |
| AI Subject | AI-generated subject line |
| AI Body | AI-generated email content |

---

## ⚙️ Setup Instructions

1. Clone this repository.
2. Import `workflow.json` into n8n.
3. Configure your Google Sheets credentials.
4. Configure your Gmail OAuth credentials.
5. Configure your Google Gemini API credentials.
6. Replace the Google Sheet with your own.
7. Execute the workflow.

---

## 📸 Screenshots

### n8n Workflow

![Workflow](images/workflow.png)

### Google Sheet (before email)

![Google Sheet](images/before email.png)

### Google Sheet (after email)

![Google Sheet](images/after email.png)

### Generated Email

![Generated Email](images/email.png)

---

## 💡 Key Learnings

- Building AI-powered workflows using n8n
- Prompt engineering for personalized email generation
- Integrating Google Sheets and Gmail
- Automating repetitive business processes
- Debugging workflow execution and email formatting
- Understanding email deliverability and automation best practices

---

## 🚀 Future Improvements

- Add email verification before sending
- Support follow-up email sequences
- Add unsubscribe handling
- Integrate CRM systems
- Track email opens and clicks
- Use a custom domain for improved email deliverability


