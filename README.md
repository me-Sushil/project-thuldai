# project-thuldai
# Project Thuldai: Emergency Alarm Platform

An SOS platform that takes one alert from a citizen's phone and puts **family, police, ambulance and doctors** on a single live incident until it is closed.

> **Status:** Pre-pilot. Specification and schema are complete; implementation has not started. Nothing here has been load-tested or migrated against a live database.
> The product name "Thuldai" is a working name.

---

## Read this first

The SRS verdict is: **build it, but not as originally described.** Two core features are blocked by the phone platforms, and the hardest part is not software. It is getting police and ambulance teams to watch and answer the console.

If nobody watches the console, this system is worse than dialling **100** (police) or **102** (ambulance), because the victim believes help is coming. The app must therefore:

- keep one-tap calls to 100 and 102 available at all times, and
- never show "help is coming" until a real person has acknowledged, showing who and when.

### What changed from the original concept

| Original requirement | Reality | What the project does |
|---|---|---|
| Press power button 3-4 times | iPhone apps cannot read the button. On Android the system owns multi-press; apps can only count screen on/off, unreliably | Android: screen-toggle count (best effort). iPhone: Action Button, Back Tap, lock-screen control. Always also: in-app button |
| Silently capture photos and audio | Both OSes restrict camera/mic in the background | Trigger opens a visible SOS screen, then capture starts |
| Auto-enable mobile data | iPhone: impossible. Android: needs system or carrier privilege | SMS fallback with coordinates; ask the user to keep data on |
| Turn on family's data remotely | Not possible without data or carrier control | SMS to family plus automated voice call from the server |
| Free data from Ncell / NTC | Needs commercial and regulatory agreement | Optional partnership; the product must work without it |
| Nearest police via Google Maps | Map listings are not an official jurisdiction register | Own verified station directory with coverage areas (PostGIS) |

**Fact / assumption / opinion:** Assumptions are a Nepal launch, a Kathmandu Valley pilot, a team of 4-6, and no signed police, hospital or telecom agreement. Design choices, targets, costs and the business model are opinions and are untested.

---

## Features

**Trigger and capture**
- In-app red button (hold 2 s), widget, notification, and hardware shortcuts where the OS allows
- 5-second cancel window, silent mode on the victim's phone, and a **duress PIN** that appears to cancel while keeping the alert live
- Location first (under 1 KB), then audio in 10-second chunks, then photos
- Live location every 5 s while the incident is active
- SMS fallback to family and to the system's inbound number when data fails

**Alerting and response**
- Family phones sound a siren until acknowledged
- Routing to the police unit whose coverage area contains the point; escalation if unacknowledged at 30 s, then 60 s
- Family or police can request an ambulance; nearest free units are offered until one accepts
- One incident channel (chat, voice notes, location) with role-filtered visibility

**Medical mode**
- Video call to an available, verified doctor; ambulance button stays on screen

**Consoles**
- Web and mobile consoles for police, ambulance and doctors; web admin for organizations and super admin
- Nepali and English

Requirement IDs (FR-01 to FR-17) and priorities (M/S/C) are defined in the SRS.

---

## Roles

| Role | Platform | Can do | Cannot do |
|---|---|---|---|
| Citizen | Ionic app | Raise SOS, manage contacts, call a doctor | See other users |
| Family contact | Same app | Receive alerts, view live incident, chat, request ambulance | See anything outside an active incident |
| Police operator / officer | Web + mobile | Acknowledge, dispatch, chat, close | See medical profile unless allowed; see other jurisdictions |
| Ambulance dispatcher / driver | Web + mobile | Accept trip, navigate, update status | See evidence photos/audio by default |
| Doctor | Web + mobile | Set availability, take video calls, write notes | Browse incidents or users |
| Organization admin | Web | Manage own staff, stations, vehicles | See other organizations |
| Super admin | Web | Verify organizations, configure system, view audit | Open incident media without a logged reason and second approval |

---

## Architecture

Start as a **modular monolith** shipped as four deployables (Core API, Realtime, Worker, Video). A team of 4-6 cannot run ten services reliably, and every network hop is another way for an alert to fail. Split a module out only when load or team size demands it.

