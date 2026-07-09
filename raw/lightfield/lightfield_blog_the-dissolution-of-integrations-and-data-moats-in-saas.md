---
site: lightfield
source_url: https://lightfield.app/blog/the-dissolution-of-integrations-and-data-moats-in-saas
crawled_at: 2026-07-06T23:06:10Z
---

[News](https://lightfield.app/blog)/

[Perspectives](https://lightfield.app/blog?category=perspectives)

# The dissolution of integrations and data moats in SaaS

![A 3-dimensional cube disintegrating](https://lightfield.app/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2F3ccg9tet%2Fproduction%2F9a39d4824d950a5c8d94c4709cc4f4dcb16a98d3-1920x1080.png&w=5120&q=90)

Keith PeirisJan 28, 2026

When we first started to build a CRM company, I got a lot of advice that the thousands of integrations and CRM migration challenges would eat away at R&D time and slowly bleed the company dry. It hasn’t panned out that way so far at all.

First, on data migrations - typically speaking, CRM migrations are done by exporting a file, manually adjusting the schema of the new CRM, manually lining up the old fields to the new fields, and then manually dealing with every duplicate and exception as you import each row. It’s one of the most tedious processes in the history of software. Sadly, this is still the experience today in Lightfield and we’ve all spent hundreds of hours helping our customers through a garbage CSV importing process. There’s actually a small industry of system integrators and CRM migrators who do nothing but this work. Last year, Accenture attributed 52% of their revenue to technology consulting services that have a heavy weighting on ERP and CRM migration.

Last week, a customer didn’t use our legacy data migration tool and instead asked our agent to do it. It was pretty good except for some mild hallucination. So we built code execution functionality for our CRM agent who could build a Python program and run a deterministic migration without hallucination. Then, we started to build a cleaner API that would allow the agent to make schema changes live during migration to make sure nothing slips through the cracks. It’s pretty good at handling merging and exceptions too. This will be ready to launch in the next few weeks. The cost of data migration is rapidly approaching zero.

Second, on integrations. I’ll caveat all of this by saying we’re focused on startups who run modern web apps. I make no claim about the long-tail of on-premise legacy enterprise apps. Every startup we work with has a fairly modern cloud-based stack. Nearly every one of these companies has an MCP server because their customers expect it. It turns out you can MCP what you need into the CRM, use our agent to parse it, then choose how to store/act on it. We got this up and running internally for Linear, Datadog, and a famous call recorder who is planning to publicly release their MCP server very soon. This all happened in days. We’re actively working on our MCP offering for all of customers and will release it soon.

This example is very specific to my company, but this is for a horizontal system of record. The seemingly most impenetrable category in software for decades because of data and integrations.

The upshot is simple: when the cost of migrations and integrations approach zero, mediocre products lose their ability to lock customers into extractive long-term contracts. SaaS can no longer hide behind “good enough” software and 80% sales-driven growth. We may be entering an era where the best product actually wins — and has to keep winning to stay ahead. That’s very good news if you’re competing with a big, slow incumbent.

## Related Articles

- [![](https://lightfield.app/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2F3ccg9tet%2Fproduction%2F0ef1bb102d9ce681f88e3df287bbf6cc39518ae1-1920x1080.png&w=5120&q=90)\\
\\
**LLMs also prefer stories to graphs and databases** \\
\\
Keith Peiris\\
\\
Feb 19, 2026](https://lightfield.app/blog/llms-also-prefer-stories-to-graphs-and-databases)
- [![](https://lightfield.app/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2F3ccg9tet%2Fproduction%2F6738037ed166b82334551080bd44d01b4b156e4b-1920x1080.png&w=5120&q=90)\\
\\
**Why the best founders adopt CRM on day 1** \\
\\
Lightfield\\
\\
Jan 19, 2026](https://lightfield.app/blog/why-the-best-founders-adopt-crm-on-day-1)

![](https://t.co/1/i/adsct?bci=4&dv=America%2FNew_York%26en-US%26Google%20Inc.%26Linux%20x86_64%26255%26800%26600%2632%2624%26800%26600%260%26na&eci=3&event=%7B%7D&event_id=7e54d35d-4e4c-42ff-b9ff-77ed5e0534eb&integration=advertiser&p_id=Twitter&p_user_id=0&pl_id=28dced1e-a086-4d3f-b842-203bcf54bbcd&pt=The%20dissolution%20of%20integration%20and%20data%20moats%20in%20SaaS&tw_document_href=https%3A%2F%2Flightfield.app%2Fblog%2Fthe-dissolution-of-integrations-and-data-moats-in-saas&tw_iframe_status=0&tw_pid_src=1&twpid=tw.1783299758272.978651227235265891&txn_id=o87l2&type=javascript&version=2.3.53)

![](https://analytics.twitter.com/1/i/adsct?bci=4&dv=America%2FNew_York%26en-US%26Google%20Inc.%26Linux%20x86_64%26255%26800%26600%2632%2624%26800%26600%260%26na&eci=3&event=%7B%7D&event_id=7e54d35d-4e4c-42ff-b9ff-77ed5e0534eb&integration=advertiser&p_id=Twitter&p_user_id=0&pl_id=28dced1e-a086-4d3f-b842-203bcf54bbcd&pt=The%20dissolution%20of%20integration%20and%20data%20moats%20in%20SaaS&tw_document_href=https%3A%2F%2Flightfield.app%2Fblog%2Fthe-dissolution-of-integrations-and-data-moats-in-saas&tw_iframe_status=0&tw_pid_src=1&twpid=tw.1783299758272.978651227235265891&txn_id=o87l2&type=javascript&version=2.3.53)
