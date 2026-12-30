# Salon appointment system
**04 / Product engineering · full-stack prototype**

An appointment-booking concept for a service business, connecting a client-facing reservation journey with a scheduling and administration experience. The project explores how a visually distinctive brand can remain consistent across the customer experience and a more utilitarian operational interface.

![Anonymized illustrative reconstruction of the customer booking interface, showing a calendar, available time slots and appointment summary](assets/booking-preview.svg)

*Visual 01 — Anonymized illustrative reconstruction, not an original screenshot. Generic branding, dates, fees and service descriptions are fictional; no booking or payment takes place.*

![Anonymized illustrative reconstruction of a management dashboard with appointment overview, appointment statuses and a selected booking](assets/management-preview.svg)

*Visual 02 — Anonymized illustrative reconstruction, not an original screenshot. All appointment labels, statuses, metrics and records are synthetic. Counts are not measured project results.*

### 01 / Product challenge

Booking should be simple for customers while giving staff a clear view of available time, appointments and operational changes. A salon website is simultaneously a public-facing brand experience and an entry point to a transactional workflow. The prototype separates these two responsibilities: visitors explore services and start a reservation, while staff navigate a management dashboard.

### 02 / Customer journey and interaction design

The source prototype contains a dedicated booking page, a calendar component and a booking form. The calendar exposes the month, date selection and available time slots, with disabled dates and loading states. The booking state tracks a selected date, time and service; the form includes a reservation summary, optional notes, a deposit summary and submission handling. The page also includes a confirmation-state concept.

The public illustration uses a three-stage sequence to explain the interaction, with a persistent summary beside the booking options. This is a communication aid, not a claim that the original uses an identical wizard or exact layout.

| Design decision | Why it matters |
| --- | --- |
| Date and time selection kept separate | An available day is not necessarily an available time; separating the two reduces ambiguity before the form is submitted. |
| Visually distinct selected and unavailable states | Helps users distinguish a choice from a disabled option, rather than relying on a text label alone. |
| Summary beside the scheduling interface | Makes the service, slot and illustrative deposit visible when making a commitment. |
| Loading, error and confirmation states | A booking is a stateful transaction; the interface needs feedback, especially around asynchronous availability and submission. |
| Responsive composition | The source includes responsive calendar grids, a larger-screen two-column booking area and a sticky summary; a narrower layout needs a simpler vertical reading order. |

### 03 / Staff experience

The dashboard source includes a collapsible navigation concept, an appointment overview, calendar and client views, booking status actions, and loading/error states. A separate administration interface makes these recurring staff tasks easier to find than in the public marketing pages.

The reconstruction visualizes a day agenda, operational indicators and a selected appointment record. It provides an example of how visual emphasis could shift from a customer-friendly editorial layout to an efficient information hierarchy. The sample figures and identities are fictional and do not represent actual salon activity.

### 04 / Information architecture

```mermaid
flowchart TD
  A[Visitor] --> B[Public website]
  B --> C[Services and gallery]
  B --> D[Booking page]
  D --> E[Choose date and available time]
  E --> F[Booking form and summary]
  F --> G[Confirmation concept]
  H[Staff workspace] --> I[Dashboard overview]
  H --> J[Appointments and calendar]
  H --> K[Client records]
  J --> L[Booking status actions]
```

This diagram summarizes the screen responsibilities; it does not disclose original routes, private implementation details or business records.

### 05 / Design system and visual identity

The original source defines display and elegant serif families paired with a clean sans-serif for practical controls. Its warm pale background, dark neutral type, pink accent and rounded cards establish a recognizable visual language across both experiences. The visual assets in this repository reinterpret that high-level palette and hierarchy using newly drawn SVG elements, fictional typography and synthetic content. They do not reproduce the original brand, copy, photographs or layouts.

The approach differentiates two densities: the public flow uses expressive editorial typography and generous spacing; the management interface uses more compact cards, status labels and aligned data rows. The source also contains responsive navigation behavior and hover/focus/transition treatments. Accessibility testing and production usability metrics are not claimed.

### 06 / High-level architecture

```mermaid
flowchart LR
  A[Customer booking] --> B[Application API]
  C[Staff dashboard] --> B
  B --> D[Scheduling data]
  B -. integration concept .-> E[Payment service]
  B -. integration concept .-> F[Notification service]
```

The original project separates frontend, backend and data-related code. Calendar availability and form submissions have asynchronous handling; dashboard source includes booking retrieval and status-update functions. The architectural sketch is intentionally simplified and no routes, schema details or credentials are documented publicly.

### 07 / Technology explored

- **Frontend:** React, TypeScript, Vite, Tailwind CSS and Framer Motion.
- **Backend and data:** Node.js, Express and PostgreSQL.
- **Integration concepts:** Supabase, Stripe deposits and messaging through WhatsApp/Twilio were included in the original project documentation.
- **Workflow concepts:** waiting lists, reminders, scheduling and administration.

### 08 / Scope and limitations

The original project is a prototype. This is not a public runnable demo or a production service. Payment capture, messaging delivery, production booking availability, staff authentication security, actual customer records and operational metrics are not publicly demonstrated or independently verified. Further production work would require validation of availability conflicts, server-side authorization, privacy, integration behavior, error recovery and accessibility.

### 09 / Portfolio note

An anonymized case study by Samuele Giovanni Lana. No original application source, client identity, actual calendars, customer details, photos, credentials, API endpoints, private payment information or operational records are included. The two assets are original explanatory illustrations assembled for this public case study. They communicate the design and product approach without exposing the private project.

### Selected work

- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[View the complete selected-work portfolio →](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
