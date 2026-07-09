# Architecture

This document explains the complete workflow architecture.

---

# High Level Flow

```
Instagram User
        │
        ▼
Instagram Business Account
        │
        ▼
Facebook Business Page
        │
        ▼
Meta Developer App
        │
Webhook Event
        │
        ▼
n8n Workflow
        │
        ▼
OpenAI
        │
        ▼
Instagram Reply
```

---

# Workflow Breakdown

## 1. Instagram Trigger

Receives incoming Direct Messages from Instagram using the configured webhook.

Output:

- Sender ID
- Recipient ID
- Message Text

---

## 2. Message Validation

Checks:

- Message is not empty
- Message is intended for the connected Instagram account

Invalid requests are ignored.

---

## 3. Find Conversation

Uses the Meta Graph API to retrieve available conversations.

Purpose:

Identify which conversation belongs to the current sender.

---

## 4. Match Sender

Custom JavaScript compares:

Sender ID

↓

Conversation Participants

↓

Matching Conversation ID

Output:

```
conversation_id
```

---

## 5. Retrieve Conversation History

Uses:

```
GET /{conversation-id}/messages
```

Collects:

- User messages
- Previous AI replies
- Timestamps

Supports pagination until the full history is retrieved.

---

## 6. Format Conversation

Transforms API data into readable chat history.

Example:

```
From: User

Message: Hello

From: Assistant

Message: Welcome!
```

This formatted history becomes the context for the AI model.

---

## 7. AI Response Generation

OpenAI receives:

- System Prompt
- Conversation History
- Latest User Message

Model:

```
GPT-4o-mini
```

Produces a context-aware response while following the configured business rules.

---

## 8. Wait Node

Introduces a short delay before sending the response.

Benefits:

- More natural conversation flow
- Prevents rapid consecutive replies

---

## 9. Send Reply

Uses the Meta Graph API.

```
POST /me/messages
```

Payload:

```
Recipient ID

↓

Generated AI Response
```

The message is delivered back to Instagram.

---

# Meta Components

```
Meta Developer App

│

├── Instagram Product

├── Webhooks

├── Permissions

└── Access Token
```

---

# Required Meta Configuration

## Accounts

- Meta Developer Account
- Facebook Business Page
- Instagram Professional Account

---

## Required Permissions

- instagram_basic
- instagram_manage_messages
- pages_manage_metadata
- pages_read_engagement
- pages_show_list

---

## External Services

| Service | Purpose |
|---------|----------|
| Meta Graph API | Instagram messaging |
| OpenAI API | AI responses |
| n8n | Workflow automation |

---

# Security Considerations

Never expose:

- Meta Access Tokens
- Verify Tokens
- OpenAI API Keys
- Production Webhook URLs

Use n8n Credentials or environment variables instead of hardcoding secrets.

---

# Future Improvements

- Multi-language support
- Human handoff
- CRM integration
- Analytics dashboard
- Message queue
- Rate limiting
- Redis conversation cache
- Vector database for long-term memory
- RAG knowledge base integration

---

# End-to-End Flow

```
Instagram User

↓

Instagram Messaging API

↓

Meta Graph API

↓

Webhook

↓

n8n Trigger

↓

Validate Message

↓

Find Conversation

↓

Fetch Conversation History

↓

Format Conversation

↓

OpenAI

↓

Generate Reply

↓

Meta Graph API

↓

Instagram User
```