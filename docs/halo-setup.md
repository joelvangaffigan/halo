# Blue Ridge Technology HaloPSA setup (reference)

Read-only snapshot taken 2026-12-17 via the Dradis Halo connector. Internal only.

## Teams
| id | Team | Department |
|---|---|---|
| 1 | 1st Line Support | Service Desk |
| 3 | 2nd Line Support | Service Desk |
| 13 | Triage | Service Desk |
| 7 | Projects | Projects |
| 9 | Operations | Projects |
| 14 | Communications Team | Projects |
| 2 | Sales | Sales and Marketing |
| 12 | Leads | Sales and Marketing |

## Ticket types relevant to on/offboarding
| id | Name | Use |
|---|---|---|
| 38 | New Client Onboarding | projects |
| 5 | Project | projects |
| 20 | Project Task | projects |
| 30 | Cloned Project Task | projects |
| 39 | Project Ticket | tickets |
| 44 | Communications Request (VoIP onboarding uses this) | tickets |
| 45 | Communications Project | tickets |
| 29 | New User Request | tickets |
| 16 | User Offboarding Request | tickets |
| 3 | Service Request | tickets |

No "Client Offboarding" ticket type exists yet.

## Statuses worth knowing
New (1), Scoped (28), Working Issue Now (2), Scheduling Required (33), Waiting on 3rd Party (34),
Update Required (21), Please Review (35), Pending Closure (36), Completed (20), Closed (9),
Automation in Progress (37), Automation Complete (38).

## How client onboarding is done today
Three patterns are in use:

1. **Full "Section" project (Nov 2025 to Jan 2026).** Parent ticket "<Client> - Onboarding Project"
   (type 38, team Projects) with children all created within seconds of each other, so they came
   from a template or a clone:
   - Admin Section 01 Information Gathering, 02 Payments & Accounting, 03 IT Takeover,
     04 Quickbooks / Halo Configuration, 05 Hudu Documentation, 06 Ninja RMM,
     07 Prep Tickets for Techs, 08 Admin List Updates, 09 Client Communication,
     10 Post-Onboarding Tasks, 11 Governance Projects
   - Tech Section 01 Transition Planning, 02 Create Client in RMM/PSA/EDR, 03 Email Security - M365,
     04 Location/Network Setup, 05 Workstation (clone per device), 06 Server (clone per server),
     07 User Setup (clone per user), 08 Post Onboarding - Enable services,
     09 Hardware & Asset Review, 10 Hudu Documentation & Policies, 12 Finalization / Post-Implementation
     (no Tech Section 11 seen)
   - Examples: parents 15979 and 17668.
2. **Short checklist set (Nov 2026).** Parent "Blue Ridge Technology - Onboarding Project" (36376)
   with 4 children: Admin Checklist, Site / Device Checklist, Tech Checklist, SaaS Customer Onboarding.
   Children are type Incident or Service Request, not type 38.
3. **VoIP onboarding (Communications Team, type 44).** 10 ordered steps with blocking rules
   (contacts first, E911 before outbound calling, testing and go-live last), written into the ticket details.

The newest onboarding (WCMSF, Nov 2026) has only "Admin Section 01" created by hand, so the
template is not being applied consistently.

## What the connector cannot see
Ticket templates, to-do lists on tickets, workflows, ticket rules and integration settings are not
exposed by the read connector. Those need a screenshot/export from Halo admin or an API key with
admin read scope.
