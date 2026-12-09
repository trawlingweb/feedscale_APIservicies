# LinkedIn API - Best Practices and Tips

To use the LinkedIn API you must call an endpoint URL with your private access token. You can generate your call URL in our Visual API Tester, available at [https://dashboard.trawlingweb.com/playground](https://dashboard.trawlingweb.com/playground).

## Example call

```
https://linkedin.trawlingweb.com/posts/010101010101010101?token=0000000000000000000000000000&q=sustainability
```

* **Subdomain**: `https://linkedin.trawlingweb.com/`
* **Method**: `posts/`
* **Worker ID**: `010101010101010101` (ID of a previously created worker).
* **Access token (API key)**: `token=...`
* **Query (q)**: `q=sustainability` — searches, within the worker's universe, for posts containing that word.

From here you can use `ts`, `tsi` and `size` to refine the query.

## Pagination

Each request returns at most `size` results (500 cap). If there are more, the response includes `restResults` > 0 and a URL in **next** to continue. Keep calling `next` until it no longer appears.

```
totalResults  1234
restResults   734
next          "https://linkedin.trawlingweb.com/posts/{WORKERID}?token={APIKEY}&ts=1555327617000&tsi=1554076800000"
```

Results are sorted by capture date (`crawled`) ascending; `next` advances `ts` to the last capture received.

## Tips

* **Exact slugs**: use the slug as it appears in the LinkedIn URL (`linkedin.com/company/<slug>`). It is the most precise keyword.
* **Short ranges**: for historical loads, split the range into chunks with `ts`/`tsi` instead of one long call. The queryable history is 1 month.
* **Truncated text**: if `text_truncated` is `true`, the post text is incomplete; the post URL (`url`) leads to the full content.
* **Metrics**: the main interaction metric is `reactions_num`. `likes_num`, `shares_num` and the breakdown reactions (`love_num`, etc.) are always 0.
* **Profiles vs. pages**: `user_followers` is only reported for company pages (`subtype: pages`).
* **Avoid overly generic keywords**: minimum 4 characters, and no special characters (see [04_Workers_Creation](04_Workers_Creation.md)).

# Contact
If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
