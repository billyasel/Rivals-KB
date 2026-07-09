---
site: town
source_url: https://www.town.com/subprocessors
crawled_at: 2026-07-06T22:51:23Z
---

# The vendors Town relies on to process and support customer data.

This page lists the vendors that likely process customer or end-user data on our behalf, including core platform subprocessors and feature-specific subprocessors used only in certain flows.

Last updated: March 10, 2026

Public vendor list

## How we organize this list.

We separate the vendors we rely on for the core product from those only used in specific feature paths, so the page stays useful for both procurement reviews and customer due diligence.

### Likely subprocessors

Vendors that support the normal hosted Town product and are likely to process data during standard service delivery.

### Conditional subprocessors

Vendors used only for specific AI, voice, sandbox, or messaging capabilities when those features are enabled.

### Separate from customer integrations

Customer-directed integrations such as Slack, GitHub, Notion, Linear, HubSpot, Dropbox, and Asana are generally documented separately from this list.

## Likely subprocessors.

These vendors support the normal hosted Town product and are likely to process data during standard service delivery.

[![Convex logo](https://www.town.com/subprocessors/convex.ico)\\
\\
**Convex** Likely\\
\\
Application backend, database, file storage, and realtime sync.](https://www.convex.dev/) [![Vercel logo](https://www.town.com/subprocessors/vercel.png)\\
\\
**Vercel** Likely\\
\\
Website hosting, content delivery, and supporting storage services.](https://vercel.com/) [![Sentry logo](https://www.town.com/subprocessors/sentry.ico)\\
\\
**Sentry** Likely\\
\\
Application monitoring, error reporting, and replay diagnostics.](https://sentry.io/welcome/) [![Statsig logo](https://www.town.com/subprocessors/statsig.svg)\\
\\
**Statsig** Likely\\
\\
Product analytics, experimentation, and feature flag delivery.](https://statsig.com/) [![Anthropic logo](https://www.town.com/subprocessors/anthropic.png)\\
\\
**Anthropic** Likely\\
\\
Large language model processing for assistant and routine features.](https://www.anthropic.com/) [![Resend logo](https://www.town.com/subprocessors/resend.ico)\\
\\
**Resend** Likely\\
\\
Transactional email delivery and inbound email processing.](https://resend.com/) [![SendGrid logo](https://www.town.com/subprocessors/sendgrid.png)\\
\\
**SendGrid** Likely\\
\\
Fallback transactional email delivery.](https://www.twilio.com/en-us/sendgrid) [![Apple logo](https://www.town.com/subprocessors/apple.ico)\\
\\
**Apple** Likely\\
\\
Push notification delivery through Apple Push Notification service.](https://developer.apple.com/notifications/) [![Axiom logo](https://www.town.com/subprocessors/axiom.ico)\\
\\
**Axiom** Likely\\
\\
Operational log ingestion, storage, and observability analysis.](https://axiom.co/)

## Conditional subprocessors.

These vendors are used only for particular AI, voice, sandbox, or messaging capabilities when those features are enabled.

[![OpenAI logo](https://www.town.com/subprocessors/openai-symbol.svg)\\
\\
**OpenAI** Conditional\\
\\
Model inference for selected AI features and provider routing.\\
\\
Used when specific model paths or routing rules select OpenAI.](https://openai.com/) [![OpenRouter logo](https://www.town.com/subprocessors/openrouter.ico)\\
\\
**OpenRouter** Conditional\\
\\
Model routing and inference for supported LLM requests.\\
\\
Used only when configured model routes send traffic through OpenRouter.](https://openrouter.ai/) [![Amazon Web Services (Bedrock) logo](https://www.town.com/subprocessors/aws.ico)\\
\\
**Amazon Web Services (Bedrock)** Conditional\\
\\
Managed AI model hosting for supported Bedrock-backed requests.\\
\\
Applies when Town uses Bedrock-backed model paths.](https://aws.amazon.com/bedrock/) [![ElevenLabs logo](https://www.town.com/subprocessors/elevenlabs.ico)\\
\\
**ElevenLabs** Conditional\\
\\
Speech synthesis and related voice generation routines.\\
\\
Applies when audio generation features are used.](https://elevenlabs.io/) [![Reducto logo](https://www.town.com/subprocessors/reducto-32.png)\\
\\
**Reducto** Conditional\\
\\
Document parsing and structured file extraction.\\
\\
Applies when document parsing or form-fill flows are used.](https://reducto.ai/) [![Vapi logo](https://www.town.com/subprocessors/vapi.ico)\\
\\
**Vapi** Conditional\\
\\
AI phone calls, call orchestration, and call transcript processing.\\
\\
Applies when voice calling features are enabled.](https://vapi.ai/) [![Meta (WhatsApp Cloud API) logo](https://www.town.com/integrations/whatsapp.png)\\
\\
**Meta (WhatsApp Cloud API)** Conditional\\
\\
WhatsApp message delivery, receipt handling, and channel operations.\\
\\
Applies only to customers using the WhatsApp channel.](https://developers.facebook.com/products/whatsapp/) [![Telegram logo](https://www.town.com/integrations/telegram.png)\\
\\
**Telegram** Conditional\\
\\
Telegram bot messaging, media transfer, and channel operations.\\
\\
Applies only to customers using the Telegram channel.](https://telegram.org/) [![E2B logo](https://www.town.com/subprocessors/e2b.png)\\
\\
**E2B** Conditional\\
\\
Sandboxed code execution for supported routine automation features.\\
\\
Applies when sandbox-backed routine execution is used.](https://e2b.dev/)

## Notes.

We may update this page as our infrastructure evolves, as vendors are added or removed, or as optional features become generally available.

This page focuses on vendors acting on Town's behalf. Customer- directed product integrations are typically described separately from the subprocessor list.

## Questions about vendors or privacy?

If your organization needs more detail on a listed vendor or our data handling practices, we'd love to help.

[Contact us](mailto:support@corp.town.com)
