# CS Operating System

**Designed and built by James Fisher.** An AI-run operating system for Customer Success, built with Claude Code.

It pulls signals from across the CS stack into one place, ranks what needs attention each day, and runs an AI agent that does the follow-through: drafts, plays, reports and account prep. I approve anything that reaches a customer.

It is modeled on the system I ran for a $5M book of business, and built as a template a team can fit to its own products, goals and tools.

> **Showcase only.** The code is private and this system is still in active development. Screenshots use **sample data**. A live walkthrough is available on request.

<p align="center">
  <img src="screenshots/01-today.jpg" alt="The Today page: forecast, risk, quota and the AI checks in one view" width="100%">
</p>

## What's new (December 2026)
- **A new name.** CS Dashboard is now CS Operating System. It runs a whole CS motion, not just a view of one.
- **Simpler navigation.** Ten areas that follow the CSM's week: Today, Accounts, Revenue, Health & Adoption, Customer Voice, Automation, Team, Me, Reports and Settings.
- **Search everything.** One search box finds any page, section, account, task or action.
- **Edit in place.** Change a play, automation or setting from the page you are on, with a full change history.
- **One place for onboarding.** New customers, expansions, new locations and new users, with tasks and plans built for each.
- **Reports page.** Manager report, book review, forecast update, EBR and QBR packs, risk memos and handoff summaries in one spot.
- **A go-live kit.** A small server that signs people in with company accounts and gives each CSM only their own book.

## What it does across the customer lifecycle
- **Onboard.** Onboarding plans, implementation tracking and time to first value.
- **Adopt.** Usage by account, location and user, plus targeted adoption programs and training.
- **Protect renewals.** Renewal readiness, forecast calls, risk scores, churn signals and save plays.
- **Grow.** Expansion signals, whitespace by product, and qualified leads handed to Sales.
- **Hear the customer.** Support, NPS, advocacy and buying committee coverage for every account.
- **Run the week.** One ranked list of what needs me today, with duplicates merged across email, chat, support, billing, contracts and news.
- **Lead a team.** Team roll-up, scorecard, escalations, 1:1 agendas and a forecast by CSM.

## How the AI works
- **Code finds, Claude decides.** A plain-code sweep checks every source and works out what changed. Claude only steps in for judgment calls.
- **A library of skills.** About 30 CS skills, such as renewal prep, meeting briefs, champion change, email triage, health reviews and manager reports.
- **Rules I control.** Each automation has an on/off switch and an autonomy level, set from the Agent Setup page.
- **Guardrails first.** The agent runs with read and write access to its own files only. Nothing goes to a customer or a company system without my approval.
- **Daily and weekly output.** A morning digest, a Monday news brief per account and a Friday manager report, ready for review.
- **It measures itself.** Play results, health score checks, forecast accuracy and the hours the AI saves.

## How it's built
- **Built with Claude Code.** I set the design: health model, risk rules, plays, KPIs, programs and workflows. Claude Code wrote the code, under rules and docs I maintain in the repo.
- **One web page, no frameworks.** Plain JavaScript and SVG charts. It also runs as a Windows desktop app.
- **Tested on every build.** A health check and self test open every page after each build, plus a suite of Node tests.
- **Ready for real data.** Import a book by CSV today. Connectors are modeled for Salesforce, HubSpot, Gainsight, Pendo, Gong, Jira, Smartsheet, NetSuite, ZoomInfo, Slack, Microsoft Teams, Gmail and Google Calendar.

## Screenshots

All screenshots use sample data with Demo mode on, so customer and contact names are replaced.

### Today

| Today | Today list, ranked |
|---|---|
| ![Today](screenshots/01-today.jpg) | ![Today list](screenshots/02-today-list.jpg) |

### Accounts

| Accounts overview | All accounts |
|---|---|
| ![Accounts overview](screenshots/03-accounts.jpg) | ![All accounts](screenshots/04-accounts-list.jpg) |

| Account panel | Buying committee |
|---|---|
| ![Account panel](screenshots/05-account-panel.jpg) | ![Buying committee](screenshots/06-buying-committee.jpg) |

### Revenue

| Renewals | Forecast |
|---|---|
| ![Renewals](screenshots/07-renewals.jpg) | ![Forecast](screenshots/08-forecast.jpg) |

| Expansion |  |
|---|---|
| ![Expansion](screenshots/09-expansion.jpg) |  |

### Health and the customer voice

| Health and adoption | NPS |
|---|---|
| ![Health and adoption](screenshots/10-health-adoption.jpg) | ![NPS](screenshots/11-customer-voice.jpg) |

### Automation and the AI agent

| Automation advisor | Playbooks |
|---|---|
| ![Automation advisor](screenshots/12-automation-advisor.jpg) | ![Playbooks](screenshots/13-playbooks.jpg) |

| Action center | Agent setup |
|---|---|
| ![Action center](screenshots/14-action-center.jpg) | ![Agent setup](screenshots/15-agent-setup.jpg) |

### Reports and search

| Reports | Search everything |
|---|---|
| ![Reports](screenshots/16-reports.jpg) | ![Search](screenshots/17-search.jpg) |

## About
Built by **James Fisher**: Customer Success, retention, adoption and account growth.

**Want to see it live?** Reach out on [LinkedIn](https://www.linkedin.com/in/james-m-fisher) for a walkthrough of the working system.

© 2026 James Fisher. All rights reserved. See [LICENSE](LICENSE).
