# Salonera → TikTok Events API (Conversion API) Integration Spec

This document defines the server-side implementation for sending Salonera conversion events to TikTok Ads via TikTok Events API (a.k.a. Conversion API / Events API).

## High-level architecture

- The **Salonera backend** exposes an authenticated endpoint the app calls to log tracking events (single or batch).
- The backend **validates + normalizes** each event, enriches it with server-known data (user identifiers, booking/payment metadata), and writes an immutable **event log**.
- Events are delivered to TikTok through an **async job queue** (recommended) or synchronously (acceptable for low volume), with:
  - **idempotency** via `event_id` (and our own dedupe store),
  - **retries with backoff** on transient failures,
  - **observability** (structured logs + delivery status + TikTok response capture).
- If Salonera also has a web Pixel (client-side), we use the **same `event_id`** on both sides to enable deduplication.

---

## Implementation checklist (dev team)

- **TikTok setup**
  - Create / identify TikTok **Pixel** in Events Manager and record **Pixel Code** (`pixel_code`).
  - Create **Events API Access Token** for that pixel.
  - Enable **Test Events** and get a `test_event_code` for validation.
  - (If using web pixel too) ensure Pixel is installed and configured with the same Pixel Code.

- **Backend**
  - Add config/env:
    - `TIKTOK_PIXEL_CODE`
    - `TIKTOK_ACCESS_TOKEN`
    - `TIKTOK_EVENTS_API_URL` (default to TikTok Events API “track” endpoint)
    - `TIKTOK_TEST_EVENT_CODE` (optional; only for testing)
    - `TIKTOK_ENABLED=true|false`
  - Implement `POST /tracking/tiktok/events` (supports batch).
  - Implement validation + normalization (schema + canonicalization rules).
  - Implement hashing utilities for identifiers (SHA-256).
  - Implement event mapping from Salonera events to TikTok events + parameters.
  - Implement persistence:
    - `tracking_events` table (or document collection) to store event payloads, status, attempts, last_error, response metadata (avoid raw PII; store hashed only).
    - `tracking_event_dedup` uniqueness constraint on `event_id` (and optionally `(event_name, booking_id, user_id, event_time_bucket)` as a safety net).
  - Implement a background worker/queue to deliver to TikTok with retries/backoff.
  - Implement alerting/metrics for delivery failures, match quality, and volume.

- **Client app**
  - Capture TikTok click identifiers (especially `ttclid`) from inbound links/deep links and include in tracking calls until conversion.
  - Send consistent `event_id` and timestamps.
  - For web flows: ensure pixel emits the same `event_id` (for dedupe).

- **Verification**
  - Validate in TikTok Events Manager “Test Events” + Diagnostics.
  - Verify dedupe with pixel+server by sending the same `event_id`.

---

## Event mapping (Salonera → TikTok)

TikTok supports “standard events” plus custom events. Prefer standard events for optimization and reporting; use custom only when the action doesn’t fit cleanly.

### Mapping table

| Salonera in-app event | TikTok event name | Standard vs custom | Notes |
|---|---|---|---|
| Sign Up / Registration | `CompleteRegistration` | Standard | Fire when account is successfully created. |
| Login | `Login` | Standard | Fire on successful login. |
| View Service | `ViewContent` | Standard | A service detail page/screen view. |
| Select Time | `AddToCart` | Standard | Treat selected service+timeslot as “added to cart” (intent signal). |
| Confirm Booking | `InitiateCheckout` **or** custom `ConfirmBooking` | Prefer standard `InitiateCheckout` | Use `InitiateCheckout` if this step is “review & confirm” prior to payment; if there is *no checkout* concept, consider custom `ConfirmBooking`. |
| Initiate Payment | `InitiateCheckout` **or** `AddPaymentInfo` | Standard | If you specifically collect payment method, use `AddPaymentInfo`; otherwise `InitiateCheckout`. |
| Complete Payment / Purchase | `Purchase` | Standard | Fire only on successful payment capture/confirmation. |

**Recommendation**: If bookings can be confirmed without payment, use:
- `InitiateCheckout` at “Confirm Booking” (intent),
- custom `BookingConfirmed` (optional) for operational tracking,
- `Purchase` for paid conversions (primary optimization event).

