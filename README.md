# Claudio HairStyle — salon appointment system

**[Open the original frontend preview ↗](https://usersamuel123.github.io/salon-booking-case-study/)**
**04 / Product engineering · original public-facing frontend**

This portfolio repository presents the **original customer-facing React/Vite frontend**, compiled from the project rather than visually reconstructed. The original visual identity, layout, typography, public page content, responsive treatment, motion design and portfolio interactions are preserved. Only the public frontend build is published; the private development repository is not shared.

> **Portfolio preview only.** This is not a production salon website. The booking interaction uses local illustrative availability and fictional form data. Confirming a demonstration appointment does not create any real booking, collect money, send a message or store personal information. The original staff administration and private services are not exposed.

### 01 / Product challenge

A salon website is simultaneously a public-facing brand experience and an entry point to a transactional workflow. Booking should be simple for customers while giving staff a clear view of available time, appointments and operational changes. The original project separates these concerns into a customer-facing website and a private management workspace.

### 02 / Public experience

The compiled website retains its original customer-facing pages:

- Home, with the original brand-led hero, public information and content sections.
- Services, with categorized descriptions and in-page navigation.
- Portfolio, with category filtering and an expanded image-view interaction.
- Team/About, with the original public-facing presentation of the salon's experience.
- Contact and appointment pages, with public contact information and the original booking interface.
- Responsive navigation, page transitions, motion-enhanced components and reusable visual styling.

The brand labels and public page content are the original frontend, not a fictional replacement. Existing public stock-photo, map and font references are retained; they are not bundled, reuploaded or fetched as part of the compilation. Remote resources may be unavailable because of third-party availability or browser restrictions.

### 03 / Customer journey and interaction design

The source prototype contains a dedicated booking page, a calendar component and a booking form. The calendar exposes the month, date selection and opening-hour time slots. The booking state tracks a selected date, time and service; the form includes a reservation summary, an illustrative deposit and confirmation-state feedback.

| Design decision | Why it matters |
| --- | --- |
| Date and time selection kept separate | An available day is not necessarily an available time; separating the two reduces ambiguity before the form is submitted. |
| Visually distinct selected and unavailable states | Helps users distinguish a choice from a disabled option, rather than relying on a text label alone. |
| Summary beside the scheduling interface | Makes the service, slot and illustrative deposit visible when making a commitment. |
| Responsive composition | The original includes responsive calendar grids, a larger-screen two-column booking area and a sticky summary; a narrower layout needs a simpler vertical reading order. |
| Portfolio category filters and expanded image view | Creates a direct path from a visual browsing task to a focused image inspection without changing the overall editorial presentation. |

In this public build, the calendar derives **example** time slots from the original opening-hour rules rather than querying a real appointment system. Customer contact inputs contain fixed fictional values, personal notes are disabled and the confirmation is a local simulation. Rendered price/deposit values are part of the original prototype, not a live quote. Phone and email links do not initiate contact in the preview.

### 04 / Information architecture

```mermaid
flowchart TD
  A[Visitor] --> B[Home and public navigation]
  B --> C[Services]
  B --> D[Portfolio and image viewer]
  B --> E[Team or About]
  B --> F[Contact and booking]
  F --> G[Choose an example date and time]
  G --> H[Service and fictional form details]
  H --> I[Local confirmation only]
```

This diagram summarizes the screen responsibilities; it does not disclose private routes, implementation details or business records.

### 05 / Design system and visual identity

The original source defines display and elegant serif families paired with a clean sans-serif for practical controls. Its warm pale background, dark neutral type, pink accent and rounded cards establish a recognizable visual language across the public customer experience. The original frontend is compiled as-is for its visual presentation, except for the portfolio status banner and the necessary adjustments to prevent live service operations.

The original frontend retains responsive navigation behavior and hover/focus/transition treatments. Production usability and independent accessibility auditing are not claimed.

### 06 / Original product architecture, not exposed by this build

```mermaid
flowchart LR
  A[Customer frontend] --> B[Application API concept]
  C[Private staff workspace] --> B
  B --> D[Scheduling data]
  B -. integration concept .-> E[Payment service]
  B -. integration concept .-> F[Notification service]
```

The original project separates frontend, backend and data-related code. Calendar availability and form submissions were designed around asynchronous handling; the private dashboard source includes booking retrieval and status-update functions. **None of these private service connections, admin screens, secrets or datasets is deployed in this repository.**

### 07 / Build and publication

- Public frontend compiled with the original React 18, TypeScript, Vite 5, Tailwind CSS 3, Framer Motion, React Router and date-fns dependency versions from the local project.
- Relative build paths and hash-based navigation adapt the original public screens to a static project-site host.
- Production service requests and private admin routes are excluded. The build has no source maps.
- The deployment contains compiled HTML, CSS, JS chunks and the original public favicon; it does not include the private source tree, server or deployment configuration.
- Source and compiled outputs were audited for references to credentials and private booking, messaging, payment and database services; no matching service endpoints or tokens were found in the published files.

### 08 / Scope and limitations

This is a portfolio build of a prototype, not a deployed production service. Payment capture, messaging delivery, production booking availability, staff authentication security, actual customer records and operational metrics are not publicly demonstrated or independently verified. Further production work would require validation of availability conflicts, server-side authorization, privacy, integration behavior, error recovery and accessibility.

### 09 / Portfolio note

Original public-facing frontend by Samuele Giovanni Lana, adapted into a static portfolio preview. No backend code, real booking records, credentials, private admin configuration, private client data or original development files are published. Visitors see the intended public experience, not a synthetic redesign.

### Selected work

- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[All original portfolio projects](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
