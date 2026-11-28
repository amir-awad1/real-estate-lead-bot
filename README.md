# Real Estate Lead Qualification Bot

A Telegram chatbot built with n8n that talks to potential real estate clients, qualifies them with a scoring system, and logs the results to Google Sheets for the sales team.

## The Problem
Real estate sales teams waste time on unqualified leads. This bot asks the right questions, scores each lead automatically, and tells the team who to call first.

## How It Works
Telegram Trigger -> AI Agent (with memory) -> Code node (parse reply) -> If node -> Google Sheets (append lead)
                                                                      -> Telegram (reply to client)

1. The client messages the bot on Telegram.
2. The AI agent asks one question at a time (property type, buy/rent, new/resale, first purchase, timeline, budget), then name and phone.
3. When all answers are collected, the agent returns a structured JSON block with the lead data and score.
4. A Code node separates the friendly message from the JSON.
5. The client gets a thank-you message, and the lead is saved in Google Sheets.

## Lead Scoring
| Question | Answers (points) |
|---|---|
| Property Type | Apartment (10), Villa (15), Commercial (10) |
| Buy or Rent | Buy (15), Rent (5) |
| New or Resale | New (10), Resale (10) |
| First Property Purchase | Yes (5), No (10) |
| Timeline | Immediately (20), Within 1 month (15), 1-3 months (10), 3-6 months (5), 6+ months (0) |
| Budget | Above $1M (20), $700K-$1M (15), $400K-$700K (10), $200K-$400K (5), Below $200K (0) |

Classification: HOT (70+), WARM (45-69), COLD (below 45).

## Tech Stack
- n8n (workflow automation)
- OpenRouter (LLM)
- Telegram Bot API
- Google Sheets

## Screenshots
![Workflow](images/workflow.png)
![Conversation](images/chat.png)

## Setup
1. Import the workflow JSON into n8n.
2. Add your own credentials: Telegram bot token, OpenRouter API key, Google Sheets account.
3. Activate the workflow.

## What I Learned
- Handling Telegram parse errors when the AI output contains tags.
- Keeping separate memory per user with session IDs.
- Writing prompts that collect structured data in a natural conversation.

## Status
Working prototype, tested manually.
