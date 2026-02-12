# Clarity — Written Proposal

**For hackathon judges:** This 1–2 page document explains the problem we solve, who we built Clarity for, and how we monetize with subscriptions.

---

## The Problem

People constantly have **ideas** and **reminders** scattered across notes, calendars, and their head. Switching between apps and devices leads to lost follow-through and mental clutter. They need:

- **One place** to capture ideas (inbox) and turn them into time- or location-based reminders.
- **Reliability** — reminders that fire on time (or when they arrive somewhere) so nothing falls through the cracks.
- **Optional peace of mind** — cloud sync and real-time updates across devices for those who want their “second brain” backed up and available everywhere.

Generic to-do and note apps don’t combine **capture → schedule → notify** in a simple, focused flow. Clarity does: capture in the Ideas inbox, schedule as reminders (with snooze and recurrence), and get notified on device or at a custom location.

---

## Target Audience

| Segment | Description | Why Clarity |
|--------|--------------|-------------|
| **Busy professionals** | Need to act on ideas and commitments at the right time or place. | Single app for ideas + reminders; location-based and time-based triggers; optional cloud sync. |
| **Students & creators** | Capture inspiration and tie it to deadlines or habits. | Inbox for raw ideas; turn ideas into reminders with recurrence and snooze. |
| **Anyone avoiding subscription fatigue** | Willing to pay for real value, not for features they don’t use. | Free tier is fully usable on one device; Pro is a clear upgrade (sync + advanced features). |

We focus on **mobile-first** users who want to capture and act without friction, and who may later pay for cross-device sync and a persistent “second brain.”

---

## Monetization Strategy

We use a **freemium subscription** model, powered by **RevenueCat** for cross-platform in-app purchases and subscription management.

- **Free tier**
  - Full use of Ideas (inbox) and Reminders on **one device**.
  - Time-based and location-based reminders, snooze sets, and notifications.
  - Data stored locally; no account required to start.

- **Pro (subscription)**
  - **Cloud sync** — ideas and reminders sync across devices via Firebase.
  - **Real-time updates** — changes appear everywhere when signed in.
  - **Notes & second brain** — persistent notes tied to ideas.
  - **Priority support** — direct line for Pro subscribers.

RevenueCat is our **single source of truth** for “is this user Pro?” Entitlements drive feature access (e.g. cloud sync vs local-only). We do not derive Pro status from our own backend; we rely on RevenueCat for subscription state, restore purchases, and offering presentation. This keeps paywalls and entitlements consistent on iOS and Android and simplifies compliance and analytics.

**Why subscriptions:** Recurring revenue aligns with ongoing value (sync, real-time updates, support). A simple Pro tier keeps the product easy to understand and avoids one-off purchase complexity.

---

*Provide this link to judges for the 1–2 page document: **[Link to this document]** (e.g. GitHub repo `docs/WRITTEN_PROPOSAL.md` or hosted URL).*