---

## Parameters & Salonera data to send (per event)

TikTok Events API expects (at minimum) the event name, event time, pixel code, and user/context data for matching. Include as many matching keys as allowed (email/phone/external_id + IP/UA + click ids).

### Global fields (all events)

- **`event`**: TikTok event name (e.g., `Purchase`).
- **`event_id`**: **required for dedupe** (string, unique per event occurrence). Generate server-side or client-side.
- **`event_time`**: Unix seconds (UTC) when the event happened in-app.
- **`pixel_code`**: TikTok Pixel code for the advertiser account.
- **`context.user`**:
  - **Recommended matching identifiers (hash with SHA-256)**:
    - `email` (normalized + SHA-256)
    - `phone_number` (E.164 normalized + SHA-256)
    - `external_id` (hash of Salonera stable user id, e.g., `user:12345`)
  - **Recommended non-hashed** (per TikTok docs expectations):
    - `ip` (best-effort; may be backend request IP)
    - `user_agent` (from app webview / browser; for mobile native, send a descriptive UA string)
  - **Attribution identifiers**:
    - `ttclid` (TikTok Click ID captured from inbound link/deeplink and persisted until conversion)
    - `ttp` (TikTok cookie id, web only)
- **`properties`**: event-specific metadata (value, currency, content, etc.).

### Event-specific guidance

#### 1) CompleteRegistration (Sign Up)
- **TikTok event**: `CompleteRegistration`
- **Properties (recommended)**:
  - `content_type`: `"user"`
  - `content_id`: internal `user_id` or `account_id`
  - `method`: `"email" | "phone" | "google" | "apple" | ...` (if available)
- **Salonera data**:
  - `user_id` (used for `external_id`)
  - `email`/`phone` if collected
  - `ttclid` if present

#### 2) Login
- **TikTok event**: `Login`
- **Properties (recommended)**:
  - `content_type`: `"user"`
  - `content_id`: `user_id`
  - `method`: `"password" | "otp" | "google" | "apple" | ...`
- **Salonera data**:
  - `user_id`, plus optional `email`/`phone`
  - `ttclid` if present

#### 3) ViewContent (View Service)
- **TikTok event**: `ViewContent`
- **Properties (recommended)**:
  - `content_type`: `"product"` (TikTok’s common standard), or `"service"` if allowed; keep consistent
  - `content_id`: `service_id`
  - `content_name`: service name
  - `price`: numeric
  - `currency`: `"USD"` / `"CAD"` / etc.
  - `business_id`: salon/vendor id (if multi-tenant)
- **Salonera data**:
  - `service_id`, `service_name`, `service_price`, `currency`
  - `salon_id`

#### 4) AddToCart (Select Time)
- **TikTok event**: `AddToCart`
- **Properties (recommended)**:
  - `content_type`: `"product"` (or `"service"` consistently)
  - `content_id`: `service_id`
  - `contents`: array of items (recommended in many CAPI schemas):
    - `[{ content_id, content_name, price, quantity }]`
  - `value`: service price (or expected booking total)
  - `currency`
  - `booking_start_time`: ISO string (custom property)
  - `duration_minutes` (custom)
- **Salonera data**:
  - `service_id`, `timeslot_start`, `duration`, `expected_price`
  - `staff_id` (optional), `salon_id`

#### 5) InitiateCheckout (Confirm Booking)
- **TikTok event**: `InitiateCheckout` (preferred)
- **Properties (recommended)**:
  - `content_type`
  - `contents`
  - `value`, `currency`
  - `order_id`: booking id (if you already created it at this step)
  - `booking_id`: booking id (custom if you keep `order_id` for payments only)
- **Salonera data**:
  - `booking_id`
  - `service_id`, `salon_id`, `expected_total`, `currency`

If there is no checkout/payment step, use a **custom event**:
- **TikTok event**: `ConfirmBooking` (custom)
- Keep the same properties as above.

