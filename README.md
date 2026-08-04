# 🤖 AI Telegram Assistant

<p align="center">

![n8n](https://img.shields.io/badge/Built%20With-n8n-orange)
![Groq](https://img.shields.io/badge/LLM-Groq-blue)
![Telegram](https://img.shields.io/badge/API-Telegram-2CA5E0)
![Automation](https://img.shields.io/badge/Automation-AI-success)

</p>

---

## 📌 Overview

AI Telegram Assistant is a conversational AI bot built with **n8n** that listens for incoming Telegram messages, processes them through an AI Agent powered by **Groq Llama 3**, and replies automatically in real time.

It acts like a personal AI assistant living inside Telegram — able to answer questions, hold context across a conversation, and respond instantly to any message sent to the bot.

---

# 🚀 Features

✅ Listens for new Telegram messages automatically

✅ Uses AI (Groq Llama 3) to generate responses

✅ Maintains conversation memory for context-aware replies

✅ Sends replies back to the user instantly via Telegram

✅ Easily extendable with Tools (APIs, calculators, search, etc.)

✅ Fully automated — no manual intervention needed

---

# 🏗 Workflow Architecture

```
             Telegram Trigger
                     │
                     ▼
            AI Agent (Groq Llama 3)
                     │
                     ▼
          Send a Text Message (Telegram)
```

The **AI Agent** node is connected to:
- **Chat Model** → Groq Chat Model (Llama 3)
- **Memory** → retains conversation history
- **Tool** → optional external tools/APIs the agent can call

---

# 📂 Tech Stack

| Technology | Purpose |
|------------|----------|
| n8n | Workflow Automation |
| Telegram Bot API | Message Trigger & Reply |
| Groq API | AI Response Generation |
| Llama 3 | Language Model |

---

# 💬 Example Conversation

**User:** Do you know Sukkur IBA?

**Bot:** You're referring to the Sukkur Institute of Business Administration (IBA) in Pakistan — a reputable institution offering academic programs in business, management, and related fields.

**User:** Computer Systems Engineering in Sukkur IBA

**Bot:** Sukkur IBA University offers a Bachelor's degree in Computer Systems Engineering, a 4-year program covering computer hardware, software, and networking.

---

# 📸 Screenshots

## Workflow Overview

![Workflow](workflow.png)

## Live Telegram Demo

![Telegram Chat Demo](telegram-chat-demo.png)

## Bot Conversation Example

![Telegram Chat Demo 2](telegram-chat-demo-2.jpeg)

## Chats List

![Telegram Chat List](telegram-chat-list.jpeg)

---

# 📁 Project Structure

```
AI-Telegram-Assistant
│
├── workflow/
│      telegram-ai-assistant.json
│
├── workflow.png
├── telegram-chat-demo.png
├── telegram-chat-demo-2.jpeg
├── telegram-chat-list.jpeg
│
├── README.md
│
└── LICENSE
```

---

# ⚙️ Setup

## Clone Repository

```bash
git clone https://github.com/yourusername/AI-Telegram-Assistant.git
```

Import the workflow into n8n.

Configure:

- Telegram Bot Token (via [BotFather](https://t.me/BotFather))
- Groq API Key

Activate the workflow, then message your bot on Telegram to start chatting.

---

# 🔐 Environment Variables

```
GROQ_API_KEY=

TELEGRAM_BOT_TOKEN=
```

---

# 📈 Future Improvements

- Voice message support
- Image understanding
- Persistent long-term memory (vector database)
- Multi-language support
- Group chat support
- Custom tool integrations (search, calendar, weather, etc.)

---

# 💼 Use Cases

- Personal AI Assistant
- Customer Support Bot
- FAQ / Knowledge Base Bot
- Educational Q&A Bot
- Lead Qualification on Telegram

---

# 👨‍💻 Author

**Khalid Hussain**

AI Automation Engineer

GitHub:
https://github.com/khalid-engineer

LinkedIn:
(Add your LinkedIn URL)

---

# ⭐ If you found this project useful...

Please consider giving this repository a ⭐ Star.
