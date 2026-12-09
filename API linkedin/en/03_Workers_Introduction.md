## What is a Worker?

A **Worker** in TrawlingWeb is an entity that lets users run automated, targeted searches over indexed LinkedIn posts using Keywords. Users configure Workers to monitor, analyze and process content in real time or at set intervals.

### How Workers work

- **Keywords:** Each Worker has one or more Keywords. On LinkedIn these are typically profile or company-page **slugs** (for example `itau-uruguay`), though they can also be terms appearing in post text. Before running the search the system normalizes each word: it removes `@` and `#`, strips accents, lowercases it and searches it as an exact term.

- **Subtypes:** Each Worker has a `subtype` indicating the origin of the posts it monitors: `profiles` (individual profiles) or `pages` (company pages). The subtype is returned when listing Workers.

- **Credits:** The number of Keywords a user can configure depends on the credits available in their TrawlingWeb account. 1 credit equals 1 Keyword.

- **Crawling and results:** Once configured, the Worker filters the continuous flow of indexed posts for content matching its Keywords. Content (text, author, date, interaction metrics, etc.) is stored in monthly indices `linkedin_YYYY_MM`.

- **Query intervals:** Users can query their Workers as often as needed, adjusting the call frequency.

- **Customization:** Workers let you combine their configured Keywords with additional boolean / Lucene queries through the `q=` parameter, and bound time ranges with `ts` and `tsi`.

### Example

A financial institution wants to follow what its direct competitors post on LinkedIn. It creates a Worker with the company-page slugs of those competitors. As new posts are indexed, the Worker returns them, allowing analysis of their frequency, topics and interaction level.

### Benefits of using Workers in TrawlingWeb

- **Efficiency:** They automate searching and monitoring on LinkedIn.
- **Scalability:** The number of Workers and Keywords can be adjusted to your needs and available credits.
- **Precision:** Combining Keywords with `q=` on each call yields highly relevant results.
