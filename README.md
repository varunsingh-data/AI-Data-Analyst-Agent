# AI Agent – Google Sheets Data Analyst (n8n)

An AI-powered Data Analyst Agent built using n8n. It connects with Google Sheets, analyzes spreadsheet data, identifies business insights, and sends professional reports through Gmail when requested.

## Features

- Fetches data directly from Google Sheets.
- Answers questions using actual spreadsheet data.
- Identifies trends, patterns, and anomalies.
- Calculates useful business metrics and KPIs.
- Generates professional HTML analysis reports.
- Sends reports through Gmail when explicitly requested.
- Maintains conversation context using Simple Memory.

## Workflow Components

1. **Chat Trigger** – Receives user messages.
2. **AI Agent** – Understands requests and performs analysis.
3. **OpenAI Chat Model** – Powers AI responses.
4. **Simple Memory** – Maintains conversation context.
5. **Google Sheets** – Retrieves spreadsheet data.
6. **Gmail** – Sends analysis reports through email.

## Requirements

- n8n account
- OpenAI API credentials
- Google Sheets account
- Gmail account

## Setup Instructions

1. Download the `AI_Agent_GitHub_Ready.json` file.
2. Open n8n.
3. Select **Import from File**.
4. Upload the downloaded JSON file.
5. Open the Google Sheets node:
   - Connect your Google Sheets credentials.
   - Replace `YOUR_GOOGLE_SHEET_URL` with your spreadsheet URL.
   - Replace `YOUR_SHEET_TAB_NAME` with your sheet tab name.
6. Open the Gmail node:
   - Connect your Gmail credentials.
   - Replace `YOUR_EMAIL_ADDRESS` with your recipient email.
7. Connect your OpenAI credentials in the OpenAI Chat Model node.
8. Test the complete workflow before activating it.

## Example Prompts

- Summarize my spreadsheet data.
- What are the top-performing categories?
- Compare sales across different months.
- Identify unusual values and data-quality issues.
- Generate a detailed business analysis report.
- Email me the analysis report.

## Important Notes

- This workflow is a reusable template.
- Users must connect their own credentials.
- Configure your own Google Sheet and email address.
- Never upload API keys, passwords, or private credentials to GitHub.
- Review public chat access and security before activating the workflow.
- Verify analysis results before making business decisions.

## Technologies Used

- n8n
- OpenAI
- Google Sheets
- Gmail
- AI Agents

## Project Files

- `AI_Agent_GitHub_Ready.json` – n8n workflow.
- `README.md` – Project documentation.

## Project Demo

[Watch AI Data Analyst Agent Demo](AI_Data_Analyst_Agent_Demo.mp4)

## Author

**Varun Singh**

GitHub: [varunsingh-data](https://github.com/varunsingh-data)
