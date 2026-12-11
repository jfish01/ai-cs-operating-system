# CS Dashboard: an AI-powered command hub for Customer Success

A Customer Success dashboard I designed and built with Claude. It pulls signals from across the CS stack into one place, ranks what needs attention each day, and helps me act on it: tasks, renewals, adoption programs, QBR decks, recovery plans and reports.

It is modeled on the system I ran for an $8M book of business and built as a template I can tailor to a new team's products, goals and tools.

> This repository is a **showcase only**. Screenshots use **sample data**. The working dashboard is not published here. A live walkthrough is available on request.

<p align="center">
  <img src="screenshots/01-focus-today.png" alt="The Focus page: today's meetings, replies, commitments and KPIs in one view" width="100%">
</p>

## What's new (December 2026)
- **A Windows desktop app.** The dashboard now runs in its own window, with a taskbar icon and Start menu shortcut. See [Desktop app](#desktop-app) below.
- **A cleaner, more modern look.** A frosted glass header and tab bar, a light page, soft white cards and pill-shaped controls. Less visual noise, same data.
- **View modes.** Full, Focus and Demo. Focus mode shows only the main cards. Demo mode replaces names and hides personal pages so the dashboard is safe to present. Each mode can be edited page by page.
- **My Team.** A manager view of each CSM's book: a team roll-up, a team scorecard, team escalations, 1:1 agendas for each report and a forecast by CSM.
- **My Career.** 1:1s with my manager and skip-level with suggested talking points, a performance review page, a one-click brag doc (PDF) and a learning plan tied to growth areas.
- **Buying committee mapping.** Every account shows who decides, who is engaged and who is missing, with the best way to reach each person and a coverage score.
- **Book review.** A one-page summary of the whole book for a manager review: forecast, renewals, top risks, growth, wins and where I need help.

## What it does
- **Plans my day.** One ranked list of what needs me today, from email, Teams, support, billing, contracts, news and more, with duplicates merged.
- **Protects renewals.** Renewal readiness, forecast calls, risk scores, churn prediction and recovery plans.
- **Grows accounts.** Expansion signals, CSQLs to Sales and add-on launches.
- **Drives adoption.** Usage by account, location and user, plus targeted adoption programs.
- **Builds customer-facing work.** QBR decks, mutual action plans and customer views, all approved by me before they are shared.
- **Runs an AI agent.** The agent checks every source, runs set automations, drafts follow-ups and writes daily and weekly reports. Nothing goes to a customer without my approval.
- **Measures itself.** Play results, health score checks, forecast accuracy and the hours the AI saves.

## Desktop app
The dashboard also runs as a Windows desktop app (built with Electron), so it lives in its own window instead of a browser tab.

- **Its own window and icon.** A taskbar icon and a Start menu and desktop shortcut, like any other app.
- **Always the latest build.** The app shows the dashboard file from the project folder. After a rebuild, press F5 to see the changes. No new app build is needed.
- **One-click agent runs.** Buttons such as **Run Sweep** and the health check start the agent's scripts on the PC directly.
- **Web links open in my browser.** Gmail drafts and calendar links open in the default browser, where I am already signed in.
- **Works offline.** Everything runs from local files. The browser version still works too: double-click the dashboard file.

## Screenshots

### Daily work

| Tasks | Account panel |
|---|---|
| ![Tasks](screenshots/02-tasks.png) | ![Account panel](screenshots/03-account-drawer.png) |

| Accounts overview | Buying committee |
|---|---|
| ![Accounts](screenshots/04-accounts.png) | ![Buying committee](screenshots/05-buying-committee.png) |

### Revenue

| Renewals | Forecast |
|---|---|
| ![Renewals](screenshots/06-renewals.png) | ![Forecast](screenshots/07-forecast.png) |

| My KPIs | Book review |
|---|---|
| ![My KPIs](screenshots/08-my-kpis.png) | ![Book review](screenshots/09-book-review.png) |

### Adoption, playbooks and voice of the customer

| Usage | Onboarding |
|---|---|
| ![Usage](screenshots/10-usage.png) | ![Onboarding](screenshots/11-onboarding.png) |

| Playbook action center | Renewal and save plays |
|---|---|
| ![Action center](screenshots/12-playbook-action-center.png) | ![Renewal and save](screenshots/13-renewal-save.png) |

| Support | Data sources and freshness |
|---|---|
| ![Support](screenshots/14-support.png) | ![Data sources](screenshots/20-data-sources.png) |

### Team, career and the agent

| Team overview | Team performance |
|---|---|
| ![Team overview](screenshots/15-team-overview.png) | ![Team performance](screenshots/16-team-performance.png) |

| Performance review | Brag doc (PDF) |
|---|---|
| ![Performance review](screenshots/17-performance-review.png) | ![Brag doc](screenshots/18-brag-doc.png) |

| AI impact | |
|---|---|
| ![AI impact](screenshots/19-ai-impact.png) | |

## How it's built
- One self-contained web page (plain JavaScript and SVG charts, no frameworks), plus a Windows desktop app that wraps it.
- Designed by me: health model, risk rules, plays, KPIs, programs and workflows. Code built with [Claude](https://claude.ai).
- An AI agent built on Claude Code. Plain code finds what changed, and Claude handles judgment calls through a library of skills.
- A built-in health check and smoke test open every page after each build.
- Data sources modeled: Salesforce, Gainsight, NetSuite, Pendo, Jira, Gong, Smartsheet, Gmail, Google Calendar, Microsoft Teams, Intercom, PagerDuty, LinkedIn Sales Navigator, DocuSign, ZoomInfo, Google Alerts and Skilljar.

## About
Built by **James Fisher**: Customer Success, retention, adoption and account growth.

Want to see it live? Reach out on [LinkedIn](https://www.linkedin.com/in/james-m-fisher) for a walkthrough.

© 2026 James Fisher. All rights reserved. See [LICENSE](LICENSE).
