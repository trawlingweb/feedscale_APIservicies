
# Trawlingweb.com LinkedIn API

Welcome to the Trawlingweb.com LinkedIn API documentation. Our API provides access to a repository of structured data from **public posts by LinkedIn profiles and company pages**. Our systems capture, process and structure this information for on-demand querying, offering an effective, tailored solution for monitoring public presence on LinkedIn.

## Main Features:

- **Credit-plan pricing**: The service is contracted through credit plans redeemable as a number of keywords, where 1 credit = 1 keyword. Customers choose how many credits to purchase, which lets them create and monitor keywords within LinkedIn.

* **Keywords**: A Keyword is a search term configured inside a "worker". The number of Keywords you can register depends on the credits you have purchased (1 credit = 1 Keyword). On LinkedIn, keywords are mainly **profile or company-page identifiers (slugs)**, as they appear in the public URL (`linkedin.com/in/<slug>` or `linkedin.com/company/<slug>`). Workers use these keywords to search the indexed posts and structure derived data, which is available for querying and download through the REST API. Workers therefore behave like a keyword list.

  Examples of keywords and the credits needed to create them:

| Word             | Number of items | Credits needed (c1) | Executable search                                                   |
| ---------------- | --------------- | ------------------- | ------------------------------------------------------------------- |
| itau-uruguay     | 1               | 1                   | Posts from (or containing) the account with that slug               |
| ueno-paraguay    | 1               | 1                   | Posts from (or containing) the account with that slug               |
| unicef           | 1               | 1                   | Exact term in the post text or in the account name                  |

<br>

- **Structured access to LinkedIn data**: Get public LinkedIn posts in an organized, accessible form for later analysis and processing.
- **Advanced analysis technology**: State-of-the-art systems ensure accurate, up-to-date analysis of the indexed information.
- **Storage and on-demand querying**: Processed data is stored in monthly indices (`linkedin_YYYY_MM`) for fast, flexible queries.
- **Versatility and optimization**: Combine the worker's keyword list with boolean / Lucene queries in the `q=` parameter to refine results without consuming extra credits.

### Benefits for Businesses:

- **Employer and corporate brand monitoring**: Follow what relevant companies and profiles publish on LinkedIn (competitors, customers, executives, institutions).
- **Sentiment and engagement analysis**: Each post includes interaction metrics (reactions and comments) to measure content impact.
- **Competitive intelligence**: Useful for communications, B2B marketing, reputation and public-affairs teams that need visibility into their sector's professional communication.

Our LinkedIn API is designed to be a powerful, versatile tool. We invite you to explore the documentation and see how to get the most out of our LinkedIn data capture and processing capabilities.

---

# Contact

If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
