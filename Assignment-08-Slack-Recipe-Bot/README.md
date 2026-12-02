# Assignment 8 – Slack Recipe Bot

## 1. Overview
An automated Slack Recipe Bot built using n8n and OpenAI. It receives a recipe name from Slack and generates a list of required ingredients with approximate quantities.

## 2. Workflow Architecture

Slack Trigger → IF → Edit Fields → Basic LLM Chain → Slack Send Message

## 3. Technologies Used
- n8n – Workflow automation
- Slack – User interaction
- OpenAI GPT-4o-mini – AI-powered ingredient generation

## 4. Key Features
- Receives recipe requests through Slack.
- Generates ingredient and product lists.
- Provides approximate quantities.
- Sends responses back to the same Slack channel.
- Filters bot messages to prevent unwanted loops.

## 5. Setup Instructions
1. Import `workflow.json` into n8n.
2. Configure your own Slack credentials.
3. Configure your own OpenAI credentials.
4. Replace the placeholder Slack channel ID with your channel ID.
5. Test the workflow before activating it.

## 6. Files
- `workflow.json` – Sanitized n8n workflow export.

## 7. Security
This repository contains a sanitized workflow template. No API keys or authentication tokens are included.
