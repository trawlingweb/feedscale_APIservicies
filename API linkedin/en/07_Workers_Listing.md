# LinkedIn API - GET /workers method

Returns the Workers configured by the user and their data.

# GET parameters

```
https://linkedin.trawlingweb.com/workers/?token={APIKEY}
```

## PATH parameters:

| Element  | Description                          |
| :------- | :----------------------------------- |
| protocol | Either **http** or **https**         |
| domain   | API address linkedin.trawlingweb.com |
| method   | workers                              |

## QUERY parameters:

| Parameter | Description                                   | Default        | Example         |
| :-------- | :-------------------------------------------- | :------------- | :-------------- |
| token     | Customer's APIKEY for the TrawlingWeb system. | Required value | ?token={APIKEY} |

# Output - RESPONSE

## Data for each Worker

| Field       | Description                                                     |  Type   |    Format    |
| ----------- | --------------------------------------------------------------- | :-----: | :----------: |
| id          | Worker identifier                                               | String  |              |
| type        | Worker type (`linkedin`)                                        | String  |              |
| subtype     | Subtype: `profiles` (people) or `pages` (company pages)         | String  |              |
| description | User-defined description                                        | String  |              |
| words       | Search words (array)                                            | Array   |              |
| created_at  | Worker creation date                                            | Date    | ISO 8601-UTC |
| status      | Worker activity status ( 1 running , 0 stopped )                | Integer |              |

## General data

| Field       | Description                  |  Type   |
| ----------- | ---------------------------- | :-----: |
| workersLeft | Number of Workers available  | Integer |
| limit       | Maximum number of Workers    | Integer |

## JSON response example:

```json
{
  "response": {
    "workers": [
      {
        "id": "...",
        "type": "linkedin",
        "subtype": "pages",
        "description": "Banking competitors",
        "words": ["itau-uruguay", "ueno-paraguay"],
        "counter": 0,
        "created_at": "...",
        "status": 1
      }
    ],
    "workersLeft": 10,
    "limit": 20
  }
}
```

If the token is invalid, the response contains `{"response": {"error": "No valid token"}}`.

# Contact
If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