#### 6) Initiate Payment
- **TikTok event**: `AddPaymentInfo` (if you collect/choose payment method) or `InitiateCheckout` (otherwise)
- **Properties (recommended)**:
  - `value`, `currency`
  - `order_id`: payment intent id or booking id (pick one and keep consistent)
  - `payment_method`: `"card" | "apple_pay" | "google_pay" | "cash" | ...` (custom)
- **Salonera data**:
  - `payment_intent_id` (or equivalent), `booking_id`, `amount`, `currency`

#### 7) Purchase (Complete Payment)
- **TikTok event**: `Purchase`
- **Properties (recommended/expected)**:
  - `value`: total paid amount (numeric)
  - `currency`: ISO-4217
  - `order_id`: payment/order identifier (booking id or payment transaction id)
  - `content_type`
  - `contents`
  - `quantity`: total quantity if applicable (often `1` for service booking)
- **Salonera data**:
  - `booking_id`, `payment_id/transaction_id`, `amount_paid`, `currency`
  - `service_id(s)` if multiple services

---

## Internal API contract (Salonera app → backend)

### Endpoint

`POST /tracking/tiktok/events`

- Auth: **required** (same auth as other Salonera API endpoints).
- Accepts: **single** event or **batch** of events.
- Response: `202 Accepted` (async delivery) or `200 OK` (if delivered synchronously).

### Request schema (batch)

```json
{
  "source": "ios|android|web",
  "app_version": "1.2.3",
  "events": [
    {
      "type": "sign_up|login|view_service|select_time|confirm_booking|initiate_payment|purchase",
      "event_id": "uuid-or-stable-string",
      "event_time": 1738387200,
      "user": {
        "user_id": "12345",
        "email": "optional@example.com",
        "phone": "+15551234567"
      },
      "context": {
        "ip": "203.0.113.10",
        "user_agent": "Mozilla/5.0 ...",
        "ttclid": "optional-ttclid-from-deeplink",
        "ttp": "optional-cookie-id-web",
        "url": "https://salonera.com/service/abc" 
      },
      "properties": {
        "salon_id": "s_1",
        "service_id": "svc_123",
        "service_name": "Haircut",
        "price": 35.0,
        "currency": "USD",
        "booking_id": "b_987",
        "start_time": "2026-02-01T10:30:00Z",
        "payment_id": "pay_456",
        "value": 35.0
      }
    }
  ]
}
```

### Backend enrichment rules

Backend should trust as little as possible from the client and enrich from the database when available:

- If authenticated, derive `user_id` from auth context (ignore client if mismatched).
- Load canonical `email`/`phone` from user profile if present.
- Load booking/service/payment details from DB using IDs provided.
- Derive `value` and `currency` from authoritative records (payment/booking), not client input.

---

## TikTok Events API payload schema (server → TikTok)

TikTok’s API supports sending a list of events in one request. Keep batches small (e.g., 10–50) to reduce blast radius.

### Canonical outbound schema (conceptual)

```json
{
  "pixel_code": "TIKTOK_PIXEL_CODE",
  "event_source": "web|app|offline",
  "test_event_code": "OPTIONAL_FOR_TESTING_ONLY",
  "events": [
    {
      "event": "Purchase",
      "event_time": 1738387200,
      "event_id": "same-event-id-for-dedupe",
      "context": {
        "user": {
          "email": ["sha256..."],
          "phone_number": ["sha256..."],
          "external_id": ["sha256..."],
          "ip": "203.0.113.10",
          "user_agent": "Mozilla/5.0 ...",
          "ttclid": "optional",
          "ttp": "optional"
        },
        "page": {
          "url": "https://salonera.com/checkout/success"
        }
      },
      "properties": {
        "currency": "USD",
        "value": 35.0,
        "order_id": "b_987",
        "content_type": "product",
        "contents": [
          {
            "content_id": "svc_123",
            "content_name": "Haircut",
            "price": 35.0,
            "quantity": 1
          }
        ]
      }
    }
  ]
}
```

### TikTok endpoint & auth

- Send to TikTok Events API “track” endpoint (configure via `TIKTOK_EVENTS_API_URL`).
- Authenticate using the **access token** (pass as query string `access_token=...` if required by TikTok endpoint, or `Authorization: Bearer ...` if supported—follow the official TikTok docs for the selected endpoint version).

