# Go High Level Automation Workflow
![GHL](https://play-lh.googleusercontent.com/tqOqYwEafcL1vQ-xO4w_SI6G5l7mpUd7LwU85V0xZn2D5Y__oS45UfA_H2xHGVWrcg=w240-h480-rw)

Here’s a GHL automation showing **pipelines, campaigns, and triggers**.

```mermaid
flowchart TD
  A[Lead Opts In<br/>Landing Page or Form] --> B[Trigger Workflow<br/>Add to Pipeline]
  B --> C[Set Stage = New Lead<br/>Assign Owner]
  C --> D[Send SMS + Email<br/>Immediate Follow-up]
  D --> E{Opened Email<br/>or Clicked Link?}
  E -- Yes --> F[Move Stage = Engaged<br/>Notify Sales Rep]
  E -- No --> G[Send Nurture Step<br/>Add to FB Audience]
  F --> H[Book Appointment<br/>Stage = Appt Set]
  H --> I[Send Calendar Invite<br/>+ Reminders]
  I --> J[Show Up Recorded?<br/>Tag Attendance]
  J --> K[Closed Won<br/>Stage = Onboarded]