```mermaid
flowchart LR
  subgraph Clients
    A[Ionic app<br/>citizen + family]
    B[Responder mobile]
    C[Next.js consoles]
  end
  A & B & C --> E[Edge / API gateway]
  E --> API[Core API<br/>NestJS]
  E --> RT[Realtime<br/>Socket.IO]
  API --> PG[(PostgreSQL + PostGIS)]
  API --> R[(Redis)]
  API --> OB[Outbox]
  OB --> W[Worker<br/>BullMQ]
  RT --> R
  W --> N[Push / SMS / voice]
  API --> S3[(S3-compatible storage)]
  API --> LK[Video<br/>LiveKit]
  API --> GM[Google Maps<br/>display + travel time]
```

### Modules

| Module | Owns | Runs in |
|---|---|---|
| Identity | OTP, tokens, roles, devices, consent | Core API |
| Incident | Lifecycle, participants, audit | Core API |
| Routing and directory | Stations, coverage, vehicles, assignments | Core API |
| Realtime | Sockets, live location, chat | Realtime |
| Notification | Push, SMS, voice call, acknowledgements | Worker |
| Media | Upload URLs, checksums, retention | API + Worker |
| Telemedicine | Shifts, video sessions, notes | Core API + Video |
| Admin and billing | Organizations, plans, reports | Core API |

### Communication rules

- Apps and web to backend: HTTPS REST. **Every write carries an `Idempotency-Key`.**
- Live updates: WebSocket, one room per incident; clients resync by sequence after reconnect.
- Module to module: direct in-process interfaces. No module reads another module's tables.
- Slow or retryable work: transactional outbox, then BullMQ. The event is saved in the same transaction as the incident.
- Delivery is at-least-once, so every consumer must be safe to run twice.
- After a future split: gRPC for requests, NATS JetStream for events, versioned contracts.

### Core events

`incident.created` notifies family, routes to a station and starts the escalation timer. `incident.acknowledged` cancels the timer and informs participants. `ambulance.requested` offers to units and expires offers after 20 s. `incident.closed` stops tracking and starts the retention clock.

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Mobile | Ionic React + Capacitor, TypeScript | One codebase for screens |
| Native code | Kotlin and Swift plugins | Triggers, capture, location, SMS and siren cannot be done well in web code |
| Web | Next.js | Consoles for all responder and admin roles |
| Backend | NestJS, TypeScript | Modules map cleanly to later services |
| Data | PostgreSQL + PostGIS, Prisma | Area matching needs PostGIS; geography queries use raw SQL |
| Cache and jobs | Redis, BullMQ, Socket.IO Redis adapter | Timers, retries, fan-out |
| Media | S3-compatible storage | Direct signed uploads, object lock for evidence |
| Video | LiveKit | Self-hostable WebRTC |
| Maps | Google Maps SDK and Routes | Display and travel time only |
| Operations | Docker, managed Kubernetes or VMs, OpenTelemetry, Grafana, Sentry | Alerting on the alert path |

**Targets:** Android 10+ and iOS 16+ (some triggers and SMS APIs need newer versions).

---

## Non-functional targets

| Area | Target |
|---|---|
| Trigger to server receipt | Under 3 s for 95% of alerts on 4G (excluding the cancel window) |
| Server receipt to family push | Under 5 s for 95% |
| Alert path availability | 99.9% monthly |
| Capacity | 1,000 API requests/s and 500 active incidents; load test at 2x |
| Data loss | Zero accepted alerts lost; database recovery point under 1 minute |
| Recovery time | Under 30 minutes |
| Offline | Alert queued on device and retried; same ID prevents duplicates |
| Accessibility | Large targets (48 px minimum), screen reader labels, no colour-only status |

---

## Data model

The Prisma schema lives in [`prisma/schema.prisma`](prisma/schema.prisma). Key design points:

- **Incident ID is generated on the phone**, so a retried upload cannot create a second incident.
- Geography columns use PostGIS and appear in Prisma as `Unsupported(...)` types. **Prisma cannot query them directly; use raw SQL** for area matching and nearest-unit queries.
- Medical data and doctor notes are encrypted by the application before storage.
- `AuditLog` is append-only and hash-chained, so edits are detectable.
- `LocationPing` grows fastest. Partition it by month and delete under the retention policy.
- Incident status changes use an optimistic `version` column (HTTP 409 on a stale version).

