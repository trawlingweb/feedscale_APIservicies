# TWITTER API - Best Practices and Tips

To use the Twitter API, you need to call an endpoint URL with your private access token. You can generate your call URL in our Visual API Tester, accessible at [https://dashboard.trawlingweb.com/playground](https://dashboard.trawlingweb.com/playground).

## Example Call

The API call is constructed from the basic structure:

```
http://twitter.trawlingweb.com/posts/010101010101010101?token=0000000000000000000000000000&q=house
```


This structure includes:
- **Twitter API Subdomain**: `http://twitter.trawlingweb.com/`
* **IDworker**: `010101010101010101` example numeric ID of a worker necessary to use recovery keywords stored within a worker and created previously.
- **Access Token (API key)**: `token=0000000000000000000000000000` to validate usage.
- **Query (Q)**: `q=house` to execute the query (which in this case searches for results containing the word house).

This is the minimum structure to access the Twitter API, but from here you can use the parameters available in this documentation to refine and optimize the queries according to the user's needs.

## Example Output

Below is an example of output from an API call. This output includes information about the remaining results, the total number of results, and the URL to get the next results.

```
requestLeft 9999999
totalResults 295404987
restResults 295404887
next "http://twitter.trawlingweb.com/posts/010101010101010101?token=0000000000000000000000000000
```


## Using `published` and `crawled` Dates

TrawlingWeb provides two dates for each tweet: `published` (creation date) and `crawled` (indexing date). This is crucial as, when incorporating new sections, the system may detect as new tweets that were published days or even months ago.

It can also happen that Twitter modifies its system, which may cause the appearance of old tweets due to errors or SEO strategies. To avoid or control these occurrences, we advise clients to implement security rules in their systems.

### Tips for rules to ensure proper use of dates:

- **Date Filters**: Set filters to ignore tweets with very old creation dates.
- **Relevance Rules**: Create criteria that determine the relevance of tweets based on their creation and processing dates.
- **Change Monitoring**: Monitor changes in the Twitter system to adjust indexing and processing rules accordingly.
- **Alerts and Notifications**: Set up alerts to detect and notify the appearance of old tweets, allowing for manual review if necessary.

Implementing these measures helps our clients maintain the integrity and relevance of the data processed by TrawlingWeb.

## Pagination

Each request to the Twitter API returns a maximum of 100 tweets matching your query. However, there may be many more results that match your filter parameters. To consume all the data you must keep calling the URL given in the **next** parameter of each response, until the results run out.

The "next" URL already carries the `&ts` and `&tsi` values adjusted to where the previous page ended. Both are Unix timestamps in milliseconds and apply to the indexing date (`crawled`).

## Order and Date Range

The order of the results is **fixed**: oldest to newest by indexing date (`crawled`, ascending). The `sort` and `order` parameters do not exist; if you send them, they are ignored.

The `ts` and `tsi` parameters delimit the range over `crawled`:

* **`ts`** (start): cannot be earlier than **90 days** before the request. If you give an earlier date, or an invalid value, that 90-day limit is used **without returning an error**.
* **`tsi`** (end): defaults to the time of the request and cannot be in the future.
* If `ts` is later than `tsi`, the API returns the error `The time params is out ouf range`.

Example (tweets indexed between two dates):

`https://twitter.trawlingweb.com/posts/010101010101010101?token=0000000000000000000&q=obama&ts=1719784800000&tsi=1720130400000`

Because the order is ascending, the first page holds the oldest tweets of the range and "next" moves toward the most recent ones. If you only care about the latest data, narrow the range with a recent `ts` (for example, the last 48 hours).

## Number of Results

Each call returns 100 results by default. To receive fewer, use the `size=` parameter with a value **between 1 and 99**. Any other value (0, negative, 100 or higher) or leaving it out returns 100.

### Examples:
* Not using `size=`: returns at most 100 results if available.
* `size=1`: returns only one result per page, regardless of whether more results are available.
* `size=20`: returns at most 20 results per page, regardless of whether more results are available.

## Periodic Data Source Maintenance

Periodic maintenance of data sources is constant and essential at TrawlingWeb. It involves a comprehensive reevaluation of each source, often incorporating new sections to index content not previously indexed. Having the creation (`published`) and indexing (`crawled`) dates allows us to manage these updates efficiently.

When adding new data sources to our coverage, we frequently include their history by performing a deep initial indexing of all their sections. Again, the creation (`published`) and indexing (`crawled`) dates facilitate this process.

Certain sections of Twitter, in addition to chronological content, may display non-chronological content (such as highlighted or related tweets) that we also index.

### Considerations

* **Indexing Frequency**: The indexing frequency of a data source is determined by client needs, functional requirements, the number of tweets, and the publication frequency of the source.
* **Date Differentiation**: Clearly differentiating the indexing date (`crawled`) from the creation date (`published`) allows clients to decide which tweets to incorporate.
* **Content Delivery Philosophy**: Our philosophy is to deliver all processed tweets, leaving the decision on how to use this content to the clients.

### Delivered and Discarded Tweets

* **Delivered Tweets**: All processed tweets are delivered to the client.
* **Discarded Tweets**: Clients have the option to discard tweets according to their specific criteria and needs.

## Lucene Query Syntax

TrawlingWeb APIs allow queries that can contain boolean operators based on Lucene syntax, offering a powerful tool for performing complex and precise searches. The Lucene query syntax is designed to be intuitive and expressive.

In section 03_consultas you will find how to properly use boolean expressions and Lucene syntax.

---

# Contact

If you have any questions, need assistance, want to hire or expand your services, please contact us.

**Technical Support (SAT):**
* [Email SAT](mailto:support@trawlingweb.com)
* [Official Documentation](https://docs.trawlingweb.com)

**Administrative Support (SAC):**
* [Email SAC](mailto:gestion@trawlingweb.com)

**Sales Support:**
* [Email Sales](mailto:sales@trawlingweb.com)
