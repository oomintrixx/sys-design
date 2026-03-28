# System Design Interview Prep App — Design Spec

**Date:** 2026-03-28
**Status:** Approved

---

## Overview

A personal web app to help prepare for system design interviews. Combines a free-form Excalidraw drawing canvas with a structured panel for guided practice, instant AI feedback, and scoring checklists.

---

## Goals

- Simulate a real interview environment (whiteboard + interviewer feedback)
- Provide structured scoring so the user knows what to cover
- Support both predefined questions and user-inputted custom questions
- Personal use only — no auth, no multi-user, local file storage

---

## UI Layout

Split-pane layout:

**Left (~70%) — Excalidraw Canvas**
- Full-screen drawing area
- Quick-access toolbar for common system design components (server, database, cache, queue, CDN)
- Canvas state auto-saved every 30 seconds (debounced)

**Right (~30%) — Structured Panel with 3 Tabs**

1. **問題 Tab** — Question description, hints, and checklist progress bar
2. **評分清單 Tab** — Checkable scoring criteria with point weights; total score shown
3. **AI 反饋 Tab** — Chat interface for on-demand AI questions and full design review

**Top Bar**
- Current question title
- Countdown timer (45 minutes)
- Submit button → triggers full AI design review

---

## Architecture

**Tech Stack:**
- Framework: Next.js 14 (App Router)
- Canvas: `@excalidraw/excalidraw` (React component)
- AI: Claude API (`claude-sonnet-4-6`) via Next.js API Routes
- Storage: Local JSON files via `fs` in API routes

**Folder Structure:**
```
sys-design/
├── app/
│   ├── page.tsx                  # Home: question selection
│   ├── session/[id]/page.tsx     # Practice screen
│   └── api/
│       ├── ai/route.ts           # Claude API calls
│       ├── ai/generate-checklist/route.ts  # Auto-generate checklist for custom questions
│       └── sessions/route.ts     # Read/write session JSON files
├── components/
│   ├── Canvas.tsx                # Excalidraw wrapper
│   ├── QuestionPanel.tsx         # Right-side panel (tabs)
│   ├── Checklist.tsx             # Scoring checklist with weights
│   └── AIChat.tsx                # AI chat interface
├── data/
│   ├── questions.json            # Built-in question bank
│   └── sessions/                 # One JSON file per practice session
└── lib/
    └── claude.ts                 # Claude API client wrapper
```

---

## Question Bank

**Two entry points from the home page:**

1. **Built-in Questions** — 5 classic system design questions:
   - URL Shortener
   - Chat System
   - Instagram / Photo Sharing
   - Rate Limiter
   - Distributed Cache

2. **Custom Question Input** — User pastes or types any question description. Claude auto-generates:
   - A scoring checklist tailored to the question
   - A set of hints / suggested thinking directions
   - User can edit the generated checklist before starting

**Question data shape:**
```json
{
  "id": "url-shortener",
  "type": "preset",
  "title": "設計 URL 縮短服務",
  "difficulty": "medium",
  "description": "設計類似 bit.ly 的服務，支援每日 1 億次讀取、100 萬次寫入。",
  "hints": ["如何生成短 ID？", "讀寫比例如何影響架構？", "快取策略？"],
  "checklist": [
    { "id": "requirements", "label": "釐清需求與規模", "weight": 10 },
    { "id": "api-design", "label": "定義 API 介面", "weight": 15 },
    { "id": "hld", "label": "高層架構設計", "weight": 20 },
    { "id": "db-choice", "label": "資料庫選型與理由", "weight": 15 },
    { "id": "scale", "label": "處理高流量策略", "weight": 15 },
    { "id": "cache", "label": "快取設計", "weight": 10 },
    { "id": "fault-tolerance", "label": "容錯與備援", "weight": 10 },
    { "id": "bottleneck", "label": "識別瓶頸", "weight": 5 }
  ]
}
```

---

## Session Storage

Each practice session is saved as a JSON file in `data/sessions/`:

```json
{
  "id": "session-1234",
  "questionId": "url-shortener",
  "startedAt": "2026-03-28T10:00:00Z",
  "completedAt": null,
  "elapsed": 1800,
  "canvasState": { },
  "checklist": {
    "requirements": true,
    "api-design": false,
    "hld": true
  },
  "score": 45,
  "aiMessages": [
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": "..." }
  ],
  "finalReview": null
}
```

---

## AI Feedback

**Two modes:**

1. **On-demand chat** — User types a question in the AI 反饋 tab. Context sent to Claude:
   - Question description
   - Current checklist state (which items are checked)
   - Conversation history

2. **Submit for full review** — Triggered by the Submit button. Claude receives:
   - Question description + checklist
   - Excalidraw canvas exported as a text summary: extract element types (rectangles labeled "Load Balancer", arrows between them, etc.) from Excalidraw's JSON and convert to a readable list for Claude
   - Request for structured feedback: what's good, what's missing, score per checklist item

**Claude client (`lib/claude.ts`):**
- Wraps Anthropic SDK
- System prompt: acts as a senior software engineer conducting a system design interview
- Streaming responses for chat (feels responsive)

---

## Data Flow

```
1. Home page → select preset question OR input custom question
2. Custom question → POST /api/ai/generate-checklist → Claude generates checklist → user confirms
3. Session created → saved to data/sessions/<id>.json
4. User draws on Excalidraw → canvas state auto-saved every 30s (debounced)
5. User checks off checklist items → saved to session immediately
6. AI chat message → POST /api/ai → Claude responds with streaming
7. User clicks Submit → POST /api/ai (full review) → score + feedback displayed
8. Session marked completed, final review saved
```

---

## Error Handling

- Claude API failure: show error message in chat, allow retry
- Canvas save failure: warn user, retry on next change
- No session found: redirect to home

---

## Out of Scope

- User authentication
- Multi-user support
- Sharing sessions with others
- Mobile layout
- Exporting diagrams as images (nice-to-have, not required)
