
# 📧 InboxAgent — Database & Memory Architecture

> The database is not just storage. It is the agent's brain.
> The AI model (Gemini) is the agent's ability to THINK.
> The database (Firestore) is the agent's ability to REMEMBER.
> An agent that can think but cannot remember is useless.

---

## Table of Contents

- [Overview](#overview)
- [Why Firestore](#why-firestore)
- [The 9 Memory Rooms](#the-9-memory-rooms)
  - [Room 1: Users](#room-1-users)
  - [Room 2: Contacts (Sender Profiles)](#room-2-contacts-sender-profiles)
  - [Room 3: Emails](#room-3-emails)
  - [Room 4: Classifications](#room-4-classifications)
  - [Room 5: Drafts](#room-5-drafts)
  - [Room 6: Learning Patterns](#room-6-learning-patterns)
  - [Room 7: User Preferences](#room-7-user-preferences)
  - [Room 8: Briefings](#room-8-briefings)
  - [Room 9: Agent Activity Log](#room-9-agent-activity-log)
- [How All 9 Rooms Connect](#how-all-9-rooms-connect)
- [Data Flow Diagram](#data-flow-diagram)
- [Search Strategy](#search-strategy)
- [Concurrency Handling](#concurrency-handling)
- [Security & Encryption](#security--encryption)
- [Cost Optimization](#cost-optimization)
- [Scaling Considerations](#scaling-considerations)
- [Disaster Recovery & Backup](#disaster-recovery--backup)

---

## Overview

InboxAgent is an autonomous AI email agent that runs 24/7. It reads your
emails, understands them, tells you what matters, and drafts replies for you.

The database is the foundation of the entire system. It serves as the
agent's **long-term memory** — the reason it can learn, improve, and make
smart decisions over time.

**Without the database:**
Every time the agent wakes up, it knows nothing. It treats every email like
the first email it ever saw. It cannot learn. It cannot improve. It is not
an agent. It is just a function.

**With the database:**
The agent wakes up and remembers everything. Who your boss is. What you
consider junk. That you replied casually to your team last Tuesday. That
newsletters from this domain are always spam. It gets smarter every single
day. It is a true agent.

---

## Why Firestore

We chose **Firebase Firestore** as the primary database for the following
reasons:

| Reason | Explanation |
|---|---|
| Flexible schema | The agent's memory grows unpredictably. Sender profiles, learning patterns, and classifications all evolve over time. Firestore's document-based model handles this naturally without rigid table schemas. |
| Fast reads | The agent reads data constantly — checking sender profiles, loading patterns, referencing past emails. Firestore is optimized for read-heavy workloads. |
| Auto-scaling | No server management. Firestore scales automatically as the number of users and emails grows. |
| Google Cloud native | Firestore is part of the Google Cloud ecosystem, satisfying the hackathon's requirement to use at least one Google Cloud infrastructure service. |
| Real-time sync | Firestore supports real-time listeners. When the agent updates data, the frontend dashboard can reflect changes instantly without polling. |
| Subcollections | Firestore's subcollection model maps perfectly to our architecture — each user has their own nested collections for contacts, emails, patterns, and more. |

### What We Do NOT Store in Firestore

To keep costs manageable and performance fast, we split storage across
two Google Cloud services:

| Data | Where It Lives | Why |
|---|---|---|
| Metadata (sender, subject, timestamps, classification) | Firestore | Structured, queryable, fast reads |
| Full email body text (`bodyFull`) | Cloud Storage | Large blobs are cheaper to store in Cloud Storage than in Firestore documents |
| Detailed activity logs (raw traces) | Cloud Logging | Cheaper than Firestore writes, built-in for Google Cloud, better for high-volume log ingestion |
| Summary activity logs (aggregated) | Firestore | Quick access for the dashboard, low volume |

This split reduces Firestore costs by **60-70%** compared to storing
everything in Firestore.

---

## The 9 Memory Rooms

The database is organized into **9 memory rooms**. Each room stores a
specific type of information the agent needs to function, learn, and improve.

Think of these as 9 rooms in the agent's mind.

---

### Room 1: Users

**What it stores:** Information about each person using the system.

**Why it matters:** The agent needs to know who it is working for. Different
users have different VIPs, different tones, different definitions of
important. The agent must keep these completely separate.

**Fields:**

| Field | Type | Description |
|---|---|---|
| userId | string | Unique identifier for the user |
| displayName | string | User's full name |
| email | string | User's primary email address |
| connectedAccounts | array | List of connected email accounts. Each entry contains: `{ accountId, provider, email, displayName, connectedAt }` |
| oauthTokens | map | Encrypted OAuth tokens for each connected email provider. Keyed by accountId. |
| timezone | string | User's timezone (e.g., "America/New_York") |
| briefingTime | string | Preferred daily briefing time (e.g., "08:30") |
| subscriptionPlan | string | Current plan (free, pro, business) |
| createdAt | timestamp | When the user signed up |
| lastActiveAt | timestamp | Last time the agent processed emails for this user |
| status | string | Account status (active, paused, suspended) |

**Key design decisions:**
- One user can connect multiple email accounts (e.g., work Gmail + personal
  Outlook). Each account gets a unique `accountId`. This accountId is
  carried through ALL downstream rooms so the agent always knows which
  connected account an email, classification, draft, or log entry belongs to.
- OAuth tokens are stored encrypted. Only the agent can decrypt them to
  access the user's inbox.
- The timezone field ensures the morning briefing is sent at the correct
  local time for each user.

**Firestore path:**
```
users/{userId}
```

---

### Room 2: Contacts (Sender Profiles)

**What it stores:** A profile for every person or company that has ever
sent the user an email.

**Why it matters:** This is one of the most important rooms. The agent makes
classification decisions based heavily on WHO sent the email. Without sender
profiles, the agent treats every stranger the same way. Over time, this room
fills up with rich profiles of every contact, and the agent becomes
incredibly fast and accurate.

**Fields:**

| Field | Type | Description |
|---|---|---|
| contactId | string | Unique identifier for this contact |
| email | string | The contact's email address |
| name | string | The contact's display name |
| domain | string | The email domain (e.g., "company.com") |
| userAssignedImportance | string | Importance level set by the user (VIP, normal, low, junk) |
| totalEmailsReceived | number | How many times this contact has emailed the user |
| totalRepliesSent | number | How many times the user replied to this contact |
| averageReplyTimeMinutes | number | Average time in minutes the user takes to reply |
| lastEmailAt | timestamp | When this contact last emailed the user |
| lastReplyAt | timestamp | When the user last replied to this contact |
| isKnownJunk | boolean | Whether this sender has been flagged as junk |
| isVIP | boolean | Whether the user has explicitly marked this sender as VIP |
| tags | array | Custom tags the agent has assigned (e.g., "client", "internal", "vendor") |
| notes | string | Any notes the user or agent has about this contact |
| firstSeenAt | timestamp | When this contact first appeared in the user's inbox |
| lastUpdatedAt | timestamp | When this profile was last updated |

**How the agent uses it:**

When a new email arrives, the agent first checks this room before doing
anything else. If the sender is already known, the agent can skip expensive
AI analysis and classify instantly.

```
New email from john@company.com

Agent checks Room 2:
  Found? Yes.
  Is john VIP? Yes.
  Average reply time? 2 hours.
  Always classified as important? Yes.

Decision: Skip AI analysis. Classify as IMPORTANT immediately.
Save an API call. Save time. Be efficient.
```

If the sender is NOT in this room, the agent knows this is someone new and
needs deeper analysis.

**Key design decisions:**
- The `averageReplyTimeMinutes` field helps the agent understand urgency.
  If the user always replies to someone within 30 minutes, that person
  is clearly important.
- The `isKnownJunk` flag allows instant filtering without AI calls.
- The `domain` field lets the agent identify patterns by company
  (e.g., all emails from @clientcorp.com are important).
- Profiles are updated after every email interaction using **Firestore
  transactions** to prevent data loss from concurrent updates. See the
  [Concurrency Handling](#concurrency-handling) section.

**Firestore path:**
```
users/{userId}/contacts/{contactId}
```

---

### Room 3: Emails

**What it stores:** The metadata of every email the agent has processed.
Full email body text is stored in Cloud Storage, not in Firestore.

**Why it matters:** The agent needs to reference past emails for many
reasons. When drafting a reply, it needs to read the full thread. When
summarizing, it needs to know what happened earlier in the conversation.
When learning patterns, it needs historical data.

**Fields (stored in Firestore — lightweight metadata):**

| Field | Type | Description |
|---|---|---|
| emailId | string | Unique identifier (from the email provider, e.g., Gmail message ID) |
| accountId | string | Which connected email account this email belongs to (references Room 1 `connectedAccounts[].accountId`) |
| threadId | string | The conversation/thread this email belongs to |
| from | string | Sender email address |
| fromName | string | Sender display name |
| to | array | List of recipients |
| cc | array | List of CC recipients |
| subject | string | Email subject line |
| bodyPreview | string | First 200 characters of the body (for quick display in dashboard and notifications) |
| bodyStoragePath | string | Cloud Storage path where the full body is stored (e.g., `gs://inboxagent-emails/{userId}/{emailId}.txt`) |
| bodyType | string | "plain" or "html" |
| attachments | array | List of attachment objects (name, type, size — not the file itself) |
| sentAt | timestamp | When the email was originally sent |
| processedAt | timestamp | When the agent processed this email |
| isRead | boolean | Whether the user has read this email |
| isReplied | boolean | Whether the user has replied to this email |
| labels | array | Labels or folders (e.g., "inbox", "important", "junk") |
| direction | string | "inbound" (received) or "outbound" (sent by user or agent) |
| currentClassification | map | Quick-access summary: `{ importanceLevel: "CRITICAL", confidence: 0.95, source: "ai_model" }` |

**Field stored in Cloud Storage (heavy content):**

| Data | Location | Format |
|---|---|---|
| Full email body text | Cloud Storage | Plain text or HTML file at `gs://inboxagent-emails/{userId}/{emailId}.txt` |

**Key design decisions:**
- The `accountId` field is **required**. It tells the agent which connected
  email account this email came from. Without it, the agent cannot
  distinguish between a user's work Gmail and personal Outlook.
- Full email body content is stored in **Cloud Storage**, not Firestore.
  Cloud Storage costs ~$0.02/GB/month vs Firestore's ~$0.18/GB/month. For
  a system processing thousands of emails, this saves significant money.
  The agent reads the body from Cloud Storage when it needs to draft a
  reply or generate a summary, then discards it from memory.
- The `bodyPreview` field stays in Firestore for fast display in the
  dashboard and notifications without a Cloud Storage round-trip.
- The `bodyStoragePath` field tells the agent exactly where to find the
  full body in Cloud Storage.
- The `currentClassification` map is a **denormalized summary** of the
  latest classification from Room 4. This allows the agent (and the
  dashboard) to read an email and its current classification in a single
  Firestore read, without a second read to Room 4. It is updated every
  time the classification changes. See Room 4 for the full classification
  record.
- After 60 days, the body file in Cloud Storage can be deleted to save
  space. The metadata in Firestore (sender, subject, classification,
  timestamp) stays permanently for pattern learning.
- The `threadId` field is critical for drafting. The agent needs to read
  the entire conversation before writing a reply.

**Firestore path:**
```
users/{userId}/emails/{emailId}
```

**Cloud Storage path:**
```
gs://inboxagent-emails/{userId}/{emailId}.txt
```

---

### Room 4: Classifications

**What it stores:** The agent's decision about every email it has processed.

**Why it matters:** This is the agent's judgment log. By storing every
classification decision, you can track accuracy, show the user what the
agent decided, and let the user correct mistakes. Correction is how the
agent learns.

**Fields:**

| Field | Type | Description |
|---|---|---|
| classificationId | string | Unique identifier |
| emailId | string | Which email this classification belongs to |
| accountId | string | Which connected email account this classification belongs to |
| importanceLevel | string | CRITICAL / IMPORTANT / LOW / JUNK |
| confidence | number | How sure the agent is (0.0 to 1.0) |
| reasoning | string | The AI's explanation in plain text (e.g., "Sender is CEO, subject contains URGENT, body requests immediate action") |
| classificationSource | string | How the decision was made: "ai_model" / "learned_pattern" / "user_preference" / "known_sender" |
| userOverridden | boolean | Whether the user has changed this classification |
| overriddenTo | string | What the user changed it to (if they corrected it) |
| overriddenAt | timestamp | When the user made the correction |
| createdAt | timestamp | When the classification was made |

**Relationship to Room 3 (Emails):**

Every email has exactly one active classification. We keep classifications
in a separate collection because they have their own lifecycle — the user
can override them, the agent can reclassify based on new patterns, and
confidence scores change over time. Embedding them inside the email document
would mean rewriting the full email document every time a classification
changes.

However, for fast single-read access, we **also** store a lightweight
summary on the email document itself (`currentClassification` map in Room 3).
This summary is updated whenever the classification changes, so the most
common operation (read email + check importance) requires only one Firestore
read instead of two.

```
Read path (fast):    Read email document --> get currentClassification map
                     1 Firestore read

Read path (full):    Read email document + read classification document
                     2 Firestore reads (when you need reasoning, history, etc.)

Write path:          Update classification document --> update email's
                     currentClassification map
                     2 Firestore writes (classification + email summary)
```

**How the agent uses it:**

This room enables correction-based learning, which is the most powerful
way the agent improves.

```
Agent classified email as LOW.
User manually marked it as CRITICAL.

The agent now has two pieces of information:
  1. What it thought (LOW)
  2. What the user wanted (CRITICAL)

It asks itself:
  "What did I miss? Let me look at the sender,
   the subject, the content. What pattern should
   I learn so I do not make this mistake again?"

This correction gets fed into Room 6 (Learning Patterns).
```

**Key design decisions:**
- The `reasoning` field is extremely important. When showing the user a
  notification, include the reasoning: "Classified as CRITICAL because the
  sender is your manager and the subject contains 'deadline'." This builds
  trust.
- The `classificationSource` field tells you whether the decision was made
  by the AI model, a learned pattern, an explicit user preference, or a
  known sender profile. This helps you understand the agent's performance.
- Track `confidence` over time. If the agent's average confidence is
  rising, it is learning. If it is falling, something may be wrong.

**Firestore path:**
```
users/{userId}/classifications/{classificationId}
```

---

### Room 5: Drafts

**What it stores:** Every response the agent has drafted for the user.

**Why it matters:** The agent drafts replies autonomously. But the user
must approve, edit, or reject them. This room tracks every draft and its
entire lifecycle from creation to approval.

**Fields:**

| Field | Type | Description |
|---|---|---|
| draftId | string | Unique identifier |
| emailId | string | Which email this draft is replying to |
| accountId | string | Which connected email account this draft is for |
| threadId | string | The conversation thread |
| draftBody | string | The full draft text the agent wrote |
| draftSubject | string | The subject line (usually "Re: original subject") |
| tone | string | The tone the agent used (formal / casual / neutral) |
| status | string | pending / approved / edited / rejected / sent |
| userEditedBody | string | If the user edited the draft, their version is stored here |
| userEditDiff | string | What specifically the user changed (for learning) |
| approvedAt | timestamp | When the user approved the draft |
| sentAt | timestamp | When the email was actually sent |
| createdAt | timestamp | When the draft was created |
| responseTimeSeconds | number | How long the agent took to generate this draft |

**How the agent uses it:**

Storing the DIFFERENCE between the agent's draft and the user's edit is
extremely valuable for learning.

```
Agent drafted a formal reply.
User edited it to be casual and sent it.

Agent stores:
  - Original draft (formal)
  - User's version (casual)
  - This was for client X

Learning:
  "User prefers casual tone with client X.
   Future drafts for this client will be casual."
```

**Key design decisions:**
- The `status` field follows a clear lifecycle:
  ```
  pending --> approved --> sent
  pending --> edited --> sent
  pending --> rejected
  ```
- The `userEditDiff` field is gold for learning. Over time, the agent's
  drafts need fewer and fewer edits because it learns the user's style.
- The `responseTimeSeconds` field helps you monitor the agent's performance.
  Users expect drafts within seconds.
- The `accountId` field ensures the draft is sent from the correct email
  account when a user has multiple accounts connected.

**Firestore path:**
```
users/{userId}/drafts/{draftId}
```

---

### Room 6: Learning Patterns

**What it stores:** Rules and patterns the agent has discovered from user
behavior over time.

**Why it matters:** This is the room that makes the agent truly intelligent
over time. Without this, the agent relies entirely on the AI model's
general knowledge. With this, the agent has PERSONAL knowledge about THIS
specific user.

**Fields:**

| Field | Type | Description |
|---|---|---|
| patternId | string | Unique identifier |
| patternType | string | Type of pattern: sender / content / time / response |
| patternDescription | string | Human-readable description of the pattern |
| patternRule | map | The structured rule the agent can evaluate. Includes `triggerField` and `triggerValue` for fast lookup. |
| triggerField | string | What field this pattern matches on: domain / keyword / sender / time_range / label |
| triggerValue | string | The specific value to match: "clientcorp.com" / "budget" / "9:00-17:00" |
| confidence | number | How confident the agent is in this pattern (0.0 to 1.0) |
| timesApplied | number | How many times this pattern has been used to make a decision |
| timesConfirmed | number | How many times the user confirmed the pattern was correct |
| timesRejected | number | How many times the user's behavior contradicted the pattern |
| source | string | How this pattern was discovered: "auto_learned" / "user_correction" / "manual_rule" |
| isActive | boolean | Whether this pattern is currently being used |
| firstDiscoveredAt | timestamp | When this pattern was first identified |
| lastConfirmedAt | timestamp | When this pattern was last confirmed by user behavior |
| lastAppliedAt | timestamp | When this pattern was last used to make a decision |

**Types of patterns:**

**Sender patterns:**
- "Emails from @clientcorp.com are always important"
- "Emails from newsletter@spammy.com are always junk"
- "Emails from the user's sister are important but not urgent"

**Content patterns:**
- "Emails containing the word 'budget' are always critical"
- "Emails with 'FYI' in the subject are always low priority"
- "Emails mentioning 'deadline' or 'ASAP' should be boosted"

**Time patterns:**
- "User checks email at 9 AM and 5 PM"
- "User never responds to emails after 10 PM"
- "On weekends, only critical notifications should be sent"

**Response patterns:**
- "User signs off with 'Cheers' for internal emails"
- "User uses 'Dear [Name]' for new clients"
- "User keeps replies under 3 sentences for quick questions"

**How the agent uses it (with caching):**

Patterns are loaded into an **in-memory cache** at agent startup and
refreshed every 15 minutes. The agent does NOT read all patterns from
Firestore for every email. Instead:

```
STEP 1: Agent startup
  - Load all active patterns from Firestore into memory cache
  - Index them by triggerField for fast lookup

STEP 2: New email arrives
  - Extract key fields from the email:
      domain of sender --> check cache for domain patterns
      subject keywords --> check cache for keyword patterns
      sender email --> check cache for sender patterns
      time of day --> check cache for time patterns

  - Only evaluate patterns whose triggerField matches the
    email's extracted fields
  - This means instead of checking all 200+ patterns,
    the agent checks 5-15 relevant patterns

STEP 3: Pattern updated
  - When the agent learns a new pattern or updates confidence,
    write to Firestore AND update the in-memory cache
  - Cache and Firestore stay in sync

STEP 4: Periodic refresh
  - Every 15 minutes, reload all active patterns from Firestore
  - This catches any patterns updated by other processes
```

**Cache structure (in memory):**
```
patternsByDomain:
  "clientcorp.com" --> [pattern_001, pattern_007]
  "spammy.com"     --> [pattern_003]

patternsByKeyword:
  "budget"   --> [pattern_002]
  "deadline" --> [pattern_005]
  "fyi"      --> [pattern_008]

patternsBySender:
  "john@company.com"   --> [pattern_010]
  "newsletter@x.com"   --> [pattern_012]

patternsByTime:
  "weekday_morning"    --> [pattern_015]
  "weekend"            --> [pattern_018]
```

This approach means:
- Pattern checks are **in-memory lookups** (microseconds), not Firestore
  reads (milliseconds)
- Only relevant patterns are evaluated, not all 200+
- Firestore is still the source of truth (cache is rebuilt from it)
- Cost is near zero for pattern evaluation after the initial load

**Key design decisions:**
- The `triggerField` and `triggerValue` fields are what make the cache
  work. Without them, the agent cannot do fast lookup and would have to
  evaluate every pattern linearly.
- Over time, this room becomes the agent's core intelligence. After 2-3
  months, patterns handle 80% of decisions without needing the AI model
  at all. This saves cost and makes the agent faster.
- The `confidence` field should increase every time a pattern is confirmed
  and decrease every time it is contradicted. If confidence drops below
  a threshold (e.g., 0.3), the pattern should be deactivated
  (`isActive = false`).
- The `source` field is important for trust. "auto_learned" patterns
  might be less reliable than "user_correction" patterns where the user
  explicitly taught the agent.

**Firestore path:**
```
users/{userId}/patterns/{patternId}
```

---

### Room 7: User Preferences

**What it stores:** Explicit settings the user has chosen.

**Why it matters:** The agent needs to know the user's explicit wishes,
not just learned patterns. There is a difference between what the agent
figures out on its own and what the user has directly told it. Preferences
always override learned patterns.

**Fields:**

| Field | Type | Description |
|---|---|---|
| preferenceId | string | Unique identifier |
| category | string | Category: notification / priority / drafting / privacy / schedule |
| key | string | The specific preference name |
| value | string / number / boolean | The preference value |
| description | string | Human-readable description of what this preference does |
| scope | string | "global" (applies to all accounts) or "account" (applies to a specific account) |
| accountId | string | If scope is "account", which connected account this applies to. Null for global preferences. |
| updatedAt | timestamp | When this preference was last changed |

**Key preferences the user can set:**

**Notification preferences:**
- `quiet_hours_enabled` -- Whether to suppress non-critical notifications at night
- `quiet_hours_start` -- Start time (e.g., "22:00")
- `quiet_hours_end` -- End time (e.g., "07:00")
- `critical_notification_sound` -- Whether critical emails make a sound
- `important_notification_style` -- Push notification, badge only, or silent
- `weekend_notifications` -- Whether to send non-critical notifications on weekends

**Priority preferences (can be scoped per account):**
- `vip_senders` -- List of email addresses explicitly marked as VIP
- `blocked_senders` -- List of email addresses or domains to always junk
- `blocked_domains` -- List of domains to always junk
- `always_critical_keywords` -- List of words that always boost to critical
- `always_low_keywords` -- List of words that always reduce to low

**Drafting preferences (can be scoped per account):**
- `default_tone` -- Default tone for drafts (formal / casual / auto)
- `auto_send_enabled` -- Whether the agent can send without approval
- `auto_send_for` -- List of email addresses where auto-send is allowed
- `preferred_sign_off` -- Default sign-off (e.g., "Best regards")
- `max_draft_length` -- Maximum length for draft responses

**Privacy preferences:**
- `email_retention_days` -- How long to keep full email content (e.g., 30)
- `allow_cloud_processing` -- Whether emails can be sent to the AI model
- `anonymize_logs` -- Whether to anonymize sender info in activity logs

**Schedule preferences:**
- `briefing_time` -- When to send the daily briefing (e.g., "08:30")
- `briefing_enabled` -- Whether daily briefings are active
- `briefing_days` -- Which days to send briefings (weekdays only, every day, etc.)

**Key design decisions:**
- The `scope` and `accountId` fields are essential. A user with a work
  Gmail and personal Outlook will have different VIPs, different tones,
  and different notification settings for each account. Global preferences
  (like quiet hours) apply to all accounts. Account-specific preferences
  (like VIP senders) apply only to one account.
- There is an important difference between Room 6 and Room 7. Room 6 is
  what the agent LEARNED. Room 7 is what the user TOLD it. Preferences
  always override learned patterns.
- If a learned pattern says "John's emails are important" but the user
  preference says "Mark all emails from John as junk," the user's
  preference wins. Always.
- Preferences should be easy to change through the dashboard. The user
  should feel in control.

**Firestore path:**
```
users/{userId}/preferences/{preferenceId}
```

---

### Room 8: Briefings

**What it stores:** The summaries the agent creates for the user.

**Why it matters:** The daily briefing is a core feature of InboxAgent. The
agent stores past briefings so the user can look back at previous days, and
so the agent can track trends and patterns over time.

**Fields:**

| Field | Type | Description |
|---|---|---|
| briefingId | string | Unique identifier |
| briefingType | string | Type: daily / weekly / on_demand |
| generatedAt | timestamp | When the briefing was created |
| briefingText | string | The full briefing text |
| totalEmailsProcessed | number | Total emails processed in this period |
| criticalCount | number | Number of critical emails |
| importantCount | number | Number of important emails |
| lowCount | number | Number of low-priority emails |
| junkCount | number | Number of junk emails filtered |
| criticalEmails | array | List of email IDs included in the critical section |
| importantEmails | array | List of email IDs included in the important section |
| draftsCreated | number | Number of draft replies created |
| draftsPending | number | Number of drafts still waiting for user approval |
| wasReadByUser | boolean | Whether the user opened the briefing |
| userActionItems | array | List of items the user still needs to act on |
| userFeedback | string | Optional feedback from the user on the briefing quality |
| accountBreakdown | map | Per-account stats if user has multiple accounts connected: `{ "account_001": { critical: 2, important: 3 }, "account_002": { critical: 1, important: 0 } }` |

**How the agent uses it:**

Storing briefings over time lets the agent detect trends.

```
Monday briefing:    "3 critical, 5 important, 18 low, 24 junk"
Tuesday briefing:   "1 critical, 8 important, 22 low, 30 junk"
Wednesday briefing: "0 critical, 2 important, 15 low, 45 junk"

The agent notices: junk emails are increasing day over day.
It might tell the user: "Junk volume is up 80% this week.
I have auto-filtered 45 emails. Want me to block these domains?"
```

**Key design decisions:**
- The `wasReadByUser` field helps the agent learn if the briefing time
  is correct. If the user consistently reads it 2 hours after it is
  sent, the agent can suggest changing the briefing time.
- The `userActionItems` field tracks what the user still needs to do.
  If critical items remain unaddressed after several hours, the agent
  can send a reminder.
- The `accountBreakdown` map lets users with multiple connected accounts
  see how each account is performing separately.

**Firestore path:**
```
users/{userId}/briefings/{briefingId}
```

---

### Room 9: Agent Activity Log

**What it stores:** A summary log of the agent's actions. Detailed traces
are stored in Cloud Logging for cost efficiency.

**Why it matters:** This is for transparency, debugging, and trust. The user
should be able to see exactly what the agent has been doing in the
background. If the agent makes a mistake, you can trace exactly what
happened. This room also serves as an audit trail.

**Two-tier logging strategy:**

To avoid the high cost of writing hundreds of individual log documents
per user per day in Firestore, we split activity logging into two tiers:

| Tier | Where | What | Volume |
|---|---|---|---|
| Detailed traces | Cloud Logging | Every individual action with full context (AI reasoning, tokens used, raw input/output) | ~500 entries/user/day |
| Summary logs | Firestore | Aggregated action summaries every 5 minutes (what happened, how many emails processed, any errors) | ~12-20 entries/user/day |

This reduces Firestore log writes by **95%** compared to logging every
individual action in Firestore.

**Firestore fields (summary logs — Room 9):**

| Field | Type | Description |
|---|---|---|
| logId | string | Unique identifier |
| accountId | string | Which connected email account this log entry is about |
| periodStart | timestamp | Start of this logging window (e.g., 9:00 AM) |
| periodEnd | timestamp | End of this logging window (e.g., 9:05 AM) |
| actionsSummary | map | Aggregated counts: `{ fetched: 5, classified: 5, summarized: 2, drafted: 1, notified: 2, errors: 0 }` |
| emailsProcessed | array | List of email IDs processed in this window |
| classificationsMade | array | List of classification IDs created in this window |
| draftsCreated | array | List of draft IDs created in this window |
| notificationsSent | array | List of notification descriptions sent |
| errors | array | List of any errors that occurred |
| totalTokensUsed | number | Total AI tokens consumed in this window (for cost tracking) |
| totalDurationMs | number | Total processing time in this window |
| createdAt | timestamp | When this summary log was created |

**Cloud Logging fields (detailed traces):**

Each individual action produces a structured log entry in Cloud Logging:

```
{
  "timestamp": "2026-08-19T09:00:15Z",
  "userId": "user_123",
  "accountId": "account_001",
  "actionType": "classify",
  "emailId": "email_789",
  "toolUsed": "classifier",
  "aiModelUsed": "gemini-3.5-flash",
  "aiReasoning": "Sender is CEO, subject contains URGENT",
  "importanceLevel": "CRITICAL",
  "confidence": 0.95,
  "result": "success",
  "tokensUsed": 342,
  "durationMs": 1200
}
```

Cloud Logging is significantly cheaper than Firestore for high-volume
writes, has built-in search and filtering, and integrates natively with
Google Cloud dashboards for monitoring.

**How the user sees it (via the dashboard reading Firestore summaries):**

```
AGENT ACTIVITY LOG
====================

9:00 AM - 9:05 AM
  Fetched 12 new emails from Gmail
  Checked sender profiles (4 known, 8 unknown)
  Sent 8 to Gemini for classification
  Classified 3 as IMPORTANT, 2 as LOW, 3 as JUNK
  Drafted 1 reply
  Sent 2 notifications
  Tokens used: 2,847

9:05 AM - 9:10 AM
  User approved draft for client@acmecorp.com
  Email sent successfully
  Updated sender profile: client@acmecorp.com
  1 error: Gmail API timeout (retried successfully)
  Tokens used: 120
```

For deep debugging, developers can go to **Cloud Logging** in the Google
Cloud Console and search for individual trace entries with full AI
reasoning and context.

**Key design decisions:**
- This two-tier approach cuts Firestore log costs by **95%** while
  keeping full debugging capability in Cloud Logging.
- The `totalTokensUsed` field in the summary log is critical for cost
  tracking. You need to know how much each user costs you in API calls.
- The `errors` array lets the dashboard surface problems to the user.
  If the agent had 5 errors in a morning, the user should know.
- Summary logs in Firestore should be retained for 30 days, then
  archived or deleted. Cloud Logging entries have configurable
  retention policies (default 30 days, extendable).

**Firestore path:**
```
users/{userId}/activityLog/{logId}
```

**Cloud Logging:**
```
Structured log with labels: { userId, accountId, actionType }
```

---

## How All 9 Rooms Connect

```
EMAIL ARRIVES
     |
     v
Room 1 (Users) ---------> "This belongs to User A, Account X"
     |
     v
Room 2 (Contacts) ------> "I know this sender. VIP. Important."
     |
     v
Room 7 (Preferences) ---> "User wants notifications for VIPs
                             on this account"
     |
     v
Room 6 (Patterns) ------> "Emails from this domain always get
                            fast-tracked" (from memory cache)
     |
     v
Room 3 (Emails) --------> "Store metadata in Firestore,
                             body in Cloud Storage"
     |
     v
Room 4 (Classifications) > "Classify as IMPORTANT with reasoning,
                             update email's currentClassification"
     |
     v
Room 5 (Drafts) --------> "Draft a reply for this email"
     |
     v
Room 8 (Briefings) -----> "Add to today's briefing"
     |
     v
Room 9 (Activity Log) --> "Log summary in Firestore,
                            detailed trace in Cloud Logging"
     |
     v
USER GETS NOTIFIED
```

### Priority Order (When Rooms Conflict)

```
1. Room 7 (User Preferences)     ALWAYS WINS
   The user's explicit choice overrides everything.
   Scoped to the specific accountId when applicable.

2. Room 2 (Contacts)             HIGH PRIORITY
   Known sender profiles are trusted.
   Updated using transactions to prevent data loss.

3. Room 6 (Learning Patterns)    MEDIUM PRIORITY
   Learned patterns shape decisions but can be overridden.
   Served from memory cache for speed.

4. Room 4 (Classifications)      BASELINE
   AI model classification is the fallback when no
   patterns or profiles match.
```

---

## Data Flow Diagram

```
+-----------+       +----------+       +----------------+
|  Gmail    | ----> |  Agent   | ----> |  Room 1        |
|  API      |       |  (ADK +  |       |  (Users)       |
|  (Fetch)  |       |  Gemini) |       +----------------+
+-----------+       |          |
                    |          | ----> |  Room 2        |
                    |          |       |  (Contacts)    |
                    |          |       +----------------+
                    |          |
                    |  MEMORY  | ----> |  Room 6        |
                    |  CACHE   |       |  (Patterns)    |
                    |          |       +----------------+
                    |          |
                    |          | ----> |  Room 7        |
                    |          |       |  (Preferences) |
                    |          |       +----------------+
                    |          |
                    |          | ----> |  Room 3        |
                    |          |       |  (Email meta)  |
                    |          |       +----------------+
                    |          |              |
                    |          |              v
                    |          |       +----------------+
                    |          |       |  Cloud Storage |
                    |          |       |  (Email body)  |
                    |          |       +----------------+
                    |          |
                    |          | ----> |  Room 4        |
                    |          |       |  (Classify)    |
                    |          |       +----------------+
                    |          |
                    |          | ----> |  Room 5        |
                    |          |       |  (Drafts)      |
                    |          |       +----------------+
                    |          |
                    |          | ----> |  Room 8        |
                    |          |       |  (Briefings)   |
                    |          |       +----------------+
                    |          |
                    |          | ----> |  Room 9        |
                    |          |       |  (Summary Log) |
                    +----------+       +----------------+
                         |
                         | ----> |  Cloud Logging       |
                         |       |  (Detailed Traces)   |
                         |       +-----------------------+
                         |
                         v
                  +--------------+       +----------------+
                  |  Firebase    | ----> |  React         |
                  |  Cloud       |       |  Dashboard     |
                  |  Messaging   |       |  (Frontend)    |
                  +--------------+       +----------------+
                         |
                         v
                  +--------------+
                  |  User Phone  |
                  |  Push        |
                  |  Notification|
                  +--------------+
```

---

## Search Strategy

Firestore does not support full-text natively. For a hackathon demo,
structured queries on sender, date, labels, and classification level are
sufficient. For production, a dedicated search service is required.

### Hackathon (Structured Queries Only)

```
Supported queries (native Firestore):
  - All emails from a specific sender
  - All emails from a specific domain
  - All emails within a date range
  - All emails with a specific classification level
  - All emails with a specific label
  - All unread emails
  - All emails with pending drafts

These cover 80% of what the user needs because the
AGENT does the heavy lifting. The user rarely searches
manually — the agent finds, classifies, and summarizes
for them.
```

### Production (Add Search Service)

```
Option 1: Algolia
  - Sync email metadata (sender, subject, preview, labels)
    to Algolia index
  - Instant full-text search with typo tolerance
  - Cost: Free tier up to 10K records, then ~$50/month

Option 2: Meilisearch (self-hosted on Cloud Run)
  - Open-source alternative to Algolia
  - Deploy on Google Cloud Run
  - Cost: Only Cloud Run hosting costs

Option 3: Firestore + client-side search for small volumes
  - For users with < 5,000 emails, fetch metadata and
    search client-side
  - Not scalable but works for early users

Recommended for production: Algolia for speed and ease,
or Meilisearch for cost control.
```

### What Gets Indexed for Search

```
Indexed (searchable):
  - sender email and name
  - subject line
  - bodyPreview (first 200 chars)
  - labels
  - classification level
  - date

NOT indexed (too large, too sensitive):
  - bodyFull (stored in Cloud Storage, not searchable)
  - full classification reasoning
  - draft content
```

---

## Concurrency Handling

When the agent processes multiple emails simultaneously, concurrent
writes to the same document can cause data loss. This is a known
Firestore challenge with well-established solutions.

### The Problem

```
Email A from john@company.com arrives at 9:00:00
Email B from john@company.com arrives at 9:00:01

Agent processes both in parallel:
  Thread 1: Read contact (totalEmailsReceived = 47)
  Thread 2: Read contact (totalEmailsReceived = 47)
  Thread 1: Write contact (totalEmailsReceived = 48)
  Thread 2: Write contact (totalEmailsReceived = 48)  <-- WRONG!
  Should be: totalEmailsReceived = 49
```

### The Solution: Firestore Transactions

All writes to shared documents (contacts, sender profiles) use
Firestore transactions or atomic operations.

**For incrementing counters (totalEmailsReceived, totalRepliesSent):**
```
Use FieldValue.increment(1)
This is an atomic operation. No read-modify-write cycle needed.
Even if two threads increment simultaneously, the final
value will be correct.
```

**For complex updates (updating averageReplyTimeMinutes):**
```
Use a Firestore transaction:
  1. BEGIN transaction
  2. READ contact document
  3. CALCULATE new average
  4. WRITE updated document
  5. COMMIT transaction

If another thread modified the document between step 2 and 4,
Firestore will automatically retry the entire transaction.
```

**For creating new documents (new contacts, new classifications):**
```
Generate the document ID client-side before writing.
Use set() with a known ID rather than add() with auto-ID.
This prevents duplicate documents for the same contact.
```

### Documents That Need Transaction Protection

| Room | Document | Why |
|---|---|---|
| Room 2 | Contacts | Multiple emails from same sender processed concurrently |
| Room 4 | Classifications | User correction while agent is reclassifying |
| Room 6 | Patterns | Pattern confidence updated by multiple emails at once |
| Room 5 | Drafts | User approving while agent is updating status |

### Documents That Do NOT Need Transactions

| Room | Document | Why |
|---|---|---|
| Room 3 | Emails | Each email is a unique document, no concurrent writes to the same doc |
| Room 8 | Briefings | Generated once per cycle, not concurrent |
| Room 9 | Activity Log | Append-only summaries, no conflicts possible |

---

## Security & Encryption

### Actual Security Model

It is important to be honest about how security works in this system.

**Frontend (User's Browser/Mobile App):**
- Communicates with the backend over HTTPS (TLS in transit)
- Authenticates via Firebase Authentication (Google OAuth)
- Can ONLY read/write data through the backend API
- Never has direct access to Firestore or Cloud Storage

**Backend (Agent on Cloud Run):**
- Runs as a service with a **Google Cloud service account**
- Uses the **Firebase Admin SDK** which bypasses Firestore security rules
- All data access is controlled by **application logic**, not database rules
- The backend enforces that each user can only access their own data
  by scoping all queries to the authenticated user's userId

**What This Means:**
```
Firestore security rules are NOT the primary security mechanism.
The primary security is:
  1. The backend API requires authentication (Firebase Auth)
  2. The backend scopes all data access to the authenticated user
  3. The service account key is stored in Google Secret Manager
  4. No direct database access from the frontend

If the backend code has a bug that passes the wrong userId,
the Admin SDK will write to the wrong user's data with no
Firestore rule to stop it. Security depends on correct
application code.
```

**Why we use Admin SDK instead of direct Firestore access:**
- The agent needs to read/write across all user collections
- The agent runs server-side (not in the user's browser)
- The agent needs elevated access to perform background tasks
- Firestore security rules cannot express complex application logic
  like "only the agent service account can write classification data"

### What Is Encrypted

| Data | Encryption at Rest | Encryption in Transit | Who Can Read |
|---|---|---|---|
| OAuth tokens | Google-managed encryption (AES-256) + app-level encryption | TLS | Only the agent backend |
| Email metadata | Google-managed encryption (AES-256) | TLS | Only the agent backend and the authenticated user |
| Email body (Cloud Storage) | Google-managed encryption (AES-256) | TLS | Only the agent backend |
| User preferences | Google-managed encryption (AES-256) | TLS | Only the authenticated user |
| Activity logs | Google-managed encryption (AES-256) | TLS | Only the authenticated user |
| Classification reasoning | Google-managed encryption (AES-256) | TLS | Only the authenticated user |

### Application-Level Security Measures

```
1. OAuth tokens are encrypted with an additional app-level key
   before storing in Firestore, on top of Google's default
   encryption. This provides defense-in-depth.

2. The service account key is stored in Google Secret Manager,
   not in code or environment variables.

3. Cloud Run service is configured with IAM policies that
   restrict which service accounts can invoke it.

4. All Firestore and Cloud Storage access uses the principle
   of least privilege — the service account has only the
   permissions it needs.

5. Cloud Audit Logs are enabled to track all admin access
   to Firestore and Cloud Storage.
```

### Privacy Principles

```
1. Email body content is deleted from Cloud Storage after the
   user-configured retention period (default 60 days)
2. OAuth tokens are encrypted and never exposed to the frontend
3. The activity log can be anonymized if the user enables it
4. The user can delete all their data at any time (right to erasure)
5. No data is shared with third parties
6. The Gemini API is called with zero-retention mode enabled
   (Google does not store or use your prompts for training)
```

---

## Cost Optimization

This section documents the specific cost-saving measures built into
the database architecture.

### Measure 1: Email Body in Cloud Storage

```
Problem:  Firestore charges ~$0.18/GB/month for storage.
          Email bodies average 5KB each. At 100 emails/day/user,
          that is 1.5MB/month/user in Firestore.

Solution: Store email bodies in Cloud Storage at ~$0.02/GB/month.
          Keep only metadata (500 bytes) in Firestore.

Savings:  ~89% reduction in storage costs for email content.
```

### Measure 2: Two-Tier Activity Logging

```
Problem:  500 individual Firestore writes per user per day
          for activity logs. At 1,000 users, that is
          500,000 writes/day = ~$0.90/day = ~$27/month
          just for logs.

Solution: Write detailed traces to Cloud Logging (much cheaper).
          Write aggregated summaries to Firestore every 5 minutes.
          12 summaries per hour x 16 active hours = ~192 writes/day.

Savings:  ~95% reduction in Firestore write costs for logging.
          500 writes --> 12 writes per hour.
```

### Measure 3: Pattern Caching

```
Problem:  If the agent reads all patterns from Firestore for
          every email, that is 200+ reads per email.

Solution: Cache active patterns in memory, refresh every 15 minutes.
          Pattern evaluation is in-memory (near zero cost).

Savings:  ~99% reduction in Firestore read costs for pattern
          evaluation.
```

### Measure 4: Denormalized Classification on Email

```
Problem:  Reading an email + its classification requires 2
          Firestore reads per email.

Solution: Store a lightweight currentClassification map on the
          email document. Common operations need only 1 read.

Savings:  ~50% reduction in reads for the most common operation.
```

### Measure 5: Email Body Retention Policy

```
Problem:  Email bodies accumulate indefinitely, growing storage
          costs forever.

Solution: Delete body files from Cloud Storage after the
          user-configured retention period (default 60 days).
          Keep metadata in Firestore permanently for learning.

Savings:  Storage costs plateau instead of growing indefinitely.
```

### Measure 6: Batch Writes Where Possible

```
Problem:  Individual writes for each small update are expensive.

Solution: Batch related writes into single transactions where
          possible. For example, when processing a batch of
          emails, write all classifications in a single batch
          write instead of individual writes.

Savings:  Reduces write operations by 30-50% during bulk
          processing cycles.
```

### Estimated Cost per User per Month (After All Optimizations)

```
Component                     Without Optimizations   With Optimizations
===========================================================================
Firestore reads               $1.50                   $0.30
Firestore writes              $2.70                   $0.15
Firestore storage             $0.50                   $0.10
Cloud Storage (email bodies)  N/A                     $0.05
Cloud Logging (detailed logs) N/A                     $0.10
===========================================================================
TOTAL                         $4.70                   $0.70

Savings: ~85%
```

---

## Scaling Considerations

### Read vs Write Ratio

```
Your agent is READ-HEAVY.

For every 1 write (storing a new email), there are 10+ reads:
  - Check sender profile (read)
  - Load user preferences (read)
  - Load learning patterns (read from cache, not Firestore)
  - Load recent email history (read)
  - Load active drafts (read)
  - ... and so on

Firestore is optimized for this. It handles read-heavy
workloads extremely well.
```

### Data Growth Estimates

```
Per user per day (with optimizations):
  Emails stored:          ~100 documents (Room 3, metadata only)
  Email bodies:           ~100 files in Cloud Storage
  Classifications:        ~100 documents (Room 4)
  Drafts:                 ~10 documents (Room 5)
  Activity log summaries: ~12-20 documents (Room 9)
  Contact updates:        ~20 document writes (Room 2, with transactions)
  Briefings:              ~1 document (Room 8)
  Pattern updates:        ~5 document writes (Room 6)

Per user per month:
  New Firestore documents:  ~7,500 (down from ~20,000)
  Cloud Storage files:      ~3,000 email body files
  Firestore storage:        ~5-10 MB (metadata only)
  Cloud Storage:            ~45 MB (email bodies, before retention cleanup)

At 1,000 users:
  Firestore documents/month: ~7,500,000
  Cloud Storage files/month: ~3,000,000
  Firestore storage:         ~5-10 GB
  Cloud Storage:             ~45 GB (before retention cleanup)
```

---

## Disaster Recovery & Backup

### Firestore Automated Backups

```
Google Cloud offers managed Firestore backups:
  - Automated daily backups
  - Stored in a separate Google Cloud location
  - Can be used to restore data to any backup point
  - Configured via the Firebase Console or gcloud CLI

Setup:
  - Enable managed backups in the Firebase Console
  - Set backup schedule (recommended: daily at 3 AM UTC)
  - Backups are retained for the configured period
```

### Cloud Storage Versioning

```
Cloud Storage supports object versioning:
  - When enabled, overwritten or deleted files are preserved
    as noncurrent versions
  - Protects against accidental deletion of email body files
  - Can be configured with lifecycle rules to delete old
    versions after a retention period

Setup:
  - Enable versioning on the inboxagent-emails bucket
  - Set lifecycle rule: delete noncurrent versions after 30 days
```

### Recovery Scenarios

| Scenario | Recovery Method | RTO |
|---|---|---|
| Accidental data deletion | Restore from Firestore managed backup | Hours |
| Firestore corruption | Restore from managed backup to a new database | Hours |
| Cloud Storage file deletion | Restore from object versioning | Minutes |
| Service account compromise | Rotate keys in Secret Manager, revoke old key | Minutes |
| Full region outage | Firestore multi-region replication (if configured) | Automatic |

### What We Do NOT Back Up

```
- Cloud Logging entries (detailed traces): These are operational
  data, not business data. They can be regenerated by replaying
  email processing. Loss is inconvenient but not catastrophic.

- In-memory pattern cache: This is rebuilt from Firestore on
  agent restart. No backup needed.
```

---

## Summary

The database is the foundation of InboxAgent. It is not just a place to
store data. It is the agent's memory — the reason it can learn, adapt,
and become more useful every day.

| Room | Purpose | Storage | Importance |
|---|---|---|---|
| 1. Users | Know who the agent works for | Firestore | Essential |
| 2. Contacts | Know every sender's profile (with transactions) | Firestore | Critical |
| 3. Emails | Store metadata + body in Cloud Storage | Firestore + Cloud Storage | Critical |
| 4. Classifications | Track decisions + denormalized summary on email | Firestore | Critical |
| 5. Drafts | Manage response lifecycle | Firestore | High |
| 6. Learning Patterns | Agent intelligence (cached in memory) | Firestore + Memory Cache | Critical |
| 7. User Preferences | Respect explicit choices (scoped per account) | Firestore | Essential |
| 8. Briefings | Store summaries and track trends | Firestore | High |
| 9. Activity Log | Two-tier: summaries in Firestore, traces in Cloud Logging | Firestore + Cloud Logging | High |

**Key architectural decisions:**
- Email body content lives in **Cloud Storage**, not Firestore (cost savings)
- Detailed activity logs live in **Cloud Logging**, not Firestore (cost savings)
- Patterns are **cached in memory** for speed, synced from Firestore
- Contact updates use **Firestore transactions** to prevent data loss
- Classifications are stored separately but **denormalized** on email docs
- Every downstream document carries an **accountId** for multi-account support
- Security is enforced at the **application level** via the backend API, not via Firestore rules
- Automated **daily backups** via Firestore managed backups
- All optimizations reduce per-user costs by approximately **85%**

**The quality of your database design determines whether your agent
is a toy or a product.**
