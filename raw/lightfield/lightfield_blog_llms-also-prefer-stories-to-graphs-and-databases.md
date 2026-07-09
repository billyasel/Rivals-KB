---
site: lightfield
source_url: https://lightfield.app/blog/llms-also-prefer-stories-to-graphs-and-databases
crawled_at: 2026-07-06T23:06:10Z
---

[News](https://lightfield.app/blog)/

[Perspectives](https://lightfield.app/blog?category=perspectives)

# LLMs also prefer stories to graphs and databases

![](https://lightfield.app/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2F3ccg9tet%2Fproduction%2F0ef1bb102d9ce681f88e3df287bbf6cc39518ae1-1920x1080.png&w=5120&q=90)

Keith PeirisFeb 20, 2026

Before starting Lightfield, we tried many different approaches to context engineering and data models. Unsurprisingly, we found that most models (like humans) responded best to stories and narratives rather than tables and graphs.

The human proof is simple. Imagine onboarding someone at your company. Which of these would work best?

- Dump a spreadsheet on them and ask them to make sense of it
- Build an arbitrary knowledge graph connecting concepts semantically and ask them to analyze it
- Tell them a story that pulls together the artifacts and data into a narrative

It should make intuitive sense. It's the reason people have relied on biblical stories to communicate values instead of datasets.

When we used LLMs with structured graphs, the models treated the relationships too rigidly. They'd hold the edges too firmly and lacked understanding of _why_ concepts were connected or what the overarching theme was across the data. They were missing the forest for the trees.

I don't think most folks have run into this problem with knowledge graphs for the average LLM application. You run into it when you have to understand something as complex as human relationships. Modeling human relationships requires changing the weights of details to fit the dominant narrative. Maybe the CISO you were trying to sell to said he had a fixed budget and no time for you, but then you explained you could solve a bigger problem, and his view on budget and urgency changed. Graphs really got in the way of modeling the malleability of humans.

In contrast, if you write up all the details about a person and your relationship with them as a story, the best models (e.g., Opus) can re-weight the importance of details dynamically. This is true of humans too. Give them the chronology and the narrative and they'll find the global optimum instead of getting stuck in the details.

So last year, we dumped the classical graph and started building our data model of people and companies around stories. We write live-updating chronological stories about people and your relationship with them, feeding them to models alongside all the structured and unstructured data you'd expect. The models do much, much better with this kind of input.

Here's an illustrative example: if you do enterprise sales, you often need to navigate 50+ relationships and come up with a plan of persuasion to win over everyone in the right order with the right incentives. A rigid context graph gets in the way of understanding all of these humans and how their priorities and minds change. In the video below, we're able to nail this high-complexity task: a stakeholder map, engagement analysis, risk analysis, next steps, and deal outlook. We also fetch all the data through code execution to make sure it's not lossy.

There's a lot more power to unlock by making context engineering look more like persuasive storytelling.

## Related Articles

- [![A 3-dimensional cube disintegrating](https://lightfield.app/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2F3ccg9tet%2Fproduction%2F9a39d4824d950a5c8d94c4709cc4f4dcb16a98d3-1920x1080.png&w=5120&q=90)\\
\\
**The dissolution of integrations and data moats in SaaS** \\
\\
Keith Peiris\\
\\
Jan 27, 2026](https://lightfield.app/blog/the-dissolution-of-integrations-and-data-moats-in-saas)
- [![](https://lightfield.app/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2F3ccg9tet%2Fproduction%2F6738037ed166b82334551080bd44d01b4b156e4b-1920x1080.png&w=5120&q=90)\\
\\
**Why the best founders adopt CRM on day 1** \\
\\
Lightfield\\
\\
Jan 19, 2026](https://lightfield.app/blog/why-the-best-founders-adopt-crm-on-day-1)

![](https://t.co/1/i/adsct?bci=4&dv=America%2FNew_York%26en-US%26Google%20Inc.%26Linux%20x86_64%26255%26800%26600%2632%2624%26800%26600%260%26na&eci=3&event=%7B%7D&event_id=de7c9f3f-11b6-4e6b-ac5a-d4dc74878d1e&integration=advertiser&p_id=Twitter&p_user_id=0&pl_id=f668b06c-c534-48df-b283-247a61200363&pt=Lightfield&tw_document_href=https%3A%2F%2Flightfield.app%2Fblog%2Fllms-also-prefer-stories-to-graphs-and-databases&tw_iframe_status=0&tw_pid_src=1&twpid=tw.1783299743829.896956386572327901&txn_id=o87l2&type=javascript&version=2.3.53)![](https://analytics.twitter.com/1/i/adsct?bci=4&dv=America%2FNew_York%26en-US%26Google%20Inc.%26Linux%20x86_64%26255%26800%26600%2632%2624%26800%26600%260%26na&eci=3&event=%7B%7D&event_id=de7c9f3f-11b6-4e6b-ac5a-d4dc74878d1e&integration=advertiser&p_id=Twitter&p_user_id=0&pl_id=f668b06c-c534-48df-b283-247a61200363&pt=Lightfield&tw_document_href=https%3A%2F%2Flightfield.app%2Fblog%2Fllms-also-prefer-stories-to-graphs-and-databases&tw_iframe_status=0&tw_pid_src=1&twpid=tw.1783299743829.896956386572327901&txn_id=o87l2&type=javascript&version=2.3.53)
