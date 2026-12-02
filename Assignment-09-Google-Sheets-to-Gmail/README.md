# Assignment 9 – Google Sheets to Gmail Automation

## 1. Overview
An n8n automation that reads data from Google Sheets, structures it into a readable email, and sends it through Gmail.

## 2. Workflow Architecture

Manual Trigger → Google Sheets (Get Rows) → Edit Fields / Code → Gmail (Send Message)

## 3. Technologies Used
- n8n – Workflow automation
- Google Sheets – Data source
- Gmail – Email delivery

## 4. Key Features
- Reads records from Google Sheets.
- Generates a structured email subject and body.
- Sends emails using Gmail.
- Handles empty sheets without sending blank emails.

## 5. Suggested Email Format

**Subject:** Data Summary from Google Sheet

**Body:**

Hi,

Here is the latest data from the sheet:

- Name: {{ name }}
- Course: {{ course }}
- Status: {{ status }}

Regards,  
Your Automation Bot

## 6. Setup Instructions
1. Import `workflow.json` into n8n.
2. Configure your Google Sheets credentials.
3. Configure your Gmail credentials.
4. Select your Google Sheet and recipient email address.
5. Test the workflow before activating it.

## 7. Files
- `workflow.json` – Sanitized n8n workflow export.

## 8. Security
Credentials must remain inside n8n. Do not publish API keys, tokens, or authentication details in this repository.