---

## Example TikTok payloads (by event)

Below are example **single-event** requests (wrap into `events: []` for batch sends).

### CompleteRegistration

```json
{
  "pixel_code": "PX_CODE",
  "event_source": "app",
  "events": [
    {
      "event": "CompleteRegistration",
      "event_time": 1738387200,
      "event_id": "9f2b9b8f-6d6c-4b4d-9a3f-2f58b4e9f3b1",
      "context": {
        "user": {
          "external_id": ["<sha256(user:12345)>"],
          "email": ["<sha256(optional@example.com)>"],
          "phone_number": ["<sha256(+15551234567)>"],
          "ip": "203.0.113.10",
          "user_agent": "Salonera/1.2.3 (iOS 17.2)",
          "ttclid": "Cj0KCQiA..."
        }
      },
      "properties": {
        "content_type": "user",
        "content_id": "12345",
        "method": "apple"
      }
    }
  ]
}
```

### Login

```json
{
  "pixel_code": "PX_CODE",
  "event_source": "app",
  "events": [
    {
      "event": "Login",
      "event_time": 1738387200,
      "event_id": "c2d9d7ad-61a8-4f53-a8f7-fc3a9d77d33e",
      "context": { "user": { "external_id": ["<sha256(user:12345)>"], "ip": "203.0.113.10", "user_agent": "Salonera/1.2.3 (Android 14)" } },
      "properties": { "content_type": "user", "content_id": "12345", "method": "password" }
    }
  ]
}
```

### ViewContent (service)

```json
{
  "pixel_code": "PX_CODE",
  "event_source": "app",
  "events": [
    {
      "event": "ViewContent",
      "event_time": 1738387200,
      "event_id": "a6d4b8f1-5e52-4bde-b2f3-90b6db5d1f6d",
      "context": { "user": { "external_id": ["<sha256(user:12345)>"], "ip": "203.0.113.10", "user_agent": "Salonera/1.2.3" } },
      "properties": {
        "content_type": "product",
        "content_id": "svc_123",
        "content_name": "Haircut",
        "price": 35.0,
        "currency": "USD",
        "business_id": "salon_1"
      }
    }
  ]
}
```

### AddToCart (select time)

```json
{
  "pixel_code": "PX_CODE",
  "event_source": "app",
  "events": [
    {
      "event": "AddToCart",
      "event_time": 1738387200,
      "event_id": "3c0f5f9a-90d9-4d4f-b2f8-3b60b4c8a1b1",
      "context": { "user": { "external_id": ["<sha256(user:12345)>"], "ip": "203.0.113.10", "user_agent": "Salonera/1.2.3" } },
      "properties": {
        "currency": "USD",
        "value": 35.0,
        "content_type": "product",
        "contents": [
          { "content_id": "svc_123", "content_name": "Haircut", "price": 35.0, "quantity": 1 }
        ],
        "booking_start_time": "2026-02-01T10:30:00Z",
        "duration_minutes": 30,
        "business_id": "salon_1"
      }
    }
  ]
}
```

### InitiateCheckout (confirm booking)

```json
{
  "pixel_code": "PX_CODE",
  "event_source": "app",
  "events": [
    {
      "event": "InitiateCheckout",
      "event_time": 1738387200,
      "event_id": "f1a9a9c2-44a9-4af0-a93c-3a0b2f31f2ad",
      "context": { "user": { "external_id": ["<sha256(user:12345)>"], "ip": "203.0.113.10", "user_agent": "Salonera/1.2.3" } },
      "properties": {
        "currency": "USD",
        "value": 35.0,
        "order_id": "b_987",
        "content_type": "product",
        "contents": [
          { "content_id": "svc_123", "content_name": "Haircut", "price": 35.0, "quantity": 1 }
        ],
        "business_id": "salon_1"
      }
    }
  ]
}
```

### Purchase

