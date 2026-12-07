**English** · [Español](README.es.md)

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# No. 04 · Librín

**Status:** ◌ To be documented · **Pillar:** User experience · **Version:** 1.0 · **Data cut-off:** 13 November 2026 (code review); tracking dashboard as of 9 October 2026

**Data cut-off: 7 December 2026 (team statistics sheet)**

> Librín brings together, in a single chat, free conversation and procedures guided with buttons, to resolve the library's queries and requests from one single place.

**Full technical sheet:** [Google Docs](https://docs.google.com/document/d/10f7DAwfGbnIZg0RLPc6vW-mZJm-iae2ym1nHu7Gylws/preview) · **Interactive replica:** [open](https://biblionova283-boop.github.io/user-experience/librin/demo/?lang=en)

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 1. Identification of the initiative

| Field | Information |
| --- | --- |
| Name | Librín: conversational assistant of the digital library. |
| Institution and unit | Higher-education institution - Library Area. |
| Pillar in BiblioNova | User experience. |
| Status | To be documented in the tracking dashboard. Code and documentation reviewed; no recorded tests and no published link. |
| Audience | Students, teaching staff, alumni and external users of the digital library. |
| Team | Libraries Team. |
| Contact | biblionova283@gmail.com |

## 2. Problem and opportunity

The most frequent queries of a digital library (how to log in, how to book a space, how to request or renew a loan, whom to turn to when something fails) are usually resolved at the desk or by phone, and depend on someone being available.

The opportunity is to handle them at any hour from a chat that is also connected to the library's system. With the connection to Koha, the assistant will be able to renew loans, search for a physical book and give library information from within the conversation.

The formal motivation of the project is not documented; it appears in section 9.

## 3. Solution and innovation

Librín is the mascot and virtual assistant of the digital library: a book with a friendly face that lives as a floating bubble on the site and opens a chat window. It converses freely about the library and guides procedures with buttons.

**What sets it apart**

- **Two modes in one:** free conversation and guided flows with buttons for access, space booking, loans, support, databases and booking renewal.
- **Connected to the library's system:** with Koha it will be able to renew, search for a physical book and provide precise information, not just general answers.
- **Carefully crafted personality:** friendly, approachable and brief tone, defined in its system instruction.
- **Built-in service rules:** four types of space, 45-minute bookings and a single active booking per document.

**In one sentence:** Librín brings together, in a single chat, free conversation and procedures guided with buttons, to resolve the library's queries and requests from one single place.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 4. Operation and technology support

The person opens the bubble, types or chooses a button, and the assistant answers or starts the procedure. Operations run on a server with six service routes; three flows external to the repository resolve part of them.

| Route | Function | Status |
| --- | --- | --- |
| /api/chat | Free conversation about the library. | Declared in the code. |
| /api/verify | Verify the person and guide access. | Declared in the code. |
| /api/book | Book spaces. | Declared in the code. |
| /api/renew | Renew a booking. | Declared in the code. |
| /api/loan | Request a loan. | Declared in the code. |
| /api/support | Channel support requests. | Declared in the code. |

| Component | Detail |
| --- | --- |
| Interface | Website with floating bubble and chat window. |
| Server | Six service routes, reviewed in the code on 13 November 2026. |
| External flows | Three, named in the README; the systems they connect are yet to be specified. |
| Planned integration | Koha, to renew, search for physical books and give information. |

## 5. Results and available figures

| Data point | Value | Date and source | How to read it |
| --- | --- | --- | --- |
| Service routes | 6 | 13 November 2026. Code and README. | Declared, not tested in operation. |
| External flows named | 3 | 13 November 2026. README. | Dependencies outside the repository. |
| Recorded tests | 0 | 13 November 2026. | No executed tests were found. |
| Status in the dashboard | To be documented | 9 October 2026. Tracking dashboard. | No published link. |
| Status in the statistics sheet | In development | 7 December 2026. Reported in the team statistics sheet. | The sheet has no usage figures for Librín. |
| Users reached and requests | No figures | 7 December 2026. Team statistics sheet; no period reported. | No data to show. |

Librín does not yet have usage figures: no conversations, procedures or satisfaction have been measured. This sheet does not assume them.

## 6. Impact on students, teaching staff and management

| Group | Expected impact | Evidence to date |
| --- | --- | --- |
| Students | Resolve at any hour how to log in, book and renew, without waiting for a person. | No measurement; description of functions. |
| Teaching staff | Consult services and databases from a single channel. | No measurement; description of functions. |
| Management | Offload repetitive queries from the service desk and concentrate procedures in one channel. | No measurement. |

The impacts are design expectations. They will be confirmed when the assistant is operating and usage records exist.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 7. Implementation, difficulties and continuity

| Milestone | Date | Status |
| --- | --- | --- |
| Entry of the assistant in the tracking dashboard | 9 October 2026 | To be documented. |
| Review of the code and the README | 13 November 2026 | Done. |
| Demonstration with fictitious data for blind review | December 2026 | Published. |

**Difficulties**

- Operations depend on flows outside the repository.
- There are no recorded executed tests.
- There is no record of a public deployment or of who sustains it.

**Continuity**

- **Next steps:** document scope, functions and audience; confirm deployment, authentication and CORS; identify the three external flows and their owners; connect with Koha; test with fictitious data and define usage and resolution indicators.
- **Sustainability:** define who hosts, updates and operates the assistant.
- **Expansion:** add routes and services once the existing ones have been tested.
- **Replication:** the interface can be reused in other library portals.

## 8. Evidence for the application

| Code | Evidence | What it supports | Access |
| --- | --- | --- | --- |
| E01 | Assistant README and code, reviewed on 13 November 2026. | Functions, routes and rules. | Internal. |
| E02 | Tracking dashboard record, 9 October 2026. | "To be documented" status. | Internal. |
| E03 | Demonstration with fictitious data. | Appearance and chat flows. | Public. |

## 9. Data pending validation

- Sheet code, start date and persons responsible.
- Formal motivation and baseline of service before the assistant.
- Approved scope, functions and audience.
- Detail of the Koha integration: which operations, with what permissions and since when.
- Identification of the three external flows, their owners and their status.
- Public deployment, authentication and who sustains the service.
- End-to-end tests with fictitious data.
- Usage indicators: conversations, procedures completed, queries resolved without human intervention and satisfaction.
- Budget, costs and team dedication.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 10. Innovation narrative for WURI

A digital library is open at all hours, but its service usually depends on staff schedules. Librín proposes an assistant that converses warmly and, by connecting to the library's system, resolves real requests: renewing, booking, searching for a physical book.

The innovation lies in joining two things that almost always come apart: free conversation and procedures guided with buttons, with built-in service rules and a mascot that makes the first contact friendly.

Today it is an initiative in documentation: the code exists and was reviewed, but there are still no tests or usage figures. The sheet presents it as such, as a design promise with a clear path to validation.

---

Everything above comes from the current technical sheet; items marked pending are not verified.
