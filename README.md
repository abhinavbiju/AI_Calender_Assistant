# AI Calendar Assistant

An AI-powered calendar assistant built with **n8n** that uses **ChatGPT** to intelligently manage your **Google Calendar**. Chat naturally with the assistant to create, update, and query calendar events — no manual scheduling required.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Install and Launch n8n](#1-install-and-launch-n8n)
  - [2. Set Up Google Calendar Integration](#2-set-up-google-calendar-integration)
  - [3. Set Up ChatGPT Integration](#3-set-up-chatgpt-integration)
  - [4. Build the Workflow](#4-build-the-workflow)
  - [5. Configure Dynamic Expressions](#5-configure-dynamic-expressions)
  - [6. Customize the System Message](#6-customize-the-system-message)
- [Prompt Engineering](#prompt-engineering)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Technologies Used](#technologies-used)
- [License](#license)

---

## Overview

Manually managing a calendar is tedious. This project solves that by wiring together an AI workflow in **n8n** — a low-code automation platform — so you can simply tell the assistant what you need and it handles the rest.

**What you'll build:**

1. An AI workflow using n8n as the orchestration layer.
2. ChatGPT integration for natural-language understanding and response generation.
3. Google Calendar integration for creating, reading, updating, and deleting events.
4. Dynamic expressions that inject real-time data (like the current date and time) into prompts for accurate scheduling.
5. A finely tuned system message that gives the assistant its personality and scheduling rules.

---

## Features

- **Natural Language Scheduling** — Tell the assistant "Schedule a team standup every weekday at 9 AM" and it creates the events for you.
- **Smart Date/Time Handling** — Dynamic expressions feed the current date and time into every request so the assistant always knows "today."
- **Event Queries** — Ask "What do I have on Thursday?" and get an instant summary.
- **Customizable Personality** — Prompt engineering lets you shape the assistant's tone, verbosity, and behavior.
- **Extensible Workflow** — n8n's node-based editor makes it easy to add new tools, services, or logic branches.

---

## Architecture

```
┌──────────┐       ┌──────────┐       ┌─────────────────┐
│  User    │──────▶│  n8n     │──────▶│  ChatGPT (API)  │
│  Input   │       │ Workflow │◀──────│  (OpenAI)       │
└──────────┘       │          │       └─────────────────┘
                   │          │
                   │          │──────▶┌─────────────────┐
                   │          │◀──────│ Google Calendar  │
                   └──────────┘       │ (API)           │
                                      └─────────────────┘
```

1. The user sends a message (via chat trigger or webhook).
2. n8n routes the message to ChatGPT with a system message and dynamic context.
3. ChatGPT interprets the intent and returns structured instructions.
4. n8n executes the corresponding Google Calendar action (create, read, update, delete).
5. The result is returned to the user.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **n8n** | Self-hosted or n8n Cloud account ([n8n.io](https://n8n.io)) |
| **OpenAI API Key** | Obtain from [platform.openai.com](https://platform.openai.com) |
| **Google Account** | With Google Calendar enabled |
| **Google OAuth Credentials** | Client ID and Client Secret from the [Google Cloud Console](https://console.cloud.google.com) |
| **Node.js** (self-hosted only) | v18 or later |

---

## Getting Started

### 1. Install and Launch n8n

**Option A — npm (self-hosted):**

```bash
npm install -g n8n
n8n start
```

**Option B — Docker:**

```bash
docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n
```

**Option C — n8n Cloud:**

Sign up at [n8n.io/cloud](https://n8n.io/cloud) and open the editor — no installation needed.

Once running, open the n8n editor at `http://localhost:5678` (self-hosted) or your cloud URL.

### 2. Set Up Google Calendar Integration

1. Go to the [Google Cloud Console](https://console.cloud.google.com).
2. Create a new project (or select an existing one).
3. Enable the **Google Calendar API** under *APIs & Services > Library*.
4. Create **OAuth 2.0 credentials** under *APIs & Services > Credentials*.
   - Application type: **Web application**
   - Authorized redirect URI: `http://localhost:5678/rest/oauth2-credential/callback` (adjust for your n8n host)
5. In n8n, add a new **Google Calendar** credential and paste your Client ID and Client Secret.
6. Click **Connect** and authorize access to your Google account.

### 3. Set Up ChatGPT Integration

1. Log in to [platform.openai.com](https://platform.openai.com) and generate an API key.
2. In n8n, add a new **OpenAI** credential and paste your API key.
3. Verify the credential connects successfully.

### 4. Build the Workflow

Create a new workflow in n8n with the following node structure:

1. **Chat Trigger** — Captures user messages (or use a Webhook node for API-based access).
2. **AI Agent** — The core node that orchestrates communication with ChatGPT and connected tools.
3. **OpenAI Chat Model** — Connected to the AI Agent as the language model (use `gpt-4` or `gpt-3.5-turbo`).
4. **Google Calendar Tool** — Connected to the AI Agent as a tool so ChatGPT can read and write calendar events.

Connect the nodes:

```
Chat Trigger  ──▶  AI Agent
                     ├── OpenAI Chat Model (sub-node)
                     └── Google Calendar Tool (sub-node)
```

### 5. Configure Dynamic Expressions

To ensure the assistant always knows the current date and time, use n8n's built-in expressions in your system message or node parameters:

```
Current date and time: {{ $now.toISO() }}
Current timezone: {{ $now.format('z') }}
```

These expressions evaluate at runtime so the assistant never relies on stale context. Add them to the **System Message** field of the AI Agent node.

### 6. Customize the System Message

The system message defines who the assistant is and how it behaves. Configure it in the AI Agent node's **System Message** field. Example:

```
You are a helpful and friendly AI calendar assistant. Your job is to help the
user manage their Google Calendar efficiently.

Current date and time: {{ $now.toISO() }}

Rules:
- Always confirm event details before creating them.
- Use the user's timezone for all scheduling.
- When the user asks about availability, check for conflicts first.
- Respond in a concise, professional tone.
- If a request is ambiguous, ask a clarifying question.
```

---

## Prompt Engineering

Fine-tuning the system message is key to a great assistant experience. Here are some strategies used in this project:

### Personality and Tone

Control how the assistant communicates:

```
You are a witty but professional scheduling assistant named "Cal."
Keep responses short and actionable. Use bullet points for event summaries.
```

### Guardrails

Prevent the assistant from going off-topic:

```
You can ONLY help with calendar-related tasks. If the user asks about
something unrelated, politely redirect them.
```

### Date Awareness

Inject temporal context so the model handles relative dates ("tomorrow", "next Friday") correctly:

```
The current date and time is {{ $now.toISO() }}.
The user's timezone is {{ $now.format('z') }}.
Always interpret relative dates based on this context.
```

### Output Formatting

Guide the model to return structured information:

```
When listing events, use this format:
- [TIME] EVENT_NAME (DURATION)

Example:
- [9:00 AM] Team Standup (30 min)
- [2:00 PM] Design Review (1 hr)
```

---

## Usage

1. Open the n8n editor and navigate to your workflow.
2. Click **Execute Workflow** (or activate it for production use).
3. Open the chat panel (if using the Chat Trigger) and start chatting:

| You say | The assistant does |
|---|---|
| "Schedule a meeting with Alex tomorrow at 3 PM for 1 hour" | Creates a Google Calendar event for tomorrow, 3:00–4:00 PM, titled "Meeting with Alex" |
| "What's on my calendar this Friday?" | Queries Google Calendar and returns a summary of Friday's events |
| "Move my 2 PM meeting to 4 PM" | Updates the existing event's start and end time |
| "Cancel the design review on Thursday" | Deletes the matching event |

---

## Troubleshooting

| Issue | Solution |
|---|---|
| **Google Calendar credential fails to connect** | Double-check your OAuth redirect URI matches your n8n host. Ensure the Calendar API is enabled in Google Cloud Console. |
| **ChatGPT returns generic or incorrect dates** | Verify the dynamic expression `{{ $now.toISO() }}` is present in your system message so the model knows the current date. |
| **Events created in the wrong timezone** | Add an explicit timezone instruction to the system message and ensure your Google Calendar timezone settings are correct. |
| **n8n workflow errors on execution** | Check the execution log in n8n for detailed error messages. Common causes: expired credentials, API rate limits, or malformed expressions. |
| **Assistant responds to non-calendar queries** | Strengthen the guardrails in your system message (see [Prompt Engineering](#prompt-engineering)). |

---

## Technologies Used

- **[n8n](https://n8n.io)** — Open-source workflow automation platform
- **[OpenAI ChatGPT](https://openai.com)** — Large language model for natural-language understanding
- **[Google Calendar API](https://developers.google.com/calendar)** — Programmatic access to Google Calendar

---

## License

This project is open source and available under the [MIT License](LICENSE).