```json
{
  "pixel_code": "PX_CODE",
  "event_source": "app",
  "events": [
    {
      "event": "Purchase",
      "event_time": 1738387200,
      "event_id": "d7c5b3a9-3e7f-4c6a-8e2a-2b9e3f2a77aa",
      "context": { "user": { "external_id": ["<sha256(user:12345)>"], "ip": "203.0.113.10", "user_agent": "Salonera/1.2.3", "ttclid": "Cj0KCQiA..." } },
      "properties": {
        "currency": "USD",
        "value": 35.0,
        "order_id": "pay_456",
        "content_type": "product",
        "contents": [
          { "content_id": "svc_123", "content_name": "Haircut", "price": 35.0, "quantity": 1 }
        ],
        "business_id": "salon_1"
      }
    }
  ]
}
```

---

## Security & privacy

### Which identifiers to send

Send multiple identifiers to improve match rate:

- **Primary (hashed)**:
  - `email`
  - `phone_number`
  - `external_id` (hash of stable Salonera user identifier; recommended even if email/phone missing)
- **Context (not hashed)**:
  - `ip`
  - `user_agent`
- **Attribution IDs**:
  - `ttclid` (strongly recommended for attribution; store short-term for the user/session)
  - `ttp` (web only)

### Hashing rules (SHA-256)

Before hashing:

- Email normalization:
  - trim
  - lowercase
- Phone normalization:
  - parse to **E.164** (e.g., `+15551234567`)
  - remove spaces/dashes
- External ID:
  - stable string like `user:<userId>` (trim, lowercase optional; keep consistent)

Then hash using **SHA-256** and encode as lowercase hex.

### PII storage policy

- **Do not store raw PII** (email/phone) in tracking event logs.
- Store only:
  - hashed identifiers,
  - internal IDs (user_id/booking_id/payment_id),
  - and delivery metadata (status, attempts, TikTok response).
- Access token must be stored in a secret manager / encrypted config, not in code.

---

## Reliability: retries, errors, and idempotency

### Idempotency and deduplication

- Always send an `event_id`.
- Backend enforces uniqueness on `event_id` (per pixel) so the same event is not delivered twice.
- If pixel + Events API are both used:
  - emit the same `event_id` from client pixel and server call,
  - TikTok will dedupe.

**Recommended `event_id`**: UUID v4 generated on the client for user actions, passed unchanged to the backend; backend can generate if missing (but then dedupe between client pixel and server is harder).

### Retry policy

- Retry only on transient classes of errors:
  - HTTP 429 (rate limit)
  - HTTP 5xx
  - network timeouts
- Use exponential backoff with jitter, e.g. attempts at 1m, 5m, 30m, 2h, 12h.
- Dead-letter after max attempts; keep payload for replays.

### Error handling

- Log:
  - event_id, event name, pixel_code, response status, error message, TikTok request id (if provided)
- Persist the final status in `tracking_events`.
- If TikTok returns validation errors, mark as permanent failure and include a “reason” field.

---

## TikTok Ads Manager prerequisites

In TikTok Ads Manager / Events Manager:

- Create/choose a **Pixel** for the advertiser.
- Under Events API / Conversion API:
  - generate an **Access Token**
  - set up **Test Events** and obtain a `test_event_code`
- Enable/verify **Advanced Matching** settings if available.
- If you already have a TikTok Pixel on web:
  - keep using the **same Pixel Code** for server events
  - use `event_id` to dedupe

---

## Reference implementation (Node.js / TypeScript)

This is a minimal but production-oriented reference. It shows:
- internal endpoint,
- validation,
- mapping,
- hashing,
- request to TikTok,
- error handling and logging hooks.

### Types + validation (Zod)

```ts
import { z } from "zod";

export const IncomingEventSchema = z.object({
  type: z.enum([
    "sign_up",
    "login",
    "view_service",
    "select_time",
    "confirm_booking",
    "initiate_payment",
    "purchase"
  ]),
  event_id: z.string().min(8),
  event_time: z.number().int().positive(),
  user: z
    .object({
      user_id: z.string().min(1).optional(),
      email: z.string().email().optional(),
      phone: z.string().min(7).optional()
    })
    .optional(),
  context: z
    .object({
      ip: z.string().optional(),
      user_agent: z.string().optional(),
      ttclid: z.string().optional(),
      ttp: z.string().optional(),
      url: z.string().url().optional()
    })
    .optional(),
  properties: z.record(z.any()).optional()
});

export const TrackRequestSchema = z.object({
  source: z.enum(["ios", "android", "web"]),
  app_version: z.string().optional(),
  events: z.array(IncomingEventSchema).min(1).max(50)
});
```

