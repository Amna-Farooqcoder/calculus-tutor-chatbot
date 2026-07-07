# calculus-tutor-chatbot
An AI-powered calculus tutor chatbot built with n8n and Google Gemini — simplifies concepts, solves problems, and guides students through calculus, patiently and interactively.
# Calculus Tutor AI Chatbot

**File:** `calculus-tutor-chatbot.json`

An AI-powered chatbot agent that acts as a patient calculus tutor named "Abdullah" — simplifying concepts, solving problems, and guiding students toward mathematical confidence through natural conversation. The agent also has memory and can log conversation data to Google Sheets via a built-in tool.

**Flow:**
Webhook → When Chat Message Received → AI Agent (Groq Chat Model + Simple Memory + Google Sheets Tool) → Respond to Webhook

## Tech used
- n8n (workflow orchestration)
- Groq (LLM / chat model)
- n8n Simple Memory (conversation context)
- Google Sheets API (used as an agent tool to append rows)
- Webhook-based chat interface

## How it works
1. A user sends a message through the chat webhook.
2. The **AI Agent** node processes the message using the **Groq Chat Model**, while **Simple Memory** keeps track of conversation history for context.
3. The agent has access to a **Google Sheets tool**, allowing it to append relevant data to a sheet when needed as part of its response.
4. The final response is sent back to the user via the **Respond to Webhook** node.

## About Me
Built by Amna Farooq, BSc Mathematics with AI student at UET Lahore, as part of hands-on exploration into AI automation and agentic workflows.

GitHub: [github.com/Amna-Farooqcoder](https://github.com/Amna-Farooqcoder)
