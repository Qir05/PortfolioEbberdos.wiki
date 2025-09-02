# Trello → Social Auto-Posting
![Trello](https://logos-world.net/wp-content/uploads/2021/02/Trello-Logo.png)

Board lists: **Ideas → Writing → Design → Approved → Scheduled → Published**.  
Card fields: Title, Caption, Image URL, Platforms, Scheduled Time, Campaign, UTM.

```mermaid
flowchart TD
  A[Card moved to<br/>Scheduled] --> B[Validate Media URL<br/>+ Caption not empty]
  B --> C{Platforms?}
  C -- FB/IG/LI --> D[Create Scheduled Post<br/>HubSpot Social or Buffer]
  D --> E[On Success<br/>Move to Published<br/>Store Post URL]
  D --> F[On Failure<br/>Label Needs Fix<br/>Ping Slack]