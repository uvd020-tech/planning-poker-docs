---
title: Release notes – Planning poker+ for Jira
description: "What changed in each version of Planning poker+ for Jira, newest first: new features, fixes, security and maintenance updates."
---

# Release notes

[← Documentation home](index.md) · [Support](support.md)

What changed in each version of the app, newest first. Version numbers are the
same as on the
[Atlassian Marketplace](https://marketplace.atlassian.com/apps/36487747).

---

## December 12, 2026 – New name: Planning poker+

**Version:** 6.2.0 – 6.4.0

| Area | Features and fixes |
| --- | --- |
| Name | The app is now called Planning poker+ in Jira and Planning poker+ for Jira on the Marketplace. The Apps menu, the project tab, emails and new game names use the new name. |
| Games screen | The **Games** title is no longer shown twice. |

---

## December 1, 2026 – Personal data reporting

**Version:** 6.0.0

| Area | Features and fixes |
| --- | --- |
| Privacy | Once a week the app reports to Atlassian which user accounts it keeps data about. When an account is closed, the app removes that person from games; their votes stay in the results as “Former user”. When someone changes their profile, their name in games is updated. |
| Privacy | Error messages returned by Jira are no longer written to the app logs. |
| Permissions | This version asks for one new permission: reporting personal data. |

---

## November 26, 2026 – Security and maintenance

**Version:** 5.2.0 – 5.3.0

| Area | Features and fixes |
| --- | --- |
| Async games | Security improvements. |
| Maintenance | Updated third-party libraries with known vulnerabilities. |

---

## November 25, 2026 – Emails for async games

**Version:** 5.0.0 – 5.1.0

| Area | Features and fixes |
| --- | --- |
| Emails | An invitation when estimators are added, a reminder a day before the deadline to anyone who has not voted on every work item, and a “voting closed” email to the facilitator. See [Emails](game-flow.md#emails). |
| Email content | Each email shows a work item from the game, such as the next one you have not voted on. |
| Permissions | This version asks for one new permission: sending Jira notifications. |

---

## November 24, 2026 – Async games and the “Votes cast” column

**Version:** 4.5.0 – 4.8.0

| Area | Features and fixes |
| --- | --- |
| Async games | A new game mode for teams that can't meet: estimators vote on every work item in their own time before a deadline, and votes stay hidden until the review. Part of the paid plan. See [Async games](game-flow.md#async-games). |
| CSV export | The **Cards** column is now **Votes cast** and shows who voted what. Votes that have not been revealed stay hidden. |
| New game | The estimation field is **Original estimate** by default. |
| Edit game | The card deck and the estimation field can be changed after estimates have been saved. The app asks for confirmation; saved estimates stay as they are. |
| Privacy | Work item summaries are shown only to people who can see those work items in Jira. |
| Fixes | Saving an edited game no longer shows an error. |

---

## October 21, 2026 – New app icon

**Version:** 4.3.0 – 4.4.0

| Area | Features and fixes |
| --- | --- |
| Design | A new app icon. |

---

## October 13, 2026 – Billing through Atlassian

**Version:** 4.2.0

| Area | Features and fixes |
| --- | --- |
| Licensing | The app is now paid via Atlassian and free for up to 10 users. |
| CSV export | Values that start with `=`, `+`, `-` or `@` are exported as text, so a spreadsheet does not run them as formulas. |

---

## September 2, 2026 – Maintenance

**Version:** 3.2.0

| Area | Features and fixes |
| --- | --- |
| Maintenance | Updated the Atlassian Forge libraries and third-party libraries with security fixes. |

---

## August 5, 2026 – First public release

**Version:** 3.1.0

| Area | Features and fixes |
| --- | --- |
| Voting | Secret votes revealed all at once, optional notes, the ∞ and ☕ cards, a round timer and re-voting. |
| Estimates | Saved to the Story Points field or the original estimate. Fibonacci, Modified Fibonacci, T-shirt, time and custom card decks. |
| Backlog | Pick work items by space, type and status, search by name or key, or use JQL. |
| Roles and access | Facilitator, estimators and spectators; private games. |
| Games | Search and filters, cloning a game, copying its link, reports and CSV export. |
| Suggest estimate | Proposes a value from similar work items that already have story points. |
| Hosting | Runs on Atlassian infrastructure; no data is sent to external servers. |

---

[← Documentation home](index.md)
