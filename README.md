# Personal AI Assistant

An n8n-based AI assistant prototype that processes Telegram text, voice notes and photos, then routes requests to specialized agents.

## Features

- Multimodal input: text, Groq Whisper transcription and image text extraction.
- Intent classification and specialized email, calendar, finance and general conversation agents.
- Gmail, Google Calendar and Google Sheets tool integrations.
- Chat memory scoped to a Telegram chat.
- An owner-only input gate.

## Architecture

```mermaid
flowchart TD
  T[Telegram] --> A[Owner check] --> S[Input router]
  S -->|Text| N[Normalize]
  S -->|Voice| V[Transcription] --> N
  S -->|Photo| P[Image extraction] --> N
  N --> C[Intent classifier]
  C --> E[Email agent] --> GM[Gmail]
  C --> K[Calendar agent] --> GC[Google Calendar]
  C --> F[Finance agent] --> GS[Google Sheets]
  C --> G[General agent]
  E --> R[Telegram reply]
  K --> R
  F --> R
  G --> R
```

## Setup

Import `workflows/personal-ai-assistant.json` into n8n. The template is inactive and does not contain account credentials. Configure a test Telegram bot, Groq, OpenAI and the Google integrations. Set your numeric Telegram owner ID in the authorization node. Select a disposable calendar and the same test spreadsheet in each finance tool. See the sample transaction columns and the manual test plan.

Start with read-only tools. Before enabling write tools, implement a deterministic confirmation gate independent of model prompts. Use test accounts and synthetic data only.

## Project status

Personal learning prototype; the public export is a sanitized template with structurally checked connections. Live integration verification is not included.
