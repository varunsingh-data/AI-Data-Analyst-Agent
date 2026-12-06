# AI-Powered Data Analyst Agent 🤖

An AI-powered data analysis automation project built using **n8n, OpenAI, Google Sheets, and Gmail**.

The agent retrieves data from Google Sheets, analyzes it using an AI model, and automatically sends a structured analysis report through Gmail.

## 🚀 Project Overview

This project demonstrates how AI and workflow automation can simplify data analysis and reporting.

Instead of manually reviewing spreadsheet data and preparing reports, the AI Agent automates the process.

## ✨ Key Features

- **Automated Data Retrieval:** Fetches rows from Google Sheets.
- **AI-Powered Analysis:** Uses an OpenAI Chat Model to analyze available data.
- **Context Management:** Uses Simple Memory to maintain conversational context.
- **Insight Generation:** Identifies trends, patterns, potential problems, and recommendations based on the available data.
- **Automated Email Reporting:** Sends the generated analysis report through Gmail.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| OpenAI | AI-powered data analysis |
| Google Sheets | Data source |
| Gmail | Automated report delivery |

## ⚙️ Workflow

1. **Chat Trigger:** Receives a message from the user.
2. **AI Agent:** Processes the user's request.
3. **Google Sheets:** Retrieves the required spreadsheet rows.
4. **OpenAI Chat Model:** Analyzes the retrieved information.
5. **Simple Memory:** Maintains conversational context.
6. **Gmail:** Sends the generated report to the specified email address.

## 📊 Expected Report Contents

The generated report can include:

- Executive Summary
- Key Insights
- Trends and Patterns
- Potential Business Problems
- Actionable Recommendations

*The actual findings depend on the data available in Google Sheets and the user's request.*

## 📂 Project Structure

```text
AI-Data-Analyst-Agent/
│
├── AI Agent.json
├── README.md
│
└── screenshots/
    ├── workflow.png
    └── email-report.png
```

## 🔧 Setup Instructions

1. Create an account on n8n.
2. Import the `AI Agent.json` workflow.
3. Configure your OpenAI credentials.
4. Connect your Google Sheets account.
5. Select the spreadsheet containing your data.
6. Connect your Gmail account.
7. Configure the recipient email address.
8. Test the workflow using a chat message.

**Note:** Credentials must be configured separately in your own n8n instance. Never share API keys, passwords, or private credentials.

## 🎯 Learning Outcomes

Through this project, I explored:

- AI Agent configuration
- Workflow automation using n8n
- Integration of multiple applications
- AI-powered data analysis
- Automated email reporting

## 👨‍💻 Author

**Varun Singh**

B.Com Student | Aspiring Data Analyst

- GitHub: https://github.com/varunsingh-data

---

⭐ If you find this project useful, feel free to explore the repository.
