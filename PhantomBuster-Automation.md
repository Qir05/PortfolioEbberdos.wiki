# PhantomBuster Prospecting – Scrape, Clean, Sync
![PhantomBuster](https://ph-files.imgix.net/5e42e29c-03d7-459b-9f02-6f5c96f8aa97.png)

Daily job for **LinkedIn/Website extraction → dedupe → CRM push**.

```mermaid
flowchart TD
  A[Scheduler<br/>Daily at 07:00] --> B[LinkedIn Search Phantom<br/>Collect Profiles]
  B --> C[Company Website Phantom<br/>Find Domains]
  C --> D[Email Discovery Phantom<br/>Pattern or Provider]
  D --> E[Data Cleaner<br/>Normalize + Validate]
  E --> F{Already in CRM?<br/>Match by Email or URL}
  F -- Yes --> G[Skip or Update Record<br/>Tag = Enriched]
  F -- No --> H[Create Lead in CRM<br/>Source = PhantomBuster]
  H --> I[Push to Sequence Tool<br/>Instantly or GHL]
  G --> J[Export CSV + Sheet<br/>Audit Trail]
  H --> K[Slack Notification<br/>New Prospects Count]
