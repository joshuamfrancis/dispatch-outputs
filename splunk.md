# Monitoring 3DEXPERIENCE User Actions in Splunk — Approach Comparison

**Scope:** On-premise 3DEXPERIENCE (3DSpace / FCS / 3DPassport)
**Goal:** Capture user actions — file/object create and delete, checkin/checkout (plus lock/unlock and file removal) — in Splunk.

---

## Options considered

1. **Triggers (business events)** push event data to Splunk
2. **Application server logs** ingested into Splunk
3. **Database-level logs** (DB audit / CDC) ingested into Splunk
4. **API pull** — Splunk-initiated calls to 3DX APIs

---

## 1. Triggers → Splunk

MQL triggers (via `emxTriggerManager` + `eService Trigger Program Parameters`) calling a JPO on the relevant events: `create`, `delete`, `checkin`, `checkout`, `removefile`, `lock`, `unlock` on document/folder types, plus `create`/`delete` on the relationships linking content to folders.

### Pros
- **Business context:** 3DX user, object type/name/revision/ID, file name and format, collaborative space, organization, event and timestamp.
- **Near real-time**, with precise control over which events and types are captured.
- **Accurate:** action triggers fire only after the operation commits, so rolled-back operations aren't logged.

### Cons
- **Runs inside the user's transaction.** A slow or failed synchronous call to Splunk HEC would delay or break checkins.
- **Can be bypassed:** MQL sessions with `trigger off` (bulk loads, admin scripts) produce no events.
- **Coverage gaps:** sub-types that define their own trigger on the same event, and modeler-managed CATIA/VPM (PLMCore) data, need extra attach points or may not be supported.
- **Checkout captures intent, not completion.** With FCS, the event fires when the download is authorized, not when bytes transfer.
- **Deletes need care:** the object no longer exists afterwards, so details must come from macros or the check trigger.
- **Maintenance:** custom JPO code and schema changes must be re-verified after upgrades and fix packs.

### Mitigation for the main con
Have the trigger append **one JSON line per event to a dedicated local log file** on each 3DSpace node, and let the **Splunk Universal Forwarder** ship it. This means:
- a fast local write, with no network call inside the transaction
- resilience to Splunk outages
- structured data from the start

---

## 2. Application server logs → Splunk

### Pros
- **No code in 3DX:** the Universal Forwarder on the servers is standard Splunk practice.
- **Operational visibility:** errors, performance data and login/SSO events (from 3DPassport).
- **Confirms real transfers:** FCS and web access logs show that a file actually moved, complementing the trigger's "checkout authorized" event.

### Cons
- **Not audit logs.** Out of the box, 3DSpace logs don't record business operations with object and user detail. Verbose or trace logging produces huge volumes and costs performance.
- **Hard to parse.** Access logs show URLs and tickets, not "user X checked out drawing Y rev B". Mapping FCS tickets or REST paths back to objects is brittle.
- **Formats change** across releases and fix packs, so parsers break.
- **Many sources to correlate:** 3DSpace, FCS, 3DPassport, 3DDashboard, web server or reverse proxy, often clustered.

---

## 3. Database-level logs → Splunk

### Pros
- **Can't be bypassed from the application:** it sees changes even with triggers off.
- **Independent of 3DX code**, and database audit can be configured to be tamper-evident.

### Cons
- **No end-user identity.** 3DSpace connects to the database as a single schema user, so every change appears as the same account. For user-activity monitoring this is close to disqualifying.
- **Proprietary, undocumented schema** with encoded table and column names. Reconstructing business events requires reverse-engineering and breaks on upgrades.
- **Files aren't in the database.** They live in file stores / FCS, so the database sees metadata rows only. Plain downloads may leave little or no write trace, and auditing SELECTs is enormous.
- **DBA overhead, performance impact and vendor support risk.**

---

## 4. API pull (Splunk-initiated)

A Splunk scripted or modular input (e.g. Python, containerized) calling 3DSpace REST web services, search, or a custom REST/JPO service that returns object history.

### Pros
- **Supported interfaces**, so far more upgrade-resilient than log or DB parsing.
- **No code in the transaction path**, so no impact on user performance.
- **Object history is rich:** user, action and timestamp, and for checkin/checkout typically format and file name.
- **Natural fit for a Python Splunk input.**

### Cons
- **Polling latency:** minutes, not seconds.
- **Deletes are the big gap.** A deleted object and its history are gone, so polling can't see them.
- **Needs an efficient "what changed since T" query.** Naive polling loads 3DSpace.
- **Setup overhead:** a service account and authentication (3DPassport), plus API paging and throttling.
- **Can be bypassed:** history can be switched off in a session (`history off`).

---

## Side-by-side comparison

| Criterion | 1. Triggers → file → UF | 2. App/web logs | 3. DB audit | 4. API pull |
|---|---|---|---|---|
| 3DX user identity | ✅ Yes | ⚠️ Partial | ❌ Schema user only | ✅ Yes |
| Business context (object, file, space) | ✅ Rich | ❌ Poor | ⚠️ Needs reverse-engineering | ✅ Good |
| Latency | ✅ Seconds | ✅ Seconds | ✅ Seconds | ⚠️ Minutes |
| Captures deletes | ✅ Yes | ⚠️ Hard | ✅ As rows | ❌ No |
| Captures actual file transfer | ⚠️ Intent only | ✅ FCS logs | ❌ No | ⚠️ History only |
| Can be bypassed | ⚠️ `trigger off` | ❌ Not by 3DX sessions | ✅ Not from the app | ⚠️ `history off` |
| Upgrade resilience | ⚠️ Moderate | ❌ Low | ❌ Low | ✅ High |
| Impact on users | ✅ Low (local write) | ✅ None | ⚠️ Moderate | ✅ None (if tuned) |
| Implementation effort | ⚠️ Moderate (JPO + schema) | ✅ Low (UF), ⚠️ High (parsing) | ❌ High | ⚠️ Moderate |
| Vendor support risk | ⚠️ Standard customization | ✅ Low | ❌ High | ✅ Low |

---

## Recommendation (on-premise)

Use a **hybrid**:

1. **Primary feed — Triggers → local JSON log → Universal Forwarder**
   - Action triggers on `create`, `checkin`, `checkout`, `removefile`, `lock`, `unlock`.
   - Check (or action with macros) trigger on `delete` to capture details before the object is gone.
   - Relationship `create`/`delete` for items added to or removed from folders (Bookmarks).
2. **Supplement — FCS / web access logs and 3DPassport logs**
   - Proof of actual file transfer, and login/session events.
3. **Safety net — scheduled Python API pull over object history**
   - Reconciles against the trigger feed to catch `trigger off` sessions, trigger failures and coverage gaps.
4. **Skip DB-level logging**, unless a compliance requirement specifically demands database-level tamper evidence, and then only alongside the above.

---

## Other considerations

- **Privacy and workplace surveillance:** confirm obligations and data retention periods with HR/legal before monitoring individual users' actions.
- **Performance:** keep the trigger JPO minimal (build the JSON line, write, return). No external calls in the transaction.
- **Recursion:** guard against triggers that modify data and re-fire themselves.
- **Upgrades:** script the trigger install/uninstall idempotently and keep it in source control, so it can be re-applied after fix packs.
- **Coverage verification:** after install, run `list type * select name trigger dump |;` to confirm which types override inherited triggers on the monitored events.
