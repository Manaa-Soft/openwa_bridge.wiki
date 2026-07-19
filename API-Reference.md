# API Reference

## OpenWA REST Endpoints

All endpoints are relative to: `http://<host>:2785/api/sessions/<sessionId>/`

Authentication: `X-API-Key: <api_key>` header on all requests.

---

### Messages

#### POST /messages/send-text

Send a plain text message.

```json
{
  "chatId": "967777715787@c.us",
  "text": "Hello world"
}
```

#### POST /messages/send-image

Send an image. Supports URL or base64.

```json
{
  "chatId": "967777715787@c.us",
  "url": "https://example.com/image.png",
  "caption": "Optional caption"
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `chatId` | string | Yes | `phone@c.us` or `groupId@g.us` |
| `url` | string | One of url/base64 | HTTP(S) URL to image |
| `base64` | string | One of url/base64 | Raw base64 data (no `data:` prefix) |
| `mimetype` | string | When using base64 | e.g. `image/png`, `image/jpeg` |
| `filename` | string | No | Max 255 chars |
| `caption` | string | No | Max 1024 chars |
| `mentions` | string[] | No | WIDs to @mention |

#### POST /messages/send-video

Same structure as send-image but for video.

#### POST /messages/send-audio

```json
{
  "chatId": "967777715787@c.us",
  "url": "https://example.com/audio.mp3"
}
```

#### POST /messages/send-document

```json
{
  "chatId": "967777715787@c.us",
  "url": "https://example.com/file.pdf",
  "filename": "invoice.pdf"
}
```

#### POST /messages/send-template

Send a stored template with variable substitution. **Text-only** — renders header+body+footer, joins with `\n\n`, sends as plain text.

```json
{
  "chatId": "967777715787@c.us",
  "templateId": "85f89390-6054-4d79-a4f0-15b973a38c60",
  "vars": {
    "param1": "Faissal Mannaa",
    "param2": "ACC-SINV-2026-00047",
    "param3": "50"
  }
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `chatId` | string | Yes | |
| `templateId` | string | Conditional | Required when `templateName` absent |
| `templateName` | string | Conditional | Required when `templateId` absent |
| `vars` | Record<string,string> | No | Keys match `{{key}}` in template |

> **Important**: send-template is **always** text-only. For image headers, use the two-step approach (send-image first, then send-template).

#### POST /messages/reply

Reply to a specific message with a quote.

```json
{
  "chatId": "967777715787@c.us",
  "quotedMessageId": "true_967777715787@c.us_3EB0...",
  "text": "This is my reply"
}
```

#### POST /messages/react

React to a message with an emoji.

```json
{
  "chatId": "967777715787@c.us",
  "messageId": "true_967777715787@c.us_3EB0...",
  "emoji": "👍"
}
```

#### POST /messages/send-location

```json
{
  "chatId": "967777715787@c.us",
  "latitude": -6.2088,
  "longitude": 106.8456,
  "description": "Office location",
  "address": "Jakarta, Indonesia"
}
```

#### POST /messages/send-contact

```json
{
  "chatId": "967777715787@c.us",
  "contactName": "John Doe",
  "contactNumber": "+1234567890"
}
```

#### POST /messages/send-poll

```json
{
  "chatId": "967777715787@c.us",
  "name": "What's your favorite color?",
  "options": ["Red", "Blue", "Green"],
  "allowMultipleAnswers": false
}
```

#### POST /messages/send-sticker

Send a sticker message. Supports URL or base64.

```json
{
  "chatId": "967777715787@c.us",
  "url": "https://example.com/sticker.webp"
}
```

#### POST /messages/send-bulk

Send a text message to multiple contacts.

```json
{
  "chatIds": ["967777715787@c.us", "967777711111@c.us"],
  "text": "Hello everyone!"
}
```

#### POST /messages/forward

Forward an existing message to another chat.

```json
{
  "messageId": "true_967777715787@c.us_3EB0...",
  "chatId": "967777711111@c.us"
}
```

#### DELETE /messages/:messageId

Delete a message. Add `?revoke=true` to delete for everyone (revoke).

```
DELETE /api/sessions/:sessionId/messages/true_967777715787@c.us_3EB0...?revoke=true
```

---

### Chat Management

#### POST /chats/typing

Send a typing indicator to a chat.

```json
{
  "chatId": "967777715787@c.us",
  "state": "typing"
}
```

**States**: `typing`, `recording`, `paused`

---

### Contact Management

#### GET /contacts/check/:number

Check if a phone number is registered on WhatsApp.

```
GET /api/sessions/:sessionId/contacts/check/967777715787
```

**Response**:
```json
{
  "isRegistered": true
}
```

#### POST /contacts/:jid/block

Block a contact.

```
POST /api/sessions/:sessionId/contacts/967777715787@c.us/block
```

#### DELETE /contacts/:jid/block

Unblock a contact.

```
DELETE /api/sessions/:sessionId/contacts/967777715787@c.us/block
```

---

### Pairing Code

#### POST /pairing-code

Request an 8-character pairing code as an alternative to QR scanning.

```json
{
  "phoneNumber": "967777715787"
}
```

**Response**:
```json
{
  "pairingCode": "ABCD1234"
}
```

---

### Templates

Templates are scoped per session. Name must be unique within a session.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/templates` | List all templates |
| GET | `/templates/:templateId` | Get a specific template |
| POST | `/templates` | Create a new template |
| PUT | `/templates/:templateId` | Update a template |
| DELETE | `/templates/:templateId` | Delete a template |

#### Template Variable Rendering

OpenWA uses this regex for variable substitution:

```regex
/\{\{\s*([\w.-]+)\s*\}\}|\{(\w+)\}/g
```

**Conversion from Frappe format**:
- Frappe: `{{1}}`, `{{2}}`, `{{3}}`
- OpenWA: `{{param1}}`, `{{param2}}`, `{{param3}}`
- Conversion function: `frappe_to_openwa_vars()` in `utils.py`

---

## Inbound Webhooks

### Supported Events

| Event | Description | Handler |
|---|---|---|
| `message.received` | Incoming message from a contact | `_handle_inbound_message()` — creates WhatsApp Message, Communication, Lead |
| `message.sent` | Outgoing message acknowledged by server | `_handle_status_update()` — updates message status |
| `message.ack` | Delivery/read receipt | `_handle_status_update()` — updates message status |
| `message.failed` | Send failure | `_handle_status_update()` — marks message as Failed |
| `message.revoked` | Message deleted by sender | `_handle_message_revoked()` — marks message as Revoked |
| `message.reaction` | Reaction to a message | `_handle_message_reaction()` — logs reaction |
| `session.status` | Session status changed | `_handle_session_status()` — updates account Active/Inactive |
| `session.qr` | QR code generated (needs scan) | `_handle_session_qr()` — sets account Inactive |
| `session.authenticated` | Session authenticated successfully | `_handle_session_authenticated()` — sets account Active |
| `session.disconnected` | Session disconnected | `_handle_session_status()` — sets account Inactive |

### Webhook Payload Structure

```json
{
  "event": "message",
  "data": {
    "from": "967777715787@c.us",
    "to": "967777713637@c.us",
    "body": "Hello!",
    "type": "text",
    "id": "true_967777715787@c.us_3EB0...",
    "timestamp": 1719312000,
    "chatId": "967777715787@c.us",
    "session": "manaa",
    "author": "967777715787@c.us",
    "pushName": "John Doe"
  }
}
```

### HMAC Verification

OpenWA signs every webhook with:
- Header: `X-OpenWA-Signature: sha256=<hex-digest>`
- Computation: `HMAC-SHA256(webhook_secret, raw_body)`

**Lenient mode** (default): When a secret is configured but no signature header is sent, the message is processed with a warning log.

### Rate Limiting

- 60 requests per minute per IP (configurable per account)
- Exceeding the limit returns `{"status": "error", "message": "Rate limit exceeded"}` (HTTP 200)

### Idempotency

OpenWA sends `X-OpenWA-Idempotency-Key` header. Duplicate keys within the configured TTL (default 1 hour) are rejected with `{"status": "duplicate"}` (HTTP 200).

---

## Frappe Whitelisted Methods

These are called from the client JS on the WhatsApp Account form.

| Method | Purpose | Args |
|---|---|---|
| `setup_openwa_session` | One-click setup: create session, start, fetch QR | `{ account_name }` |
| `get_openwa_qr` | Fetch QR code for existing session | `{ account_name }` |
| `get_openwa_session_status` | Get current session status (returns `not_found` if deleted from OpenWA) | `{ account_name }` |
| `stop_openwa_session` | Disconnect the session | `{ account_name }` |
| `reset_openwa_session` | Clear stale session ID so a new session can be created | `{ account_name }` |
| `check_whatsapp_number` | Check if number is on WhatsApp | `{ account_name, number }` |
| `block_contact` | Block a contact | `{ account_name, contact_id }` |
| `unblock_contact` | Unblock a contact | `{ account_name, contact_id }` |
| `send_typing_indicator` | Send typing state | `{ account_name, chat_id, state }` |
| `send_bulk_openwa` | Bulk text to multiple contacts | `{ account_name, contacts, message }` |
| `forward_message` | Forward a message | `{ account_name, message_id, chat_id }` |
| `delete_message` | Delete or revoke a message | `{ account_name, message_id, revoke? }` |
| `request_pairing_code` | Get 8-char pairing code | `{ account_name, phone_number }` |
| `send_sticker` | Send sticker by URL or base64 | `{ account_name, chat_id, url?, base64? }` |

### Internal Methods (Not Whitelisted)

| Method | Purpose |
|---|---|
| `_ensure_session_ready()` | Pre-send session health check — auto-restarts if not ready |
| `on_account_update()` | Auto-sync webhook secret to OpenWA on save |
| `on_account_trash()` | Delete OpenWA session when account is deleted |

---

## Error Handling

| HTTP Status | Cause |
|---|---|
| 400 | Missing `mimetype` with base64, missing `chatId`, session not active |
| 404 | Template UUID not found, session not found |
| 200 (with error body) | All inbound webhook errors (prevents retry loops) |

### SSRF Blocked

OpenWA blocks requests to private IPs by default. Fix in OpenWA's `.env`:

```bash
SSRF_ALLOWED_HOSTS=your-site-name,your-server-ip,localhost,127.0.0.1,minio
# your-site-name = your Frappe/ERPNext site name (e.g., my-site)
# your-server-ip = the IP used to connect from VM to host (e.g., 192.168.1.15)
# minio = MinIO service hostname (if used for file storage)
```