### Hashing utilities

```ts
import crypto from "crypto";

function sha256Hex(input: string): string {
  return crypto.createHash("sha256").update(input, "utf8").digest("hex");
}

function normEmail(email: string): string {
  return email.trim().toLowerCase();
}

function normExternalId(userId: string): string {
  return `user:${userId}`.trim();
}

// NOTE: For phone normalization, use libphonenumber in production.
function normPhoneE164(phone: string): string {
  return phone.trim().replace(/[^\d+]/g, "");
}

export function hashUserIdentifiers(input: {
  email?: string;
  phone?: string;
  userId?: string;
}) {
  const email = input.email ? sha256Hex(normEmail(input.email)) : undefined;
  const phone = input.phone ? sha256Hex(normPhoneE164(input.phone)) : undefined;
  const externalId = input.userId ? sha256Hex(normExternalId(input.userId)) : undefined;

  return {
    email: email ? [email] : undefined,
    phone_number: phone ? [phone] : undefined,
    external_id: externalId ? [externalId] : undefined
  };
}
```

### Event mapping (Salonera → TikTok)

```ts
type SaloneraEventType =
  | "sign_up"
  | "login"
  | "view_service"
  | "select_time"
  | "confirm_booking"
  | "initiate_payment"
  | "purchase";

function mapToTikTokEventName(type: SaloneraEventType): string {
  switch (type) {
    case "sign_up":
      return "CompleteRegistration";
    case "login":
      return "Login";
    case "view_service":
      return "ViewContent";
    case "select_time":
      return "AddToCart";
    case "confirm_booking":
      return "InitiateCheckout";
    case "initiate_payment":
      return "AddPaymentInfo";
    case "purchase":
      return "Purchase";
  }
}

function buildTikTokProperties(type: SaloneraEventType, props: Record<string, any> = {}) {
  // Keep this mapping deterministic and DB-backed where possible.
  switch (type) {
    case "sign_up":
    case "login":
      return {
        content_type: "user",
        content_id: props.user_id ?? props.userId,
        method: props.method
      };
    case "view_service":
      return {
        content_type: "product",
        content_id: props.service_id,
        content_name: props.service_name,
        price: props.price,
        currency: props.currency,
        business_id: props.salon_id
      };
    case "select_time":
      return {
        currency: props.currency,
        value: props.value ?? props.price,
        content_type: "product",
        contents: props.contents ?? (props.service_id ? [{
          content_id: props.service_id,
          content_name: props.service_name,
          price: props.price,
          quantity: 1
        }] : undefined),
        booking_start_time: props.start_time,
        duration_minutes: props.duration_minutes,
        business_id: props.salon_id
      };
    case "confirm_booking":
    case "initiate_payment":
      return {
        currency: props.currency,
        value: props.value,
        order_id: props.order_id ?? props.booking_id ?? props.payment_id,
        content_type: "product",
        contents: props.contents,
        business_id: props.salon_id,
        payment_method: props.payment_method
      };
    case "purchase":
      return {
        currency: props.currency,
        value: props.value,
        order_id: props.order_id ?? props.payment_id ?? props.booking_id,
        content_type: "product",
        contents: props.contents,
        business_id: props.salon_id
      };
  }
}
```

### Express endpoint + send to TikTok

