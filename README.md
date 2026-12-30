# Salon appointment system
**04 / Product engineering · full-stack prototype**

An appointment-booking concept for a service business, connecting a client-facing reservation journey with a scheduling and administration experience.

### Product challenge
Booking should be simple for customers while giving staff a clear view of available time, appointments and operational changes. A payment or notification service should not be required simply to explore the interface.

### Prototype scope
- Appointment calendar and service booking flow.
- Management dashboard for appointments and scheduling.
- Waitlist and reminder concepts.
- Integration prototypes for deposit payments and messaging.
- Separation of customer-facing frontend and backend.

### High-level architecture
```mermaid
flowchart LR
  A[Customer booking] --> B[Application API]
  C[Staff dashboard] --> B
  B --> D[Scheduling data]
  B -. integration concept .-> E[Payment service]
  B -. integration concept .-> F[Notification service]
```

### Technology explored
React, TypeScript, Vite, Tailwind CSS, Framer Motion, Node.js, Express and PostgreSQL. Supabase, Stripe and WhatsApp/Twilio integration concepts were included in the original project documentation.

### Scope and limitations
This is a prototype. Payment capture, messaging delivery, production booking availability and live customer records are not publicly demonstrated or independently verified.

### Portfolio note
An anonymized case study by Samuele Giovanni Lana. No source code, actual calendars, customer identities, credentials, API endpoints or payment records are included. The diagram describes a simplified architecture only.

### Selected work
- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)
