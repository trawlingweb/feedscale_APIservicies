# API Instagram - GET Method /post

Retrieves one or several **posts** by their identifier, in a single call. It is the natural complement of `GET /comments`: each comment carries the `parent_post_id` of the post it belongs to, and `GET /post` lets you fetch those posts without knowing which Worker captured them.

# GET Parameters

Sample query structure:

```
https://instagram.trawlingweb.com/post?token={APIKEY}&post_ids={ID1},{ID2},{ID3}
```

## Query Parameters

| Parameter | Description | Default | Example |
| :-------- | :---------- | :------ | :------ |
| token     | APIKEY of the client to access the TrawlingWeb system. | Required value | ?token={APIKEY} |
| post_ids  | Post identifiers, separated by commas. Up to **100** per call; repeated ids are counted once. Each id may only contain letters, digits and the characters `_ . : -` (max. 128). Typically taken from the `parent_post_id` field of `GET /comments` or the `id` field of `GET /posts`. | Required value | &post_ids=3893360753113419201,3893360753113419202 |

There are no `ts`/`tsi` parameters: the lookup is by identifier and is not limited to a time window.

> **Note — usage**: each call counts as one query in your usage, regardless of how many ids it carries. Group the ids to reduce the number of calls.

# Output Response - RESPONSE

| Field        | Description | Type |
| :----------- | :---------- | :--: |
| data         | Posts found, in the order you requested them. Each element has **the same structure** as the posts of `GET /posts/{WORKERID}` (see [05_Workers_Get_Results.md](./05_Workers_Get_Results.md)). | Array |
| notFound     | Ids of the request for which no post exists. | Array of String |
| totalResults | Number of posts returned in `data`. | Integer |

An id that does not exist is **not an error**: it goes to `notFound` and the rest are returned normally.

## Example response in JSON format:

```json
{
  "response": {
    "data": [
      { "id": "3893360753113419201", "post_id": "3893360753113419201", "...": "..." }
    ],
    "notFound": ["3893360753113419202"],
    "totalResults": 1
  }
}
```

## Errors

| HTTP | Meaning |
| :--: | :------ |
| 400  | Missing `token` or `post_ids`; an id with invalid characters; or more than 100 ids (the response includes `max`). The error message goes in the `error` field. |
| 400  | `No valid token`: the token does not exist or is not enabled for the Instagram API. |

# Contact

If you have any questions, need assistance, or want to contract or expand your services, please contact us.

**SAT (Technical Support):**
* [SAT Email](mailto:support@trawlingweb.com)
* [Official Documentation](https://docs.trawlingweb.com)

**SAC (Administrative Support):**
* [SAC Email](mailto:gestion@trawlingweb.com)

**Sales (Sales Support):**
* [Sales Email](mailto:sales@trawlingweb.com)
