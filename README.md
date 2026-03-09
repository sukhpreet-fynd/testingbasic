# Trinity Frontend – Post-Deployment Testing Strategy

Trinity is the frontend of the Copilot platform. This document defines **what to test** and **how** after any platform deployment so you can run focused sanity checks quickly.

---

## 1. Testing Tiers (When to Run What)


| Tier           | When                      | Scope                                 | Duration    |
| ---------------- | --------------------------- | --------------------------------------- | ------------- |
| **Smoke**      | Right after deploy        | App loads, auth works, one happy path | ~5–10 min  |
| **Sanity**     | Before sign-off / release | Critical flows + main sections        | ~30–45 min |
| **Regression** | Major releases / weekly   | Full feature set + edge cases         | 1–2+ hours |

After a **platform deployment**, run at least **Smoke**; prefer **Sanity** before marking the release good.

---

## 2. What to Test – By Area

### 2.1 Application Bootstrap & Shell

- [ ] App loads without white screen or JS errors (check console).
- [ ] Correct environment (e.g. SIT/UAT/Prod) – verify API base URL / domain if visible.
- [ ] ConsoleBar (sidebar + top bar) renders when logged in (desktop).
- [ ] Mobile: SidePanel shows instead of ConsoleBar where expected.
- [ ] Navigation: Dashboard, Insights, and "Create AI Agent" are reachable from shell.
- [ ] Profile menu opens; "Manage Account" and "Documentation" work (or redirect correctly).

**Why:** Confirms bundle, env, and layout work after deploy.

---

### 2.2 Authentication & Guards

- [ ] **Logged out:** Visiting `/accounts/:orgId/dashboard` (or any protected path) redirects to `/auth/login`.
- [ ] **Login:** Valid credentials → redirect to `/choose-company` (or intended post-login path).
- [ ] **Logged in on auth:** Visiting `/auth/login` redirects away (e.g. to choose-company).
- [ ] **Session:** Refresh on a protected page keeps you logged in (no unnecessary redirect to login).
- [ ] **Accept invite:** `/accept-invite` with valid token loads and completes flow (or shows expected UI).
- [ ] **Try for free:** `/try-for-free` and `/try-for-free/:type` load without requiring full org context.

**Why:** Auth and route guards (AuthGuard, OrganizationGuard, RoleGuard) protect all main routes; broken guard = broken platform.

---

### 2.3 Organization & Onboarding

- [ ] **Choose org:** `/choose-company` lists organizations; selecting one enters the account context.
- [ ] **Setup org:** `/setup-company` loads for new/partial orgs (when applicable).
- [ ] **Account settings:** `/accounts/:orgId/account/*` (e.g. teams, pricing) loads and main tabs work.
- [ ] **Dashboard:** `/accounts/:orgId/dashboard` loads without error and shows org-specific content (e.g. copilot list, plan).
- [ ] **Insights:** `/accounts/:orgId/insights` loads.

**Why:** OrganizationGuard and RoleGuard gate everything under `/accounts/:orgId`; org context must be correct.

---

### 2.4 Copilot (AI Agent) Lifecycle

- [ ] **Create:** "Create AI Agent" from shell or `/accounts/:orgId/create-ai-agent` opens creation flow.
- [ ] **Create flow:** Can move through steps (e.g. name, type); no hard crash; next/back works.
- [ ] **List:** After create (or with existing copilot), dashboard or choose-app shows copilots.
- [ ] **Open copilot:** Clicking a copilot opens `/accounts/:orgId/cp/:agentId/...` (e.g. overview).
- [ ] **Sub-sections** (under `cp/:agentId`) load without 404 or blank page:
  - [ ] Setup Guide
  - [ ] Overview
  - [ ] Insights (agent-insights)
  - [ ] Configuration (settings)
  - [ ] Inbox
  - [ ] Data Sources
  - [ ] Deploy
  - [ ] Actions
  - [ ] Integrations
- [ ] **Role-based:** With a Support Agent–only user, only allowed sections (e.g. Dashboard, Insights, Inbox) are accessible; others redirect as per RoleGuard.

**Why:** Copilot management is the core product; broken routes or role checks block daily use.

---

### 2.5 Inbox & Conversations

- [ ] **Inbox:** `/accounts/:orgId/cp/:agentId/inbox` loads; conversation list or empty state appears.
- [ ] **Conversations:** Opening a conversation shows messages or placeholder; no crash.
- [ ] **Standalone inbox:** If used, `/inbox/:accountId/:copilotAppId/:conversationId?` works with auth.
- [ ] **Standalone conversations:** `/conversations/:accountId/:copilotAppId/:conversationId?` works.

**Why:** Inbox is a primary surface; standalone routes use different layout (no ConsoleBar).

---

### 2.6 Data Sources & Deploy

- [ ] **Data sources:** `/accounts/:orgId/cp/:agentId/datasources` loads; list or empty state; add/open flow doesn't crash.
- [ ] **Deploy:** `/accounts/:orgId/cp/:agentId/deploy` loads; surfaces/channels or instructions visible.
- [ ] **Integrations:** `/accounts/:orgId/cp/:agentId/integrations` loads; list/create/edit doesn't crash.
- [ ] **Actions:** `/accounts/:orgId/cp/:agentId/actions` loads.

**Why:** Data and deploy are critical for a working copilot; failures here are high-impact.

---

### 2.7 Standalone & Surfaces

