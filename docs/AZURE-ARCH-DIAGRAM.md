# Knowledge Harvest on Microsoft Cloud

High-level component map for running the Knowledge Harvest (Next.js) app on Azure with ChatGPT-based tooling.

```mermaid
graph LR
    U["End Users (web/mobile)"] --> FD[Azure Front Door or<br/> Static Web Apps CDN]
    FD --> APP[Next.js App + API<br/>Azure Container Apps or<br/> App Service]
    APP --> AOAI["Azure OpenAI<br/>(GPT-5 + Realtime)"]
    APP --> SPEECH["Azure Speech Services<br/>(STT/TTS)"]
    APP --> DB[(Azure Database: PostgreSQL<br/>Flexible Server)]
    APP --> BLOB[(Azure Blob Storage<br/>audio + exports)]
    APP --> SEARCH["(Optional) Azure AI Search<br/>vector recall"]
    APP --> MON[Azure Monitor /<br/> App Insights]
    APP --> AAD["(Optional) Entra ID / B2C"]
```

Flow notes:
- Users hit the app through Front Door/CDN; Next.js runs in Azure Container Apps (or App Service) with the same codebase you use on Vercel.
- API routes call Azure OpenAI for seeding, guidance, extraction, and doc generation; Realtime endpoints power the voice copilot.
- Speech Services handles STT/TTS; audio and generated exports land in Blob Storage.
- Structured data persists in Azure Database for PostgreSQL; optional AI Search gives vector-based recall.
- Observability via Monitor/App Insights; Entra ID/B2C can front the app for SSO.
