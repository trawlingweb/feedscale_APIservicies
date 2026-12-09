# LinkedIn API - GET /delete method

If a Worker is no longer useful, you can delete it and free room to create a new one.

# GET parameters

```
https://linkedin.trawlingweb.com/delete/{WORKERID}?token={APIKEY}
```

> Note: the endpoint also accepts the HTTP **DELETE** method with the same structure.

## PATH parameters:

| Element  | Description                          |
| :------- | :----------------------------------- |
| protocol | Either **http** or **https**         |
| domain   | API address linkedin.trawlingweb.com |
| method   | delete                               |
| id       | Identifier of the Worker to delete   |

## QUERY parameters:

| Parameter | Description                                   | Default        | Example         |
| :-------- | :-------------------------------------------- | :------------- | :-------------- |
| token     | Customer's APIKEY for the TrawlingWeb system. | Required value | ?token={APIKEY} |

# Output - RESPONSE

## Status 200

| Field  | Description                      |  Type  |
| ------ | -------------------------------- | :----: |
| worker | Identifier of the deleted Worker | String |
| msg    | Message indicating success       | String |

```json
{
  "response": {
    "worker": "...",
    "msg": "deleted"
  }
}
```

## Status 400

```json
{
  "error": "..."
}
```

# Editing Workers

The LinkedIn API has no edit method. To change a Worker's words, delete it and create it again with [POST /create](04_Workers_Creation.md).

# Worker characteristics

Indexed data is stored in monthly indices `linkedin_YYYY_MM`. Deleting a Worker destroys its configuration; results can no longer be queried through it. After deletion, the available Worker counter is freed so another can be created.

# Contact
If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
