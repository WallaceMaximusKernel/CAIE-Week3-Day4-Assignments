# Assignment 9 – Google Sheets to Gmail Automation

## 1. Overview

This project automates the process of retrieving student data from Google Sheets, preparing a readable email summary, and sending it through Gmail using n8n.

The workflow reduces manual effort by automatically collecting spreadsheet records and delivering them in a structured email format.

## 2. Objective

- Read student records from Google Sheets.
- Check whether the sheet contains valid data.
- Aggregate all records into a single collection.
- Generate a structured email subject and body.
- Send one consolidated email using Gmail.
- Prevent blank emails when the Google Sheet has no records.

## 3. Workflow Architecture

**Workflow sequence:**

Manual Trigger → Google Sheets → IF → Aggregate → Edit Fields → Gmail

The IF node routes only valid records to the processing path. If the sheet is empty, the workflow stops without sending an email.

## 4. Nodes Used

| Node | Purpose |
|---|---|
| Manual Trigger | Starts workflow execution manually. |
| Google Sheets | Retrieves student records from the spreadsheet. |
| IF | Checks whether the Name field is not empty. |
| Aggregate | Combines all retrieved records into one item. |
| Edit Fields | Creates the email subject and formatted email body. |
| Gmail | Sends the consolidated email. |

## 5. Sample Google Sheets Data

The Google Sheet contains the following columns:

- Name
- Course
- Status

Sample records:

| Name | Course | Status |
|---|---|---|
| Arun | GenAI | Enrolled |
| Priya | Data Analytics | Completed |
| Karthik | Python | Enrolled |
| Divya | Agentic AI | In Progress |
| Rahul | Machine Learning | Enrolled |

## 6. Email Output

**Subject:** Data Summary from Google Sheet

**Email Body:**

Hi,

Here is the latest data from the sheet:

Name: Arun  
Course: GenAI  
Status: Enrolled

Name: Priya  
Course: Data Analytics  
Status: Completed

Name: Karthik  
Course: Python  
Status: Enrolled

Name: Divya  
Course: Agentic AI  
Status: In Progress

Name: Rahul  
Course: Machine Learning  
Status: Enrolled

Regards,  
Your Automation Bot

## 7. Error Handling

The workflow includes an IF condition to check whether the Name field contains data.

- If valid records are available, the workflow proceeds to aggregation and email generation.
- If the Google Sheet is empty, the workflow stops without sending an email.
- The Aggregate node ensures that all records are combined into one item, resulting in one consolidated email rather than multiple emails.

## 8. Technologies Used

- n8n – Workflow automation
- Google Sheets – Data source
- Gmail – Email delivery
- Google Cloud Console – API and OAuth configuration

## 9. Setup Instructions

1. Import `workflow_gmail.json` into your n8n instance.
2. Create or select a Google Sheet with the required columns: Name, Course, and Status.
3. Configure Google Sheets OAuth credentials in n8n.
4. Configure Gmail OAuth credentials in n8n.
5. Replace the placeholder Google Sheet URL with your spreadsheet URL.
6. Replace the placeholder email address with the recipient's email address.
7. Execute the workflow manually and verify the email delivery.

## 10. Security Considerations

- OAuth credentials are configured and stored inside n8n.
- No access tokens, client secrets, or credential references are included in the shared workflow JSON.
- Spreadsheet URL and recipient email are represented by placeholders in the GitHub copy.

## 11. Expected Result

The workflow successfully retrieves all available student records, generates a readable email summary, and sends one consolidated email through Gmail.

When the spreadsheet is empty, no email is sent.

---

**Assignment:** CAIE Course Program – Week 3, Day 4 – Assignment 9  
**Project:** Google Sheets to Gmail Automation  
**Automation Platform:** n8n
