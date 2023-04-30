### Querying for tests
To query for tests, send GET requests to the ``/tests``endpoint. The endpoint is quite flexible, so it felt like it 
needed its own guide.

The following is the Go model for the query format:

``` go
type TestQuery struct {
	IDs            []uint64         `json:"ids,omitempty"`
	Summaries      []string         `json:"summaries,omitempty"`
	Outcomes       []string         `json:"outcomes,omitempty"`
	Analyses       []string         `json:"analyses,omitempty"`
	Resolutions    []string         `json:"resolutions,omitempty"`
	CreatedBefore  *time.Time       `json:"createdBefore,omitempty"`
	CreatedAfter   *time.Time       `json:"createdAfter,omitempty"`
	ModifiedBefore *time.Time       `json:"modifiedBefore,omitempty"`
	ModifiedAfter  *time.Time       `json:"modifiedAfter,omitempty"`
	Docs           []map[string]any `json:"docs,omitempty"`
}
```

To simply return all tests (there is a default limit of 250):

```
GET /tests
Content-Type: application/json
```

Responses look like:

``` json
{
  "count": 55,
  "tests": [...]
}
```

Tests will be returned will be returned with the most recent tests firsts.

Test queries are paginated and URL parameters "offset" and "limit" can be used to interact.

```
GET /tests?limit=50&offset=5
Content-Type: application/json
```
``` json
{
    "count": 50,
    "tests": [...]
}
```

#### Querying for tests
Querying for tests can be done with the GET /tests endpoint. To send any query, what you first must do is encode your 
query payload in base64 and send it as a query string. This is for compliance with OpenAPI V3 and HTTP 1.1. 
There is an endpoint to encode a TestQuery payload for you:

```
POST /query
Content-Type: application/json
```
```json
{
  "resolutions": ["QuickFix", "TicketCreated"]
}
```

This will return a query string like the following:
```
"eyJyZXNvbHV0aW9ucyI6WyJRdWlja0ZpeCIsIlRpY2tldENyZWF0ZWQiXX0K"
```

You can now take this query and use it with the GET endpoint:

```
GET http://localhost:8080/tests?query=eyJyZXNvbHV0aW9ucyI6WyJRdWlja0ZpeCIsIlRpY2tldENyZWF0ZWQiXX0K
```
Response:
```json
{
  "count": 4,
  "tests": []
}
```

An FYI, you can use the same query to delete tests also:
```
DELETE http://localhost:8080/tests?query=eyJyZXNvbHV0aW9ucyI6WyJRdWlja0ZpeCIsIlRpY2tldENyZWF0ZWQiXX0K
```

Each filter option (with the exceptions of the time filters) take arrays as inputs.

**NOTE**: For simplicity, I will leave out the intermediate step of encoding a query for the rest of this guide.

Querying with multiple values in an array will be treated as a logical "OR". For example, if I wanted to query for all 
tests that resulted in a quick fix or a ticket creation, I can send the following request:

```
GET /tests
Content-Type: application/json
```
``` json
{
    "resolutions": ["QuickFix", "TicketCreated"]
}
```

Further, if I wanted to only return true positives from that, I can send:

```
GET /tests
Content-Type: application/json
```
``` json
{
    "analyses": ["TruePositive"]
    "resolutions": ["QuickFix", "TicketCreated"]
}
```

Combining multiple filter attributes treats the arrays as logical "AND"s.

Querying for dates must be done in UTC format:

```
GET /tests
Content-Type: application/json
```
``` json
{
    "createdBefore": "2023-04-24T03:11:25.906888Z"
}
```

Summaries are also a logical OR array, but they accept partial text matches and will use regex to find all tests with 
summaries that contain the values passed. 

For example, if I was looking for failed tests that mentioned "email" or "text message" in the summary, I can send the 
following query:

```
GET /tests
Content-Type: application/json
```
``` json
{
    "summaries": ["email", "text message"],
    "outcomes": ["Passed"]
}
```

Unstructured data can also be queried for. To handle this, partial structural matching is used.
It uses the Postgres "contains (@>)" operator. For more information, see: https://www.postgresql.org/docs/current/functions-json.html

If I was passing a dynamic attribute "type" to my test results and wanted the query to return only "UI" or
"integration" tests, I can format my query like so:

```
GET /tests
Content-Type: application/json
```
``` json
{
    "docs": [
        {"type": "UI"},
        {"type": "integration"}
    ]
}
```

The dynamic filtering is powerful and can partially match arrays and deeply nested structures.