- [ ] **WhatsApp surface:** `/surfaces/:accountId/:copilotAppId/whatsapp` loads (with auth).
- [ ] **Templates:** `/templates/:accountId/:copilotAppId` and `/templates/:accountId/:copilotAppId/create` load.

**Why:** Standalone routes use different route set and layout; often used in embeds or separate tabs.

---

### 2.8 Settings, Billing & Profile

- [ ] **Account/Teams:** Manage Account → teams page loads; invite/member actions don't crash.
- [ ] **Pricing/Billing:** Upgrade/Pricing link (when Stripe) goes to `/accounts/:orgId/account/pricing` and page loads.
- [ ] **Profile:** Profile menu → profile/settings (if present) loads.
- [ ] **Documentation:** Documentation link opens correct external URL (e.g. DOZER_MAIN_DOMAIN).
- [ ] **Book a Demo:** "Book a Demo" opens correct link in new tab.

**Why:** Account and billing are sensitive; wrong redirects or broken pages block upgrades and support.

---

### 2.9 Third-Party & Integrations

- [ ] **GTM:** No script errors from GTM (or GTM absent in dev as per env).
- [ ] **Sentry:** Errors (if any) are captured; no Sentry-induced crash.
- [ ] **Freshchat / Customer bot:** Widget loads (or degrades gracefully); "Get Help" doesn't break the app.
- [ ] **Upgrade dialog:** When at copilot limit, "Create AI Agent" shows upgrade dialog instead of create flow.

**Why:** Post-deploy issues often come from env or third-party script changes.

---

## 3. Suggested Sanity Test Flow (Single Pass)

Run once with **one test user** (admin/owner) and **one copilot**:

1. **Smoke (5 min)**

   - Open app URL → login → choose org → land on dashboard.
   - Open one copilot → Overview → Inbox.
   - No console errors.
2. **Auth & guards (5 min)**

   - Logout → hit protected URL → confirm redirect to login.
   - Login again → confirm redirect to choose-company/dashboard.
   - Accept-invite and try-for-free if in scope.
3. **Copilot sections (10 min)**

   - For one copilot: open Setup Guide, Overview, Insights, Configuration, Inbox, Data Sources, Deploy, Actions, Integrations.
   - Each tab loads; no 404, no blank page.
4. **Create & settings (5 min)**

   - Start "Create AI Agent" (complete or cancel).
   - Open Manage Account → Teams; open Pricing if applicable.
   - Open Documentation and Book a Demo links.
5. **Standalone (5 min)**

   - If you use standalone: open Inbox and Conversations URLs in new tab; confirm they load with same user.
6. **Mobile (5 min)**

   - Repeat smoke on one mobile viewport (or real device): login → dashboard → one copilot → Inbox.
   - Confirm SidePanel and layout behave.

Total: **~35 minutes** for a full sanity pass.

---

## 4. Automated Tests (Existing & Gaps)

- **Current:** Jest + React Testing Library; tests under `src/__test__/` for components, Auth, Webhook, Teams, Profile, Apps, utils, etc.
- **Commands:**
  - `npm run test` – full run
  - `npm run test:watch` – watch mode

**Recommendation:**

- Run `npm run test` in CI on every deployment (or at least on main).
- Add E2E (e.g. Playwright/Cypress) for the sanity flow above if not already present; focus on: login → choose org → dashboard → open copilot → Inbox.

---

## 5. Environment & Deployment Checklist

Before marking a deployment good:

- [ ] Build: `npm run build` succeeds.
- [ ] Unit tests: `npm run test` passes.
- [ ] Env: `environment.js` (or env vars) point to correct API/platform for the deployed environment.
- [ ] Feature flags / plan limits: Behaviour (e.g. upgrade dialog, role-based tabs) matches expected plan.
- [ ] Backend: Key platform APIs (auth, org, copilot, inbox) are up and returning expected responses (check network tab or health endpoint).

---

## 6. Quick Reference – Critical Paths


| Path                                                       | Purpose                  |
| ------------------------------------------------------------ | -------------------------- |
| `/auth/login`                                              | Login                    |
| `/choose-company`                                          | Org selection            |
| `/accounts/:orgId/dashboard`                               | Main dashboard           |
| `/accounts/:orgId/create-ai-agent`                         | Create copilot           |
| `/accounts/:orgId/cp/:agentId/overview`                    | Copilot overview         |
| `/accounts/:orgId/cp/:agentId/inbox`                       | Inbox                    |
| `/accounts/:orgId/cp/:agentId/datasources`                 | Data sources             |
| `/accounts/:orgId/cp/:agentId/deploy`                      | Deploy                   |
| `/accounts/:orgId/account/teams`                           | Teams                    |
| `/accounts/:orgId/account/pricing`                         | Pricing (Stripe)         |
| `/inbox/:accountId/:copilotAppId/:conversationId?`         | Standalone inbox         |
| `/conversations/:accountId/:copilotAppId/:conversationId?` | Standalone conversations |

Use this list for smoke/sanity and for writing E2E tests.

---

## 7. Summary

- **After every platform deployment:** Run **Smoke** (app load, login, dashboard, one copilot + Inbox).
- **Before release sign-off:** Run full **Sanity** using Section 2 checklist and Section 3 flow.
- **Automate:** Keep Jest for unit/component tests; add E2E for the critical paths above.
- **Focus areas:** Auth/guards, org context, copilot sections (especially Inbox, Data Sources, Deploy), standalone routes, and account/billing links.

This keeps Trinity frontend coverage aligned with platform deployments and catches integration and routing issues quickly.
