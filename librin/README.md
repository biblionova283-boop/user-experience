**English** · [Español](README.es.md)

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# No. 04 · Librín

**Registered state:** ○ To document · **Pillar:** User experience

> Conversational assistant for the digital library's services, with a web interface and a server.

**Interactive replica:** [open the demo](https://biblionova283-boop.github.io/user-experience/librin/demo/?lang=en&v=2) — a demonstration chat with sample answers (no server, no real data), built from what the documentation and the planning board record; it lists what is left before launch, with a guide and an ES/EN switch.

## For whom

Students, teachers, alumni and external users of the digital library (the profiles the assistant distinguishes when guiding access).

## Why it was created (per the registry)

According to its routes, to let people verify, book, renew and request loans or support from a chat. The formal motivation is not documented.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## How it looks and behaves

- **Mascot:** Librín is a book with a friendly face (orange spine, blue cover, classification label); it lives as a floating bubble with a greeting and opens a blue chat window with a green status dot.
- **Personality** (per its system prompt): friendly, enthusiastic, patient and helpful; warm, close tone, moderate emojis, short answers.
- **Two modes:** free conversation about the library and guided flows with buttons: access to the digital library, space booking, loan, support, databases and booking renewal.
- **Rules present in the code:** four kinds of space (individual, double, group, interactive room), 45-minute bookings and one active booking per ID.
- **Replica:** the demo reproduces that look and those flows with sample answers and a fictitious catalogue that is queried according to what the person asks (books, free spaces); there is no server and no real data.

## Library tracking panel (cut-off 9 October 2026)

Measures reported by the library team in its tracking panel. They are team-reported figures, not verified here.

State: **to document**, no published link.

## Figures read

- **6** service routes
- **3** external flows named
- **0** tests recorded (not found or not tested)

- 6 declared service routes: /api/chat, /api/verify, /api/book, /api/renew, /api/loan, /api/support.
- The README names 3 external flows for those 6 routes; 3 declared dependencies; code reviewed on 13 November 2026.
- No tests are recorded as run.

## Documentation route

| Step | State | Detail |
| --- | --- | --- |
| 1 · The before | ◌ No baseline | To document: Scope, functions and audience |
| 2 · What exists today | ● Seen | README read; code reviewed on 13 Nov 2026 |
| 3 · The after | ◌ To validate | No before/after comparison |
| 4 · The evidence | ● Seen | Access: open |

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## How it was built (technical)

Only what the sources record; nothing is inferred.

- ● A public code repository, read without signing in on 3 Dec 2026: an HTML interface plus a Node.js/Express server.
- ● Per its README, the server calls the Groq API with the model llama-3.3-70b-versatile; the key is read from an environment variable. Earlier documentation described another provider and does not match the current server.
- ● Declared dependencies: express, cors and dotenv.
- ● Six POST routes: /api/chat, /api/verificar, /api/reserva, /api/renovar, /api/prestamo and /api/soporte.
- ● Library operations depend on n8n flows kept outside the repository (local webhook on port 5678); the README names 3 flow routes for the 6 server routes.
- ● The repository also holds a PHP connector and files from other proposals.
- ● The README states that the instructions were not run during centralisation and that provider and model availability was not tested. No code was downloaded or run in this review.

**Not documented yet, to confirm with the owner:**

- ◌ The n8n flows and their permissions
- ◌ Whether it is deployed, and which implementation is kept (Express or the PHP connector)
- ◌ Authentication, file exposure and CORS before any deployment

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## What was seen, what is declared and what is missing

**● Seen**

- README read; code reviewed on 13 Nov 2026

**◐ Declared**

- Operations depend on flows outside the repository

**◌ To validate**

- Deployment, authentication and CORS; test with fictitious data

---

A service, a link or a form existing is not taken as proof of results. Counts describe what was read, not impact.
