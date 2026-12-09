# LinkedIn API - GET /posts method

Returns processed results for each configured LinkedIn Worker, or runs a boolean search across all of the customer's Workers.
Time delimiters can bound the returned content, and additional boolean queries can be added with `q=`.

# GET parameters

Querying a Worker's results:

```
https://linkedin.trawlingweb.com/posts/{WORKERID}?token={APIKEY}&ts=1518472804000&tsi=1524818189854
```

Boolean search across all the customer's Workers (`q` required):

```
https://linkedin.trawlingweb.com/posts/?token={APIKEY}&q=unicef
```

## PATH parameters

| Element  | Description                                                        |
| :------- | :----------------------------------------------------------------- |
| protocol | Either **http** or **https**                                       |
| domain   | API address linkedin.trawlingweb.com                               |
| method   | posts                                                              |
| workerid | WORKERID of the Worker to query. Omitted in the global search.     |

## QUERY parameters

| Parameter | Description                                                      | Default                                    | Example            |
| :-------- | :--------------------------------------------------------------- | :----------------------------------------- | :----------------- |
| token     | Customer's APIKEY for the TrawlingWeb system.                    | Required value                             | ?token={APIKEY}    |
| q         | Additional boolean / Lucene query. Required without a WORKERID.  | Empty                                      | &q=crisis          |
| ts        | Start time delimiter. Unix Time in milliseconds                  | 1 month before the request                 | &ts=1518472804000  |
| tsi       | End time delimiter. Unix Time in milliseconds                    | Request time                               | &tsi=1524818189854 |
| size      | Maximum number of results per response                           | 500 (maximum; smaller values are honored)  | &size=50           |

> Note: `ts` and `tsi` refer to the capture date (`crawled`) and cannot go back more than 1 month from the current date (an earlier `ts` is replaced by that limit). If `ts > tsi` the API returns the error `The time params is out ouf range`.

# Output - RESPONSE

## Post data

| Field          | Description                                                           | Searchable | Sortable |  Type   | Format                         |
| -------------- | --------------------------------------------------------------------- | :--------: | :------: | :-----: | :----------------------------: |
| id             | Identifier assigned by Trawlingweb to each post                       |     No     |    No    | String  |                                |
| post_id        | Post ID on LinkedIn                                                   |     No     |    No    | String  |                                |
| url            | Public URL of the post                                                |     No     |    No    | String  |                                |
| text           | Post text                                                             |    Yes     |    No    | String  |                                |
| published      | Publication date                                                      |     No     |   Yes    | Date    | ISO 8601-UTC                   |
| crawled        | Date and time the post was indexed                                    |     No     |   Yes    | Integer | UNIX timestamp in milliseconds |
| type           | Content type: `post` or `photo`                                       |     No     |    No    | String  |                                |
| media_type     | `Photo` when the post includes an image; `null` otherwise             |     No     |    No    | String  |                                |
| media_url      | URL of the media resource                                             |     No     |    No    | String  |                                |
| content_type   | `post` or `article` (long-form article)                               |     No     |    No    | String  |                                |
| text_truncated | `true` if the post text is truncated                                  |     No     |    No    | Boolean |                                |
| entities_url   | URLs present in the text (string containing a JSON array)             |     No     |    No    | String  |                                |
| subtype        | Origin: `profiles` (person) or `pages` (company page)                 |     No     |    No    | String  |                                |
| language       | Language (may be empty; enriched later)                               |     No     |    No    | String  |                                |

## Author data

| Field             | Description                                                                        | Searchable | Sortable |  Type   |
| ----------------- | ---------------------------------------------------------------------------------- | :--------: | :------: | :-----: |
| user_name         | Technical identifier (slug) of the profile or page, e.g. `itau-uruguay`            |    Yes     |    No    | String  |
| user_screen_name  | Display name of the profile or page                                                |    Yes     |    No    | String  |
| user_url          | Public URL of the profile or page                                                  |     No     |    No    | String  |
| user_icon         | Avatar URL                                                                         |     No     |    No    | String  |
| user_followers    | Followers (only available for company pages; 0 for personal profiles)              |     No     |    No    | Integer |

## Interaction metrics

| Field         | Description                                      |  Type   |
| ------------- | ------------------------------------------------ | :-----: |
| reactions_num | Total reactions (main metric on LinkedIn)        | Integer |
| comments_num  | Number of comments                               | Integer |

> Other interaction counters shared with the rest of the networks (`likes_num`, `shares_num`, `love_num`, etc.) are always returned as 0 on LinkedIn.

## Request data

| Field        | Description                                                         |  Type   |
| :----------- | :------------------------------------------------------------------ | :-----: |
| totalResults | Total results found by the query                                    | Integer |
| restResults  | Results remaining after this page                                   | Integer |
| next         | URL to continue pagination (only when `restResults` > 0)            | String  |

## JSON response example:

```json
{
  "response": {
    "data": [
      {
        "id": "...",
        "post_id": "...",
        "url": "https://www.linkedin.com/posts/...",
        "text": "...",
        "user_name": "itau-uruguay",
        "user_screen_name": "Itaú Uruguay",
        "user_url": "https://www.linkedin.com/company/itau-uruguay",
        "subtype": "pages",
        "type": "post",
        "content_type": "post",
        "text_truncated": false,
        "reactions_num": 120,
        "comments_num": 8,
        "published": "2026-09-03T11:00:04.000Z",
        "crawled": 1788433229465
      }
    ],
    "totalResults": 1234,
    "restResults": 734,
    "next": "https://linkedin.trawlingweb.com/posts/{WORKERID}?token={APIKEY}&ts=...&tsi=..."
  }
}
```

## Errors

| Response                                   | Meaning                                                        |
| :----------------------------------------- | :------------------------------------------------------------- |
| `{"error": "No params"}` (400)             | Missing `token`, `WORKERID` (or `q` in the global search)      |
| `{"error": "bad_words_syntax"}`            | The Worker's words do not produce a valid query                |
| `{"error": "search_failed"}`               | Search engine error; retry later                               |
| `{"error": "No valid token"}`              | Invalid token                                                  |
| `{"error": "No workers with this ID"}`     | The Worker does not exist or does not belong to the token      |

# Contact
If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
