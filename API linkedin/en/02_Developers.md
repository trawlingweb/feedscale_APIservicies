# LinkedIn API - Things every developer should know

## Data Integrity

Data integrity refers to the accuracy, consistency and reliability of data over time. To guarantee the integrity of the data served by our API, Trawlingweb applies these practices:

* **Continuous verification**: Data is verified continuously during analysis to ensure accuracy and consistency.
* **Deduplication**: Each post is identified from its URL and its text content, so the same post does not appear duplicated in results.
* **Regular updates**: Data is updated regularly to reflect the most recent and relevant information.
* **Source maintenance**: The indexed profiles and pages are maintained periodically.

## REST API

`linkedin.trawlingweb.com` is a REST API. Although the data is meant to be consumed as a stream, you must call the API continuously to receive batches of data.

## Authentication

Authentication is confirmed through a unique access token included in the API call URL, together with the id of the Worker to ingest.
You can find your access token and Worker ids in the control panel.

## Output formats

| Format | Description                |
| ------ | :------------------------- |
| JSON   | JavaScript Object Notation |

## HTTP / HTTPS support

`linkedin.trawlingweb.com` supports HTTPS (SSL) endpoint calls. Always using HTTPS is recommended.

## GET requests

You can call the API using GET requests. For very long calls, split them into several shorter queries (use `ts` and `tsi` to bound time ranges).

## HTTP status codes

| Code | Description                                  |
| ---- | :------------------------------------------- |
| 200  | Success!                                     |
| 400  | Missing parameters or malformed query        |
| 404  | Resource not found                           |
| 500  | The query could not be executed              |
| 503  | Service temporarily unavailable              |

NOTE: Error details are explained in the response body. Some query errors (for example `bad_words_syntax` or `No valid token`) are returned in the response body with the `error` field.

# Contact
If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
