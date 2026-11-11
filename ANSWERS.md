# Codebase walkthrough: Vercel "Chatbot" template (v3.1.0)

> The `package.json` (`"name": "chatbot", "version": "3.1.0"`) matches the open-source
> [vercel/chatbot](https://github.com/vercel/chatbot) template (live demo: https://chatbot.ai-sdk.dev/demo).
> This repo has no source code yet, so these answers come from the upstream v3.1.0 source.
> Paths are relative to that repo.

---

## 1. What does the app do, and who is it for?

It's a ChatGPT-style web app. You type a message, an LLM streams back a reply, and your
chats are saved in a sidebar history. On top of plain chat it has:

- **Model picker**: several models (OpenAI, xAI, Mistral, DeepSeek, Moonshot…) through the
  Vercel **AI Gateway**.
- **Tools**: the model can call `getWeather`, and it can create and edit **"artifacts"**
  (documents shown in a side panel: text, code that runs Python in the browser through
  Pyodide, spreadsheets, images).
- **File attachments** (stored in Vercel Blob), message voting (👍/👎), and public/private chats.
- **Guest mode**: you can chat without signing up.

**Who it's for:** developers. It's a **starter template** to fork when you want to build your
own AI chat product quickly. The intended users aren't end customers.

## 2. What is it built with?

| Area | Tools |
|---|---|
| Framework | **Next.js 16** (App Router, React Server Components, Server Actions), **React 19**, TypeScript |
| AI | **Vercel AI SDK** (`ai`, `@ai-sdk/react`), AI Gateway, `resumable-stream` + `redis` |
| Database | **PostgreSQL** (`postgres` driver) + **Drizzle ORM** / `drizzle-kit` for migrations |
| Auth | **Auth.js / NextAuth v5 (beta)**, `bcrypt-ts` for password hashing |
| UI | **Tailwind CSS 4**, **shadcn/ui** on **Radix UI**, `lucide-react` icons, `framer-motion`/`motion`, `sonner` toasts, `next-themes` |
| Rendering output | `streamdown` (streams Markdown, plus plugins for code/math/mermaid), `shiki`, `katex` |
| Editors | **ProseMirror** (text docs), **CodeMirror** (code), `react-data-grid` + `papaparse` (sheets) |
| Data fetching | `swr`, validation with **zod** |
| Infra / Vercel | `@vercel/blob`, `@vercel/functions`, `@vercel/analytics`, `@vercel/otel` (OpenTelemetry), `botid` (bot protection) |
| Dev tooling | **Biome** via **Ultracite** (lint/format), Husky + lint-staged (pre-commit), **Playwright** (e2e tests), `tsx`, React Compiler |

*Familiar vs. new:* most people know React/Next/Tailwind/TypeScript. The newer pieces are
usually the AI SDK, Drizzle, Auth.js v5, Streamdown, ProseMirror, botid, resumable-stream
and Ultracite.

## 3. Where does the app start? Which file renders the first page?

- `pnpm dev` runs `next dev`. Before Next builds a page, **`proxy.ts`** (Next 16's new name for
  `middleware.ts`) runs on every request (see Q7).
- **`app/layout.tsx`** is the root layout. It sets up `<html>`, fonts, `ThemeProvider` and
  NextAuth's `SessionProvider`.
- **`app/(chat)/layout.tsx`** wraps the `/` route. This is where the UI actually comes from:
  it loads the session with `auth()`, renders `AppSidebar`, and mounts
  **`<ChatShell />`** (`components/chat/shell.tsx`) inside `ActiveChatProvider`.
- **`app/(chat)/page.tsx`** is the file for `/`, but it only does `return null`.
  `app/(chat)/chat/[id]/page.tsx` does the same. The chat UI is kept alive in the
  *layout*, so switching chats doesn't remount it. The `useActiveChat` hook reads the chat id from the URL.

## 4. How is the project organised?

- **`app/`**: routes (Next.js App Router). Folders in parentheses are *route groups*: they
  organise files without adding a segment to the URL.
  - `app/(auth)/`: `login/`, `register/` pages, `auth.ts` + `auth.config.ts` (NextAuth
    setup), `actions.ts` (login/register server actions), `api/auth/...` (NextAuth handlers,
    guest sign-in).
  - `app/(chat)/`: the chat UI layout + pages, and the **API routes**: `api/chat` (send a
    message / stream a reply), `api/chat/[id]/stream` (resume a stream), `api/history`,
    `api/messages`, `api/vote`, `api/document`, `api/suggestions`, `api/files/upload`,
    `api/models`.
- **`components/`**: React UI.
  - `components/ui/`: generic shadcn/ui building blocks (button, dialog, sidebar…).
  - `components/ai-elements/`: reusable chat pieces (message, prompt input, reasoning, tool call).
  - `components/chat/`: the app-specific UI (shell, sidebar, messages, multimodal input,
    artifact panel, editors).
- **`lib/`**: non-UI logic.
  - `lib/db/`: `schema.ts` (tables), `queries.ts` (every DB read/write), `migrate.ts`, `migrations/`.
  - `lib/ai/`: `models.ts` (model list), `providers.ts` (gateway), `prompts.ts` (system
    prompt), `tools/` (functions the model can call), `entitlements.ts` (message limits).
  - also `errors.ts`, `ratelimit.ts` (Redis per-IP limit), `utils.ts`, `types.ts`, `editor/`.
- Also: `artifacts/` (client + server code for each artifact kind), `hooks/`, `tests/`.

## 5. Trace a flow: a user sends a message and gets a reply

1. **Click / Enter**: `components/chat/multimodal-input.tsx` → `submitForm()`. It changes the URL to
   `/chat/<chatId>` with `history.pushState` and calls `sendMessage({ role: "user", parts: [...files, {type:"text", text}] })`.
2. **Hook**: `sendMessage` comes from `useChat()` (AI SDK) in `hooks/use-active-chat.tsx`,
   configured with `new DefaultChatTransport({ api: "/api/chat" })`. It **POSTs** the chat id,
   the new message, the selected model and visibility.
3. **Proxy**: `proxy.ts` checks for a session cookie. If there isn't one, it redirects to the guest sign-in.
4. **API route**: `app/(chat)/api/chat/route.ts` → `POST`:
   - validates the body with zod (`schema.ts`)
   - runs `checkBotId()` and `auth()`. With no session it returns 401
   - `checkIpRateLimit()` (Redis) + `getMessageCountByUserId()` vs. `entitlements` (10 msgs/hour)
   - `getChatById(id)`. If the chat exists but belongs to another user it returns 403. If it doesn't exist,
     **`saveChat()`** → `INSERT INTO "Chat"` and starts generating a title in the background
   - loads earlier messages with `getMessagesByChatId()` and **`saveMessages()`** the user message
     → `INSERT INTO "Message_v2"`
5. **LLM call**: `streamText({ model: getLanguageModel(chatModel), instructions: systemPrompt(...), messages, tools })`
   sends the conversation through the AI Gateway to the provider. The model can call tools,
   such as `createDocument`, which writes to the `Document` table. It can take up to 5 steps (`stopWhen: isStepCount(5)`).
6. **Streaming back**: `createUIMessageStream` + `createUIMessageStreamResponse` send tokens back
   as Server-Sent Events. `useChat` updates `messages` as they arrive, and `components/chat/messages.tsx`
   re-renders, with Markdown rendered by Streamdown. The generated title arrives as a `data-chat-title` event.
7. **Persist the reply**: in `onEnd`, the assistant message(s) are saved with **`saveMessages()`**
   → `INSERT INTO "Message_v2"`. `updateChatTitleById()` stores the title.
   With `REDIS_URL` set, the stream is also saved as *resumable* (a `Stream` row + Redis).

## 6. Where is the data stored, and what do the tables look like?

**PostgreSQL** (Neon on Vercel), reached through Drizzle (`lib/db/queries.ts`:
`postgres(process.env.POSTGRES_URL)`). Uploaded files go to **Vercel Blob**. Redis is optional
and used for rate limiting and resumable streams. The schema is in `lib/db/schema.ts`:

| Table | Key columns | Relations |
|---|---|---|
| `User` | `id` (uuid PK), `email`, `password` (bcrypt hash, nullable), `name`, `image`, `isAnonymous`, `emailVerified`, `createdAt`, `updatedAt` | — |
| `Chat` | `id` (PK), `title`, `userId`, `visibility` (`public`/`private`), `createdAt` | `userId` → User |
| `Message_v2` | `id` (PK), `chatId`, `role` (user/assistant), `parts` (JSON), `attachments` (JSON), `createdAt` | `chatId` → Chat |
| `Vote_v2` | `chatId`, `messageId`, `isUpvoted` — PK (chatId, messageId) | → Chat, → Message_v2 |
| `Document` | `id`, `createdAt`, `title`, `content`, `kind` (text/code/image/sheet), `userId` — **PK (id, createdAt)** | → User |
| `Suggestion` | `id` (PK), `documentId`, `documentCreatedAt`, `originalText`, `suggestedText`, `description`, `isResolved`, `userId` | → Document (composite FK), → User |
| `Stream` | `id` (PK), `chatId`, `createdAt` | → Chat |

```
User 1─* Chat 1─* Message_v2 1─* Vote_v2
User 1─* Document(id, createdAt) 1─* Suggestion
Chat 1─* Stream
```

Note: messages keep their content as a JSON array of **`parts`** (text, file, reasoning, tool calls…),
not a single `content` string. The `_v2` names come from an older migration that changed
this format.

## 7. How does the app know who's logged in, and what blocks logged-out users?

**Identification (Auth.js / NextAuth v5, `app/(auth)/auth.ts`):**
- Two **Credentials** providers: email + password (checked with `bcrypt` against `User.password`),
  and `"guest"`, which creates a throwaway user with email `guest-<timestamp>`.
- Sessions use a **JWT** stored in an HTTP-only cookie. The `jwt`/`session` callbacks add
  `id` and `type` (`"guest"` | `"regular"`) to it.
- On the server, code calls **`auth()`** to get `session.user`. On the client, `SessionProvider`/`useSession`.

**Protection, in three layers:**
1. **`proxy.ts`** (runs before every matched route): `getToken()` reads the JWT cookie. **If there's no
   token, it redirects to `/api/auth/guest?redirectUrl=...`**, which signs you in as a guest and
   sends you back. So a fully logged-out user never sees the chat UI. They become a guest
   automatically. Logged-in *regular* users who visit `/login` or `/register` get redirected to `/`.
2. **Every API route checks again**: `const session = await auth(); if (!session?.user) return 401`
   (e.g. `api/chat`, `api/history`, `api/vote`).
3. **Ownership checks**: e.g. `chat.userId !== session.user.id` returns 403 in `api/chat` and
   `DELETE`. `api/messages` makes other users' chats read-only and hides private ones.

Guest vs. regular is told apart by `guestRegex = /^guest-\d+$/` on the email (`lib/constants.ts`).

## 8. Something new, researched and explained: resumable streams

**Question:** what are `resumable-stream`, the `Stream` table and `app/(chat)/api/chat/[id]/stream/route.ts` for?

**Problem:** an AI reply streams over one HTTP response for up to 60 s (`maxDuration = 60`).
If the user refreshes the page, switches tab on mobile, or the network drops, the
connection closes. The model keeps generating on the server, but the browser has lost
everything it hasn't received yet.

**Solution:**
1. When `/api/chat` starts a response, `consumeSseStream` generates a `streamId`, saves it in the
   **`Stream`** table (`createStreamId`), and hands the SSE stream to
   `streamContext.createNewResumableStream(streamId, ...)`. This library **writes every chunk into Redis**
   (Redis pub/sub + a buffer) while it's sent to the client.
2. `createResumableStreamContext({ waitUntil: after })` uses Next's `after()` so the serverless
   function stays alive until the stream finishes, even if the client has disconnected.
3. When an old chat is opened and its last message is from the user (so the reply never arrived),
   `hooks/use-auto-resume.ts` calls `useChat`'s `resumeStream()`. That sends a **GET** to
   `/api/chat/[id]/stream`. In the full design, that route looks up the latest `streamId` for the chat
   and calls `resumeExistingStream(streamId)`. It **replays the chunks already in Redis and then continues
   with live ones**.
4. Without `REDIS_URL` the feature switches itself off and normal streaming still works.

**The surprise from reading the code:** in v3.1.0, `app/(chat)/api/chat/[id]/stream/route.ts` is only
`export function GET() { return new Response(null, { status: 204 }); }`. The server side still
**writes** streams to Redis and the `Stream` table, and the client still **asks** to resume. But the
endpoint answers "204 No Content", so nothing is replayed right now. The read side of the feature has
been switched off, and only the plumbing is left. Lesson: the README and the package list don't prove
a feature works. You have to read the route.

**Why it matters:** when the read side is connected, the chat survives refreshes and flaky
mobile networks, which a production AI app needs. To turn it back on, implement the GET route with
`getStreamIdsByChatId()` + `getStreamContext().resumeExistingStream()`.