**Proposed retention (needs legal review):** test and cancelled incidents 7 days; false alarms 30 days; resolved incidents, media and pings 90 days (longer under police legal hold); audit log 2 years.

---

## API overview

REST under `/v1`, JSON, bearer access token (15 minutes) with a rotating refresh token. Writes require an `Idempotency-Key` header. Errors return `{ code, message, requestId }`.

| Domain | Example endpoints |
|---|---|
| Auth | `POST /auth/otp`, `POST /auth/verify`, `POST /auth/refresh` |
| Account | `PUT /me/devices/{id}`, `POST /me/contacts`, `PUT /me/consents` |
| Incidents | `POST /incidents`, `POST /incidents/{id}/cancel`, `GET /incidents/{id}`, `POST /incidents/{id}/ack`, `POST /incidents/{id}/close` |
| Evidence | `POST /incidents/{id}/locations`, `POST /incidents/{id}/media`, `POST /incidents/{id}/media/{mediaId}/complete` |
| Channel | `GET` and `POST /incidents/{id}/messages` |
| Ambulance | `GET /incidents/{id}/ambulances/nearby`, `POST /incidents/{id}/ambulance-requests`, `POST /assignments/{id}/accept` |
| Doctors | `PUT /doctor/shifts`, `GET /doctors/available`, `POST /incidents/{id}/video-sessions` |
| Admin | `/admin/organizations`, `/admin/stations`, `/admin/users`, `/admin/audit` |

Example, raising an SOS:

```http
POST /v1/incidents
Idempotency-Key: 7d0c1f0e-9a4b-4a53-9a2e-1b6c2f1f9e10

{
  "id": "7d0c1f0e-9a4b-4a53-9a2e-1b6c2f1f9e10",
  "type": "THREAT",
  "triggeredAt": "2026-12-10T12:17:05Z",
  "location": { "lat": 27.7172, "lng": 85.3240, "accuracyM": 18 },
  "battery": 41,
  "duress": false,
  "isTest": false
}
```

Repeating the request returns the same incident. **Never reject an SOS for a missing location fix.** Never silently drop an SOS; flag abusive accounts for review instead.

WebSocket events: client to server `incident.join`, `location.update`, `message.send`, `message.read`; server to client `incident.updated`, `location.updated`, `message.new`, `media.ready`, `assignment.updated`, `video.ringing`.

---

## Security and privacy

The biggest threat is misuse of the app itself: a controlling partner or a corrupt insider using it to track someone. Design against that first.

- No remote activation; family contacts must accept an invite; a visible indicator shows while sharing; sharing ends with the incident
- Citizens can set a police-only SOS and remove contacts silently
- Role and organization checks on every query, access reasons, audit alerts, and two-person approval for super admin media access
- Device-bound keys, re-verification on a new device, MFA for all responder accounts, manual verification of responder organizations
- TLS 1.3, certificate pinning with a backup pin, DTLS-SRTP for calls
- SHA-256 at upload, object lock and a chain-of-custody log for evidence
- Per-incident media keys in a key management service
- Rate limits on OTP and login; separate capacity for the SOS endpoint

Full end-to-end encryption of incident data conflicts with police access, audit and server-side routing, so incidents use transport and at-rest encryption. Doctor video calls offer end-to-end encryption with no recording by default.

**Never sell user data or show ads during an incident.**

### Legal checks before launch

These need a lawyer; none are settled by this repository.

- Privacy Act 2075: consent, purpose limitation, guardian consent for minors
- Telemedicine: Nepal Medical Council rules and per-doctor registration checks
- Ambulance: a reported November 2026 directive may restrict who can operate ambulances; confirm the text
- Evidence admissibility of app recordings
- Terms must state the service does not replace 100 or 102
- Store policies: Google SMS permission exception for emergency alerts; Apple Critical Alerts and Critical Messaging entitlements (without Critical Alerts, a silenced iPhone may not sound the siren)