```ts
import express from "express";
import fetch from "node-fetch";
import { TrackRequestSchema } from "./schemas";
import { hashUserIdentifiers } from "./hash";

const app = express();
app.use(express.json({ limit: "1mb" }));

const {
  TIKTOK_PIXEL_CODE,
  TIKTOK_ACCESS_TOKEN,
  TIKTOK_EVENTS_API_URL = "https://business-api.tiktok.com/open_api/v1.3/event/track/",
  TIKTOK_TEST_EVENT_CODE,
  TIKTOK_ENABLED = "true"
} = process.env;

function assertConfig() {
  if (TIKTOK_ENABLED !== "true") return;
  if (!TIKTOK_PIXEL_CODE) throw new Error("Missing TIKTOK_PIXEL_CODE");
  if (!TIKTOK_ACCESS_TOKEN) throw new Error("Missing TIKTOK_ACCESS_TOKEN");
}

app.post("/tracking/tiktok/events", async (req, res) => {
  // AuthN/AuthZ should be enforced by your existing middleware.
  const parsed = TrackRequestSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: "invalid_payload", details: parsed.error.flatten() });
  }

  if (TIKTOK_ENABLED !== "true") {
    return res.status(202).json({ accepted: true, disabled: true });
  }

  assertConfig();

  const events = parsed.data.events.map((e) => {
    const userId = e.user?.user_id; // Prefer auth-derived user_id in production
    const hashed = hashUserIdentifiers({
      userId,
      email: e.user?.email,
      phone: e.user?.phone
    });

    return {
      event: mapToTikTokEventName(e.type),
      event_time: e.event_time,
      event_id: e.event_id,
      context: {
        user: {
          ...hashed,
          ip: e.context?.ip,
          user_agent: e.context?.user_agent,
          ttclid: e.context?.ttclid,
          ttp: e.context?.ttp
        },
        page: e.context?.url ? { url: e.context.url } : undefined
      },
      properties: buildTikTokProperties(e.type, { ...(e.properties ?? {}), user_id: userId })
    };
  });

  // Recommended: persist events + enqueue delivery job instead of synchronous send.
  // This example sends synchronously for clarity.
  const body = {
    pixel_code: TIKTOK_PIXEL_CODE,
    event_source: parsed.data.source === "web" ? "web" : "app",
    test_event_code: TIKTOK_TEST_EVENT_CODE,
    events
  };

  const url = new URL(TIKTOK_EVENTS_API_URL);
  url.searchParams.set("access_token", TIKTOK_ACCESS_TOKEN!);

  try {
    const resp = await fetch(url.toString(), {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify(body)
    });

    const text = await resp.text();
    if (!resp.ok) {
      // Log with your logger; include event_ids and TikTok response
      return res.status(502).json({ error: "tiktok_error", status: resp.status, response: text });
    }

    return res.status(200).json({ ok: true, response: text });
  } catch (err: any) {
    // Network failure: enqueue retry in production
    return res.status(502).json({ error: "tiktok_network_error", message: err?.message });
  }
});

app.listen(3000);
```

**Production notes**:
- Replace synchronous sending with a **queue + worker** (BullMQ/SQS/etc.).
- Add a DB unique constraint on `event_id` to enforce idempotency.
- Enforce strict rate limiting and payload size limits.
- Ensure authoritative enrichment (DB-sourced prices/amounts) for `Purchase`.

---

## Testing plan

### Validate delivery (TikTok Events Manager)

- Use Events Manager → **Test Events**:
  - Configure `TIKTOK_TEST_EVENT_CODE` in staging.
  - Send a few events and verify they appear immediately in the Test Events stream.
- Use **Diagnostics**:
  - Confirm events show acceptable match quality.
  - Check warnings for missing parameters (email/phone/external_id/ip/ua/ttclid).

### Validate matching (advanced matching)

- Create test users with known email/phone.
- Verify hashed identifiers are being included (inspect backend logs for presence of hashed values—do not log raw PII).

### Validate deduplication (Pixel + Events API)

- For a web flow where TikTok Pixel fires client-side, set `event_id` in both:
  - Pixel event: include `event_id`
  - Backend call: send same `event_id`
- Confirm TikTok does **not** double-count the conversion in reporting.

### Failure and retry testing

- Simulate TikTok 429/5xx responses (mock) and verify:
  - event marked `retrying`
  - backoff schedule is applied
  - final `failed` status goes to DLQ after max attempts
- Simulate duplicate sends with same `event_id` and confirm:
  - backend does not send twice (DB constraint hit)

