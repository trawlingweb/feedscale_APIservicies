# LinkedIn API - POST /create method

Creates new Workers with their words.

# What is a Worker?

A Worker in TrawlingWeb is a user-configured entity that runs targeted searches over indexed LinkedIn posts using Keywords, based on the credits purchased (1 credit = 1 Keyword).

## Creating and configuring Workers

Users can create and define the search terms for each Worker directly in the dashboard ([https://dashboard.trawlingweb.com/workers](https://dashboard.trawlingweb.com/workers)) or through the API method. Once a Worker is created, it starts filtering the flow of indexed posts according to its keywords.

# POST parameters

Example query structure:

```
https://linkedin.trawlingweb.com/create/?token={APIKEY}
```

## PATH parameters:

| Element  | Description                                   |
| :------- | :-------------------------------------------- |
| protocol | Either **http** or **https**                  |
| domain   | API address linkedin.trawlingweb.com          |
| method   | create                                        |

## QUERY parameters:

| Parameter | Description                                        | Default        | Example         |
| :-------- | :------------------------------------------------- | :------------- | :-------------- |
| token     | Customer's APIKEY for the TrawlingWeb system.      | Required value | ?token={APIKEY} |

## BODY parameters:

| Parameter   | Description                       | Default        | Limits                                          |
| :---------- | :-------------------------------- | :------------- | :---------------------------------------------- |
| description | Description of the Worker.        | Required value | Text string                                     |
| words       | Search words.                     | Required value | Number of words must not exceed the agreed limit |

### Structure of the words parameter

`words` must be sent as a **JSON array** of strings, where each element is one Keyword.

**Validation rules for each word:**

* Minimum **4 characters**.
* Only letters (A-Z, a-z, ñ, ç), digits, spaces and the characters `# @ _ . -` are allowed.
* A word containing other characters (for example quotes or parentheses) is rejected with the error `This word contains invalid characters`.

### JSON body example:

```json
{
    "description": "Banking competitors",
    "words": [
        "itau-uruguay",
        "ueno-paraguay"
    ]
}
```

This example creates the Worker with 2 Keywords. Each element of `words` consumes 1 credit.

# Output - RESPONSE

## Status 200 - Returned data

| Field  | Description                      |  Type  |
| ------ | -------------------------------- | :----: |
| worker | Identifier of the created Worker | String |
| msg    | Message indicating success       | String |

```json
{
  "response": {
    "worker": "...",
    "msg": "created"
  }
}
```

## Status 400 - Returned data

| Field | Description       |  Type  |
| ----- | ----------------- | :----: |
| error | Error description | String |

```json
{
  "error": "..."
}
```

Common errors: `No params` (missing `token`, `description` or `words`), a word with invalid characters, invalid token, or word limit exceeded.

# Contact
If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