---

## Getting started

> Implementation has not started, so the layout and commands below are the **intended** setup. Adjust them as the code lands.

### Prerequisites

- Node.js (LTS) and a package manager of your choice
- PostgreSQL with the PostGIS extension
- Redis
- S3-compatible storage (MinIO works locally)
- LiveKit (local dev server or cloud)
- Xcode and Android Studio for native builds

### Proposed layout

```
.
├── apps/
│   ├── mobile/        # Ionic React + Capacitor (Kotlin/Swift plugins in native dirs)
│   ├── console/       # Next.js consoles: police, ambulance, doctor, admin
│   └── api/           # NestJS: Core API, Realtime, Worker, Video entrypoints
├── prisma/
│   └── schema.prisma
├── docs/              # SRS and decision records
└── README.md
```

### Setup

```bash
# 1. Install dependencies
npm install

# 2. Start local services (Postgres + PostGIS, Redis, MinIO, LiveKit)
docker compose up -d

# 3. Configure environment
cp .env.example .env

# 4. Enable PostGIS and apply the schema
#    (geography indexes and columns may need hand-written SQL migrations)
npx prisma migrate dev

# 5. Run the apps
npm run dev
```

### Environment variables (proposed)

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection with PostGIS |
| `REDIS_URL` | Cache, queues, Socket.IO adapter |
| `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | Evidence storage |
| `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | Video rooms |
| `GOOGLE_MAPS_API_KEY` | Display and travel time |
| `JWT_SECRET` | Access token signing |
| `SMS_PROVIDER_*`, `PUSH_PROVIDER_*` | Notification channels |
| `KMS_KEY_ID` | Key management for media and medical data |

Never commit real secrets. Use a secrets manager outside local development.

---

## Delivery plan

| Phase | Length (estimate) | Deliver | Go on only if |
|---|---|---|---|
| 0. Prove it | 6 weeks | Trigger, capture and SMS prototype on 8-10 phones; talks with police and one hospital | Trigger works on most test phones; one partner agrees in writing |
| 1. Family SOS | 4 months | App, family siren, location, media, SMS, super admin | 200 pilot users; 95% of test alerts arrive in target time |
| 2. Responders | 3 months | Police and ambulance consoles and mobile, routing, channel | Responders acknowledge 90% of drills within 60 s |
| 3. Doctors | 2 months | Shifts, video, notes | Doctors staffed for stated hours |
| 4. Scale | Ongoing | More districts, billing, service split | Revenue or funding covers 12 months |

Test the four project-ending risks (police do not respond, trigger fails, no data or weak signal, false alarms) **before** writing most of the code.

---

## Testing

Acceptance tests include:

- SOS with screen locked, app closed, battery saver on, and after reboot, per device
- No data, 2G, and network lost mid-upload
- Family phone on silent and Do Not Disturb
- Duplicate submission creates exactly one incident
- A user from another station or family cannot read an incident
- Load test at 2,000 requests/s with 1,000 live incidents
- Kill a database node, Redis and the push provider during drills; no accepted alert is lost
- External penetration test before public launch

---

## Business model (summary)

SOS stays **free**. Revenue comes from organization safety plans (colleges, hospitals, hotels, night-shift employers, trekking agencies), family plans for relatives abroad, doctor consultation commission, and grants or sponsorship. Prices and volumes in the SRS are assumptions. Plan at least 18 months of funding and get three organizations to sign letters of intent before building past the pilot.

---

## Open questions

- [ ] Is the launch in Nepal, and in which city first?
- [ ] What are the team size, budget and deadline?
- [ ] Is there an existing contact in Nepal Police, a hospital or a telecom?
- [ ] Must data be hosted inside Nepal?
- [ ] Who staffs the support desk at night?
- [ ] What is the final product name?

---

## Contributing

Pull requests are welcome once the pilot scaffold exists. Until then, open an issue to discuss changes to the SRS, schema or architecture. Changes to the alert path (trigger, ingestion, routing, notification) need a test that proves no accepted alert can be lost or duplicated.

## License

To be decided. Add a `LICENSE` file before accepting outside contributions.