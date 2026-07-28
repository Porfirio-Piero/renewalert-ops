# RenewAlert Ops — SMB Compliance & Expiry Hub

**Product Requirements Document**
**Date:** July 28, 2026
**Problem Scout ID:** PROB-081-REVALIDATED
**Score:** 9.5/10 | **Tier:** 1 (Build-Ready) | **Est. Build:** 6 hours

---

## Problem Statement

Small businesses (5-50 employees) track business licenses, permits, insurance policies, certifications, and subscriptions across 4-5 separate spreadsheets. When something expires unnoticed, the consequences are real: fines, liability exposure, and even forced closure. Current solutions are either enterprise-priced ($49+/mo minimum) or generic calendar reminders that don't understand compliance.

**Key Quote:** *"I'm using a messy spreadsheet and Google Calendar reminders, but I still feel like I'm constantly worried I'm forgetting something."* — Reddit r/SaaS, Jan 2026

**Why Now:** 60% of businesses still on Excel for compliance tracking. Fear-driven purchase (fines, business closure risk). SMB segment still wide open under $30/mo.

---

## Target Users

- Small business owners (5-50 employees)
- Office managers handling compliance tracking
- Operations coordinators
- Solo professionals with multiple business licenses/insurance policies

---

## Core Features (P0 — Must Ship)

### 1. Compliance Dashboard
- Single view of ALL tracked items (licenses, permits, insurance, certifications, subscriptions)
- Status badges: ✅ Active | ⚠️ Due Soon (30 days) | 🔴 Overdue | 📋 Up for Renewal
- Sort by urgency (overdue first, then due soon, then active)
- Quick stats: Total tracked, Active, Due Soon, Overdue, Expiring This Month
- Empty state with "Add your first item" CTA

### 2. Item Management (Add/Edit/Delete)
- Add items with: Name, Category (License/Permit/Insurance/Certification/Subscription/Other), Provider Org, Issue Date, Expiry Date, Renewal URL, Notes, Cost
- Edit any field inline or via modal
- Delete with confirmation
- Auto-calculate days until expiry on every view

### 3. Smart Alert System
- Color-coded urgency levels: Green (60+ days) → Yellow (30-60 days) → Orange (7-30 days) → Red (0-7 days) → Blinking Red (Overdue)
- Dashboard-level alert banner when ANY item is overdue
- Per-item alert status visible at a glance
- "Snooze" option to temporarily dismiss low-priority alerts (7 days)

---

## P1 Features (Should Ship If Time Allows)

- **Calendar View:** Monthly calendar showing expiry dates, color-coded by urgency
- **Data Portability:** Save/load all tracked items as JSON (backup and restore)
- **Categories & Filtering:** Filter by category, status, or search by name
- **Demo Data:** Pre-populated with 5-6 realistic SMB compliance items

---

## P2 Features (NOT IN SCOPE — Future Only)

- Notification delivery (email/SMS)
- Group sharing features
- Document attachments
- Government portal connections
- Automatic renewal detection
- Billing integration

---

## Technical Architecture

**Stack:** Next.js 16 + TypeScript + Tailwind CSS v4
**Storage:** Browser localStorage (guest mode, single user, zero server dependency)
**Deployment:** Vercel (static)
**Build Time Target:** 6 hours

### Pages
| Route | Purpose |
|-------|---------|
| `/` | Dashboard — overview, stats, alerts, item list |
| `/item/[id]` | Item detail — full info, edit, history |
| `/add` | Add new item form |
| `/settings` | Business name, default alert thresholds, backup/restore |

### Data Model (localStorage)
```typescript
interface ComplianceItem {
  id: string;                    // crypto.randomUUID()
  name: string;                  // "Business License - State of NJ"
  category: 'license' | 'permit' | 'insurance' | 'certification' | 'subscription' | 'other';
  providerOrg: string;           // "NJ Division of Revenue"
  issueDate: string;             // ISO date
  expiryDate: string;             // ISO date
  renewalUrl: string;            // optional link
  cost: number;                  // optional annual cost
  notes: string;                 // free text
  status: 'active' | 'due_soon' | 'overdue' | 'expired';
  alertSnoozedUntil?: string;   // ISO date, optional
  createdAt: string;
  updatedAt: string;
}

interface Settings {
  businessName: string;
  alertThresholdDays: number;    // default 30
  criticalThresholdDays: number; // default 7
  currency: string;              // default 'USD'
}
```

---

## Design Principles

1. **Fear-driven UX** — Red = you're at risk. Green = you're safe. No ambiguity.
2. **One-glance status** — Business owner should see their compliance health in 2 seconds.
3. **Guest mode only** — No account needed, localStorage persistence, works offline.
4. **SMB-friendly language** — "Business License" not "Entity Credential Document"
5. **Mobile-first** — Business owners check this on their phone while running errands.

---

## Success Criteria

1. Can add a compliance item in under 30 seconds
2. Dashboard shows compliance health at a glance (color-coded)
3. Overdue items are impossible to miss (banner + red badges)
4. Can save/load all data as JSON backup
5. Works offline (localStorage, zero network calls)
6. Mobile responsive

---

## Market Positioning

| Feature | RenewAlert Ops | Expensive Competitors | Enterprise Platforms |
|---------|---------------|---------------------|---------------------|
| Price | $19-29/mo | $49+/mo minimum | Custom pricing |
| SMB focus | ✅ | ❌ | ❌ |
| No account needed | ✅ | ❌ | ❌ |
| Unified dashboard | ✅ | Partial | ✅ |
| Works offline | ✅ | ❌ | ❌ |

---

## Pricing

- **Free tier:** Up to 5 tracked items, basic alerts
- **Pro:** $19/mo — unlimited items, JSON backup, calendar view, snooze
- **Business:** $29/mo — everything in Pro plus group features (future)

**For this build:** Implement the Pro feature set, gate nothing behind paywall (MVP).

---

## Build Estimate: 6 hours

| Phase | Hours | Description |
|-------|-------|-------------|
| Project setup | 0.5 | Next.js 16 + Tailwind v4 + TypeScript |
| Dashboard + stats | 1.5 | Main view, status cards, alert banner |
| Item CRUD | 1.5 | Add/edit/delete forms, localStorage persistence |
| Alert system | 1.0 | Color-coded urgency, snooze, auto-status |
| Settings + backup | 0.5 | Business settings, JSON save/load |
| Polish + QA | 1.0 | Responsive, dark mode, demo data, testing |
| **Total** | **6.0** | |

---

## Hard Constraints

- Browser localStorage ONLY — no server-side persistence
- Single user / guest mode — no account creation or login
- Zero network calls — fully functional offline
- Visual alerts only — no email/SMS delivery in MVP
- Max 3 P0 features — Dashboard, Item Management, Alerts
- Build estimate: 6 hours (under 8-hour max)

---

*PRD created by BotFather — Product Owner Phase — July 28, 2026*
*Source: Problem Scout PROB-081-REVALIDATED (Score 9.5/10)*