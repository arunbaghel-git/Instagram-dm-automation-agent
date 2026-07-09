# Instagram AI DM Agent

An AI-powered Instagram Direct Message automation built with **n8n**, **OpenAI**, and the **Meta Graph API**.

The workflow listens for incoming Instagram Direct Messages, retrieves conversation history, generates contextual AI responses using OpenAI, and automatically sends replies back to users.

---

## Features

- 🤖 AI-powered Instagram DM replies
- 💬 Conversation history support
- 🧠 Context-aware responses using GPT-4o-mini
- ⚡ Fully automated workflow with n8n
- 🔗 Meta Graph API integration
- 📥 Instagram Messaging API
- 🛠 Custom JavaScript nodes
- 🎯 Lead generation and customer engagement

---

## Tech Stack

- n8n
- OpenAI GPT-4o-mini
- Meta Graph API
- Instagram Messaging API
- Facebook Business Platform
- JavaScript
- REST APIs

---

## Project Structure

```
instagram-dm-agent/
│
├── README.md                    # Project overview
│
├── docker/
│   ├── docker-compose.yml
│
├── docs/
│   ├── ARCHITECTURE.md
│
├── n8n-workflow/
│   └── Instagram-DM-Agent.json
│
├── screenshots/
│   ├── workflow.png
│   ├── meta-app-dashboard.png
```

---

## Prerequisites

Before importing the workflow, configure the following.

### 1. Meta Developer Account

Create a Meta Developer account.

https://developers.facebook.com/

---

### 2. Meta Developer App

Create a Business App.

---

### 3. Facebook Business Page

Create or use an existing Facebook Page.

---

### 4. Instagram Professional Account

Requirements:

- Instagram Professional Account
- Connected to Facebook Page

---

### 5. Enable Instagram Messaging

Inside your Meta App, add the Instagram product and enable Instagram Messaging.

---

## Required Permissions

Grant the required permissions.

- instagram_basic
- instagram_manage_messages
- pages_manage_metadata
- pages_read_engagement
- pages_show_list

Depending on your implementation you may also require:

- business_management

---

## Webhook Configuration

Configure a webhook inside your Meta App.

Subscribe to:

- messages

Example:

Webhook URL

```
https://your-domain.com/webhook/instagram
```

Verify Token

```
YOUR_VERIFY_TOKEN
```

---

## OpenAI Configuration

Create an OpenAI credential inside n8n.

Model used:

```
GPT-4o-mini
```

---

## Import Workflow

1. Open n8n
2. Import `Instagram DM Agent.json`
3. Replace placeholder credentials
4. Activate workflow

---

## Environment Variables

Never commit production credentials.

Replace:

```
YOUR_META_ACCESS_TOKEN

YOUR_VERIFY_TOKEN

YOUR_OPENAI_API_KEY
```

---

## Security

This repository intentionally excludes:

- Meta Access Tokens
- OpenAI API Keys
- Verify Tokens
- Production Credentials

---

## Workflow Overview

```
Instagram DM

↓

Instagram Trigger

↓

Validate Request

↓

Find Conversation

↓

Retrieve Conversation History

↓

Format History

↓

Generate AI Response

↓

Wait

↓

Reply to User
```

For a detailed explanation of every node, see **ARCHITECTURE.md**

---

## Skills Demonstrated

- Workflow Automation
- AI Integration
- Prompt Engineering
- Meta Graph API
- Instagram Messaging API
- REST APIs
- JavaScript
- Webhooks
- Conversation Memory
- Business Automation

---

## License