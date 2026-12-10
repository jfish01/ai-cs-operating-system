# CS Dashboard: an AI-powered command hub for Customer Success

A Customer Success dashboard I designed and built with Claude. It pulls signals from across the CS stack into one place, ranks what needs attention each day, and helps me act on it: tasks, renewals, adoption programs, QBR decks, recovery plans and reports.

It is modeled on the system I ran for an $8M book of business and built as a template I can tailor to a new team's products, goals and tools.

> This repository is a **showcase only**. Screenshots use **sample data**. The working dashboard is not published here. A live walkthrough is available on request.

![Tabs at a glance](screenshots/tabs.png)

## What's new (December 2026)
- **My Team.** A manager view of each CSM's book: a team roll-up, a team scorecard, team escalations, 1:1 agendas for each report, team alerts on the Focus tab and a forecast by CSM.
- **My Career.** 1:1s with my manager and skip-level with suggested talking points, a performance review page, a one-click brag doc (PDF) and a learning plan tied to growth areas.
- **Buying committee mapping.** Every account shows who decides, who is engaged and who is missing, with the best way to reach each person and a coverage score.
- **Re-thread program.** When usage drops and stakeholder coverage is thin, the dashboard flags the risk and suggests a program to find and re-engage the buyer.
- **ZoomInfo.** Org charts, verified contacts and company news to fill gaps in stakeholder coverage.
- **Internal org chart and "who to contact."** Each open issue shows who to contact first inside the company and who to escalate to, with a drafted note.
- **Easier to use.** Learning mode tooltips explain every tab and metric, and the account panel has a jump bar to move between sections.

## What it does
- **Plans my day.** One ranked list of what needs me today, from email, Teams, support, billing, contracts, news and more, with duplicates merged.
- **Protects renewals.** Renewal readiness, forecast calls, risk scores, churn prediction and recovery plans.
- **Grows accounts.** Expansion signals, CSQLs to Sales and add-on launches.
- **Drives adoption.** Usage by account, location and user, plus targeted adoption programs.
- **Builds customer-facing work.** QBR decks, mutual action plans and customer views, all approved by me before they are shared.
- **Runs an AI agent.** The agent checks every source, runs set automations, drafts follow-ups and writes daily and weekly reports. Nothing goes to a customer without my approval.
- **Measures itself.** Play results, health score checks, forecast accuracy and the hours the AI saves.

## Screenshots

### New this month

| Team roll-up | Team scorecard |
|---|---|
| ![Team roll-up](screenshots/team-rollup.png) | ![Team scorecard](screenshots/team-scorecard.png) |

| Team escalations | 1:1 with a report |
|---|---|
| ![Team escalations](screenshots/team-escalations.png) | ![Team 1:1](screenshots/team-1on1.png) |

| Team alerts on Focus | Forecast by CSM |
|---|---|
| ![Team alerts](screenshots/team-alerts.png) | ![Forecast by CSM](screenshots/forecast-by-csm.png) |

| My 1:1 and suggested talking points | Brag doc (PDF) |
|---|---|
| ![1:1](screenshots/one-on-one.png) | ![Brag doc](screenshots/brag-doc.png) |

| Performance review | Learning plan |
|---|---|
| ![Performance review](screenshots/perf-review.png) | ![Learning](screenshots/learning.png) |

| Buying committee map | Coverage risk |
|---|---|
| ![Buying committee](screenshots/buying-committee.png) | ![Coverage risk](screenshots/coverage-risk.png) |

| Re-thread program | ZoomInfo contacts |
|---|---|
| ![Re-thread program](screenshots/rethread-program.png) | ![ZoomInfo](screenshots/zoominfo.png) |

| Open issues and who to contact | Internal org chart |
|---|---|
| ![Open issues](screenshots/org-issues.png) | ![Org chart](screenshots/org-chart.png) |

| Ask who to contact | Account panel with jump bar |
|---|---|
| ![Ask](screenshots/org-ask.png) | ![Account panel](screenshots/account-drawer.png) |

### Core features

| Today's Queue | Triage from every source |
|---|---|
| ![Today's Queue](screenshots/todays-queue.png) | ![Triage](screenshots/triage.png) |

| Plan ahead | Weekly manager report |
|---|---|
| ![Plan ahead](screenshots/plan-ahead.png) | ![Manager report](screenshots/manager-report.png) |

| Renewal readiness | Predicted churn risk |
|---|---|
| ![Renewal readiness](screenshots/renewals-readiness.png) | ![Predicted risk](screenshots/predicted-risk.png) |

| Recovery plans | Customer views |
|---|---|
| ![Recovery plans](screenshots/recovery-plans.png) | ![Customer views](screenshots/customer-views.png) |

| Adoption programs | Usage by location |
|---|---|
| ![Adoption programs](screenshots/adoption-programs.png) | ![Usage by location](screenshots/usage-by-location.png) |

| Generated QBR deck | AI Impact |
|---|---|
| ![QBR deck](screenshots/qbr-deck.png) | ![AI Impact](screenshots/ai-impact.png) |

| The agent: automations and autonomy | Settings |
|---|---|
| ![Agent](screenshots/agent-settings.png) | ![Settings](screenshots/settings.png) |

## How it's built
- One self-contained web page (plain JavaScript and SVG charts, no frameworks).
- Designed by me: health model, risk rules, plays, KPIs, programs and workflows. Code built with [Claude](https://claude.ai).
- An AI agent built on Claude Code. Plain code finds what changed, and Claude handles judgment calls through a library of 26 skills.
- Data sources modeled: Salesforce, Gainsight, NetSuite, Pendo, Jira, Gong, Smartsheet, Gmail, Google Calendar, Microsoft Teams, Intercom, PagerDuty, LinkedIn Sales Navigator, DocuSign, ZoomInfo, Google Alerts and Skilljar.

## About
Built by **James Fisher**: Customer Success, retention, adoption and account growth.

Want to see it live? Reach out on [LinkedIn](https://www.linkedin.com/in/james-m-fisher) for a walkthrough.

© 2026 James Fisher. All rights reserved. See [LICENSE](LICENSE).
