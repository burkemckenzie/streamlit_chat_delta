# ClickUp Feedback Integration — How It Works & How to Wire It Up

This doc explains how the thumbs-up / thumbs-down feedback in AviChat ends up as a
task in ClickUp, and what you need to do to get the same thing working in your own
version of the chat app.

## Current status: STANDBY (Delta)

Feedback is switched **off** in this Delta copy. With `FEEDBACK_ENABLED` unset or
`false` ([app.py:67-71](app.py#L67-L71)):

- the thumbs up / thumbs down widgets are not shown, and
- `submit_feedback` returns immediately without calling the backend, so nothing
  can reach ClickUp from this app.

All the feedback code is still in place. To switch it on:

1. Make sure the Delta backend's `/feedback` endpoint is wired to the ClickUp list
   you want (see Option B below). The endpoint already exists on the Delta backend.
2. Set `FEEDBACK_ENABLED = true` in `.streamlit/secrets.toml` (and in the Streamlit
   Cloud secrets if deployed there), then restart the app.

Everything below describes how the feature works once it is on.

## The big picture (read this first)

The chat app does **not** talk to ClickUp directly. There are two pieces:

```
┌──────────────────┐   POST /feedback    ┌────────────────────────┐   ClickUp API   ┌─────────┐
│  Streamlit app   │ ──────────────────► │  Backend (Render)      │ ──────────────► │ ClickUp │
│  (this repo)     │   JSON payload      │  delta-f3pt.onrender…  │  creates task   │  list   │
└──────────────────┘                     └────────────────────────┘                 └─────────┘
```

- **This repo (the Streamlit frontend)** collects the feedback and POSTs a JSON
  payload to the backend's `/feedback` endpoint. That's *all* it does. There is no
  ClickUp token, list ID, or ClickUp API call anywhere in this repo.
- **The backend** (`delta-f3pt.onrender.com`, a separate codebase not in this repo)
  receives that payload and creates the ClickUp task. It holds the ClickUp
  credentials and decides which list the task goes into and how the task body is
  formatted.

So there is nothing "ClickUp-specific" to configure in the frontend. The frontend's
whole job is to hit an endpoint with the right payload. Where the tasks land is a
backend concern.

## Frontend flow (in this repo)

All of it lives in [app.py](app.py).

1. Every assistant message (except the greeting) renders a `st.feedback("thumbs")`
   widget — see [app.py:228-248](app.py#L228-L248).
2. **Thumbs up** → `submit_feedback(..., "positive", ...)` fires immediately.
3. **Thumbs down** → the app shows an optional comment box
   ([app.py:250-272](app.py#L250-L272)), and on submit calls
   `submit_feedback(..., "negative", ..., comment=..., history=...)`.
4. `submit_feedback` ([app.py:104-143](app.py#L104-L143)) builds the payload and does a
   fire-and-forget `requests.post` to `{backend_url}/feedback`. It is wrapped in a
   bare `try/except` — if the backend is down, the user never sees an error.

### The payload contract

This is the interface between frontend and backend. Send exactly this shape:

```json
{
  "feedback_type": "positive" | "negative",
  "query": "the user's question that prompted the response",
  "response": "the assistant's answer",
  "timestamp": "2026-07-23T12:00:00+00:00",   // ISO 8601, UTC
  "comment": "optional free-text from the user (negative only)",
  "history": [ {"role": "...", "content": "..."}, ... ]   // last ~5 turns, negative only
}
```

Authentication is a header, not a body field:

```
X-API-KEY: <the backend API key>
Content-Type: application/json
```

### Two quirks worth knowing (workarounds baked into the frontend)

These exist because the current backend only surfaces certain fields in the ClickUp
task body. They're in [app.py:114-130](app.py#L114-L130):

1. **The comment is duplicated into `response`.** The backend doesn't read the
   `comment` field into the ClickUp task, so the frontend appends the user's comment
   onto the end of the `response` string (with a `---` separator) so it shows up in
   the task body. It *also* still sends `comment` separately.
2. **Reporter identity is embedded in the text.** For negative feedback the app
   appends `From: Name <email> [tag]` (name/email/committee tag pulled from the
   logged-in user's session) into both `response` and `comment`, again so it appears
   in the ClickUp task no matter which field the backend renders.

> If your backend properly reads `comment` and has dedicated fields for reporter
> identity, you can drop both workarounds and send clean values. They only exist to
> compensate for how the current backend maps the payload into a ClickUp task.

## How to make it work on your version of chat

### Option A — you're pointing at the *same* backend

Easiest case. You just need the frontend to send the right request.

1. **Set the backend URL and API key.** In this repo they live in the `BACKENDS`
   dict ([app.py:60-65](app.py#L60-L65)) and `.streamlit/secrets.toml`:
   ```toml
   DELTA_API_KEY = "your-backend-api-key"
   ```
   ```python
   BACKENDS = {
       "Delta": {
           "url": "https://delta-f3pt.onrender.com",
           "key": st.secrets["DELTA_API_KEY"],
       }
   }
   ```
2. **Copy the `submit_feedback` function** ([app.py:104-143](app.py#L104-L143)) and the
   feedback widget block ([app.py:228-272](app.py#L228-L272)) into your app.
3. That's it — feedback will land in the *same* ClickUp list the current app uses,
   because the backend owns that mapping.

### Option B — you have your *own* backend and want your *own* ClickUp list

The frontend work is identical to Option A (point `BACKENDS.url`/`key` at your
backend, copy `submit_feedback` + the widgets). The real work is on **your backend**,
which must:

1. **Expose a `POST /feedback` endpoint** that accepts the payload above and checks
   the `X-API-KEY` header.
2. **Hold ClickUp credentials** (never put these in the frontend):
   - A ClickUp API token (Personal token, or an OAuth app token).
   - The **List ID** you want tasks created in.
3. **Create a task** by calling the ClickUp API:
   ```
   POST https://api.clickup.com/api/v2/list/{list_id}/task
   Authorization: <your ClickUp token>
   Content-Type: application/json

   {
     "name": "Negative feedback: <first ~60 chars of query>",
     "description": "**Query:** ...\n\n**Response:** ...\n\n**Comment:** ...\n**When:** <timestamp>",
     "tags": ["chat-feedback"]         // optional
   }
   ```
   Map `feedback_type` → however you want to triage (e.g. only create tasks for
   `negative`, or set a priority/status/tag based on it). Put `query`, `response`,
   `comment`, `timestamp`, and a trimmed `history` into the task `description`.

Once your backend can turn the payload into a ClickUp task, the frontend needs no
further changes.

> **Doing it with MCP instead of raw API?** If you're wiring this up through an agent
> that has the ClickUp MCP connector, the equivalent of the raw `POST .../task` call
> is the `clickup_create_task` tool (it takes a list ID, name, and description). Same
> idea — the backend/agent holds the connection, the frontend just sends the payload.

## Quick checklist for a new deployment

- [ ] Backend `/feedback` endpoint exists and validates `X-API-KEY`.
- [ ] Backend has a ClickUp token + target List ID (stored server-side, not in the app).
- [ ] Frontend `BACKENDS` dict points at your backend URL + key.
- [ ] `.streamlit/secrets.toml` has the backend API key.
- [ ] `submit_feedback` + the thumbs widgets copied into your `app.py`.
- [ ] `FEEDBACK_ENABLED = true` set in the app's secrets.
- [ ] Test: thumbs-down with a comment → task appears in the ClickUp list with the
      query, response, comment, and reporter identity all visible in the body.
- [ ] Decide whether you still need the "duplicate comment/identity into `response`"
      workarounds, or whether your backend reads those fields cleanly.
