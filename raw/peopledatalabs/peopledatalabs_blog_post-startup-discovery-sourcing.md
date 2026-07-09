---
site: peopledatalabs
source_url: https://www.peopledatalabs.com/blog/post/startup-discovery-sourcing
crawled_at: 2026-07-06T23:18:39Z
---

Startup Discovery & Sourcing \| Blog \| People Data Labs

[![PDL Logo](https://www.peopledatalabs.com/_next/image?url=%2Fimages%2Flogos%2Fpdl-logo-full-color.svg&w=128&q=75)![PDL Logo](https://www.peopledatalabs.com/_next/image?url=%2Fimages%2Flogos%2Fpdl-brain.svg&w=48&q=75)](https://www.peopledatalabs.com/)

Datasets

[Person Data](https://www.peopledatalabs.com/person-data)

[Company Data](https://www.peopledatalabs.com/company-data)

[Job Posting Data\\
\\
Beta](https://www.peopledatalabs.com/job-posting-data)

Use cases

[HR Tech](https://www.peopledatalabs.com/use-cases/hr-tech)

[Sales & Marketing](https://www.peopledatalabs.com/use-cases/sales-and-marketing)

[Investment Research](https://www.peopledatalabs.com/use-cases/investment-research)

Resources

[Docs](https://docs.peopledatalabs.com/)

[Blog](https://www.peopledatalabs.com/blog)

[Data Lab](https://www.peopledatalabs.com/data-lab)

[Product Roadmap](https://feedback.peopledatalabs.com/)

Company

[About PDL](https://www.peopledatalabs.com/company)

[Our Engineers](https://www.peopledatalabs.com/company-engineering)

[Pricing](https://www.peopledatalabs.com/pricing/person)

[Login](https://dashboard.peopledatalabs.com/) [Sign Up](https://dashboard.peopledatalabs.com/) [Contact Us](https://www.peopledatalabs.com/talk-to-sales)

5

Menu

5

### Datasets

### Use cases

### Resources

### Company

[Pricing](https://www.peopledatalabs.com/pricing/person) [Login](https://dashboard.peopledatalabs.com/) [Sign Up](https://dashboard.peopledatalabs.com/) [Contact Us](https://www.peopledatalabs.com/talk-to-sales)

[Back to Blog](https://www.peopledatalabs.com/blog)

Table of Contents

[Overview](https://www.peopledatalabs.com/blog/post/startup-discovery-sourcing#overview) [Mini Recipe 1: Finding High-Growth Startups](https://www.peopledatalabs.com/blog/post/startup-discovery-sourcing#mini-recipe-1-finding-high-growth-startups) [Mini Recipe 2: Spotting Talented New Founders](https://www.peopledatalabs.com/blog/post/startup-discovery-sourcing#mini-recipe-2-spotting-talented-new-founders) [Mini Recipe 3: Mapping Startups in a Sector](https://www.peopledatalabs.com/blog/post/startup-discovery-sourcing#mini-recipe-3-mapping-startups-in-a-sector) [Wrapping Up: Your Data-Driven Toolkit for Smarter Startup Sourcing](https://www.peopledatalabs.com/blog/post/startup-discovery-sourcing#wrapping-up-your-data-driven-toolkit-for-smarter-startup-sourcing)

About the Author

![Vinay Rajur](https://www.peopledatalabs.com/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fv2gxjkym%2Fproduction%2F1202c4f86f4cf87b2768397a3990bc15c906c42d-1365x1365.png&w=128&q=75)

Vinay Rajur

Product Marketing

People Data Labs

[![LinkedIn Logo](https://www.peopledatalabs.com/_next/image?url=%2Fimages%2Ficons%2Flinkedin.svg&w=32&q=75)](https://www.linkedin.com/in/vinayrajur/)

# Startup Discovery & Sourcing

## Find your next great investment.

![Vinay Rajur](https://www.peopledatalabs.com/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fv2gxjkym%2Fproduction%2F1202c4f86f4cf87b2768397a3990bc15c906c42d-1365x1365.png&w=48&q=75)

Vinay Rajur

08/06/25

13 min

Share

Overview

This month, PDL was thrilled to sponsor the Data-Driven VC Hackathon in Paris, where investors and data scientists from around the world explored how data can transform venture capital. At PDL, we believe human capital insights and B2B data are essential tools for every investor, and we saw some great examples of this from the participants and winners.

To share some of the hackathon’s insights, we’re creating a series of mini-recipes to help VCs and analysts tackle key challenges in startup discovery, market analysis, and portfolio management.

In this first post, we’ll focus on Startup Discovery & Sourcing, with three actionable recipes:

1. Mini-Recipe 1: Finding High-Growth Startups
2. Mini-Recipe 2: Spotting Talented New Founders
3. Mini-Recipe 3: Mapping Startups in a Sector

Ready to explore? Let’s dive in!

Mini Recipe 1: Finding High-Growth Startups

Identifying fast-growing and “trending” startups is essential for venture capitalists looking for promising investment opportunities aligned with their fund’s thesis. With PDL’s Company Search API and Company Enrichment API endpoints, you can filter and rank startups based on key attributes and important growth signals like industry, locations, headcount, employee growth rate and recent funding activity. This recipe illustrates an easy way to quickly target high-potential startups that align with your target industries and markets.

Ingredients

PDL Datasets

- [Company Dataset](https://www.peopledatalabs.com/company-data)

API Endpoints

- [Company Search API](https://www.peopledatalabs.com/company-search-api)
- [Company Enrichment API](https://www.peopledatalabs.com/company-enrichment-api)

Key Fields

- From Company Data: [industry](https://docs.peopledatalabs.com/docs/company-schema#industry), [location](https://docs.peopledatalabs.com/docs/company-schema#industry), [employee\_count](https://docs.peopledatalabs.com/docs/company-schema#employee_count), [founded](https://www.peopledatalabs.com/company-enrichment-api), [tags](https://docs.peopledatalabs.com/docs/company-schema#tags), [employee\_growth\_rate](https://www.peopledatalabs.com/company-enrichment-api)

Directions

Step 1: Define your target industries and markets

Identify the industries or geographic regions of interest (e.g., AI startups, European markets).

Step 2: Search for high-growth companies

Use the Company Search endpoint to filter companies based on recent growth indicators like funding rounds, employee growth, or founding date. Include specific tags or industries in your search query.

Step 3: (Optional) Extract high-signal data points

From each returned company record, extract the key attributes like employee\_count, founded, funding\_rounds, and employee\_growth\_rate

Step 4: Rank companies by "trendiness"

Aggregate signals like employee growth rate, recent funding activity, and industry momentum. Create a scoring system to rank startups based on their relative or absolute growth.

Step 5: Integrate rankings into your investment strategy

Incorporate the ranks and scores of these startups into your investment strategy by aligning them with your fund’s thesis and objectives. Highlight high-ranking startups with standout growth metrics or strategic alignment for deeper evaluation and potential outreach.

👨‍🍳 Chef’s Recommendation

For the most accurate trend analysis, consider combining growth metrics from PDL data with additional signals such as high-profile hires (e.g. former employees from top tech companies).

💡 Alternate Approach

Instead of focusing purely on growth signals, enrich data for startups experiencing talent influx. Analyze high-profile hires alongside funding rounds and industry-specific tags to calculate a “talent momentum” score as part of your trend analysis.

Mini Recipe 2: Spotting Talented New Founders

Sometimes the best way to find new investment opportunities is to find companies right at the moment of inception. This recipe demonstrates how you can use PDL’s Person Search API and Company Search API endpoints to identify individuals who recently assumed founder roles and cross-reference their startups for indicators of early-stage activity.

Ingredients

PDL Datasets

- [Person Dataset](https://www.peopledatalabs.com/person-data)
- [Company Dataset](https://www.peopledatalabs.com/company-data)

API Endpoints

- [Person Search API](https://www.peopledatalabs.com/person-search-api)
- [Company Search API](https://www.peopledatalabs.com/company-search-api)

Key Fields

- From Person Search: [job title](https://docs.peopledatalabs.com/docs/fields#job_title), [start date](https://docs.peopledatalabs.com/docs/fields#job_start_date), [skills](https://docs.peopledatalabs.com/docs/fields#skills), [work experience](https://docs.peopledatalabs.com/docs/fields#experience), [education history](https://docs.peopledatalabs.com/docs/fields#education-1)
- From Company Search: [name](https://docs.peopledatalabs.com/docs/company-schema#name), [founded](https://docs.peopledatalabs.com/docs/company-schema#founded), [tags](https://docs.peopledatalabs.com/docs/company-schema#tags), [linkedin\_id](https://docs.peopledatalabs.com/docs/company-schema#linkedin_id)

Directions

Step 1: Identify newly reported founder roles

Use the Person Search endpoint to find profiles with titles such as “Founder,” “Co-founder,” or “CEO” in their current roles. Filter by start\_date within the last 6–12 months to ensure the roles are recent.

Step 2: Cross-reference with new companies

For the individuals identified in Step 1, use the Company Search endpoint to find their associated companies. Filter for startups with recent founding dates (e.g. within the last 12 months) and small employee counts (e.g. fewer than 5).

Step 3: (Optional) Validate background and track record

Optionally, evaluate founder profiles to confirm relevant skills, past roles, or entrepreneurial experience. Use the fields available from the person records returned in step 1 (like skills and previous work experience and education history) to assess the individual’s suitability for your sourcing goals.

Step 4: Surface early-stage startups

Combine the insights from Person Search and Company Search to build a list of founders and startups that exhibit strong early-stage potential.

Step 5: Integrate into sourcing strategies

Incorporate the ranked list of founders and their startups into your startup sourcing strategy. Focus on high-promise candidates or ventures aligned with your goals, such as specific industries or geographies.

👨‍🍳 Chef’s Recommendation

To uncover stealth or unannounced startups, search for profiles mentioning keywords like “stealth startup” or “building something new.” Additionally, enrich founder profiles to validate their entrepreneurial track record, such as past successful exits or notable roles.

💡 Alternate Approach

If your focus is on identifying stealth projects, rely on person-level keywords and signals like their skills or industries of interest. Pair this with company-level insights, such as minimal online presence or placeholder websites, to identify startups still in their formative stages.

Mini Recipe 3: Mapping Startups in a Sector

For any investment, it is important to contextualize startups against the competitive market landscape they operate within. This recipe walks through using PDL’s Company Search API to build a detailed sector overview of the key players and their equivalents within a market based on industry, tag and geographical attributes.

Ingredients

PDL Datasets

- [Company Dataset](https://www.peopledatalabs.com/company-data)

API Endpoints

- [Company Search API](https://www.peopledatalabs.com/company-search-api)

Key Fields

- From Company Data: [name](https://docs.peopledatalabs.com/docs/company-schema#name), [founded](https://docs.peopledatalabs.com/docs/company-schema#founded), [industry](https://docs.peopledatalabs.com/docs/company-schema#industry), [location](https://docs.peopledatalabs.com/docs/company-schema#location'), [tags](https://docs.peopledatalabs.com/docs/company-schema#tags), [employee\_count,](https://docs.peopledatalabs.com/docs/company-schema#employee_count) [funding](https://docs.peopledatalabs.com/docs/company-schema#employee_count)

Directions

Step 1: Define sector keywords

Identify the industry or market you want to map (e.g., “fintech,” “renewable energy,” or “AI”). Specify your industry requirements using PDL’s [industry taxonomy](https://docs.peopledatalabs.com/docs/industries) alongside any tags you want to use in your query.

Step 2: Query the PDL Company Dataset

Use the Company Search endpoint to build a query based on the sector keywords. Apply additional filters such as founded (e.g., startups founded in the last 5 years), employee\_count, or funding to refine your results.

Step 3: Enrich company data

Retrieve enriched records with key attributes like founded, industry, location, and tags. Use this data to gain insights into the size, distribution, and characteristics of startups within the sector.

Step 4: Visualize your sector map

Organize the data into a sector-specific map using a table, dashboard, or graph. For instance, group startups by sub-industry, geographic location, or funding stage to identify trends and clusters.

Step 5: Refine and analyze trends

Analyze the resulting map to identify patterns, such as emerging sub-sectors, geographical hotspots, or startups with significant growth potential.

👨‍🍳 Chef’s Recommendation

To deepen your analysis, consider incorporating dynamic signals from Person Search. Track talent movements, such as new roles emerging in sub-sectors (e.g., “AI ethicist”), to identify trends or new entrants before they’re widely publicized.

💡 Alternate Approach

For advanced insights, use vector similarity searches on company descriptions to group startups based on textual similarities. This technique can surface hidden clusters or niche trends that keyword searches might miss, providing a richer understanding of the sector landscape.

Wrapping Up: Your Data-Driven Toolkit for Smarter Startup Sourcing

We hope these recipes inspire you to take a more data-driven approach to discovering startups and uncovering hidden opportunities. Whether you’re searching for new opportunities to invest in, mapping out trends in an industry, or spotting promising new founders, these tools can give you a powerful head start.

In the next posts, we’ll dive into recipes across additional topics like Startup & Market Analysis and Portfolio Monitoring & Productivity - equipping you with actionable insights to streamline your workflow and make better investment decisions.

Got questions or want to share how you’re using these recipes? Let us know, we’d love to hear from you!

Stay tuned, and happy sourcing! 🚀

About the Author

![Vinay Rajur](https://www.peopledatalabs.com/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fv2gxjkym%2Fproduction%2F1202c4f86f4cf87b2768397a3990bc15c906c42d-1365x1365.png&w=128&q=75)

Vinay Rajur

Product Marketing

People Data Labs

[![LinkedIn Logo](https://www.peopledatalabs.com/_next/image?url=%2Fimages%2Ficons%2Flinkedin.svg&w=32&q=75)](https://www.linkedin.com/in/vinayrajur/)

We use cookies

By clicking “Accept all”, you agree to the storing of cookies on your device for functional, analytics, and advertising purposes.

Accept allReject allMore choices

[Powered by Transcend](https://transcend.io/ "Powered by Transcend")

[See our privacy policy](https://privacy.peopledatalabs.com/policies?name=privacy-policy "Visit our privacy policy")

Switch language
