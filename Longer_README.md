# Navigating HAR Files in R and Python

## 1. What is a HAR file?

A HAR file, or **HTTP Archive**, is a JSON file that records browser network activity.

It contains the requests made by a web page and the responses returned by the server.

Typical uses include:

* inspecting API calls
* finding request URLs and parameters
* reading response payloads
* debugging front-end behavior
* understanding undocumented web applications
* extracting data returned behind a user interface

A HAR file is deeply nested because each network call contains multiple related structures such as headers, cookies, request bodies, response bodies, and timing information.

---

# 2. Typical HAR structure

At a high level, a HAR file usually looks like this:

```text
HAR file
└── log
    ├── version
    ├── creator
    ├── pages
    └── entries
        ├── entry 1
        │   ├── startedDateTime
        │   ├── time
        │   ├── request
        │   │   ├── method
        │   │   ├── url
        │   │   ├── headers
        │   │   ├── queryString
        │   │   └── postData
        │   ├── response
        │   │   ├── status
        │   │   ├── headers
        │   │   └── content
        │   │       ├── size
        │   │       ├── mimeType
        │   │       ├── text
        │   │       └── encoding
        │   └── timings
        ├── entry 2
        └── entry 3
```

The most useful part is usually:

```text
log → entries
```

Each item inside `entries` represents one browser network request.

---

# 3. Important JSON concepts

HAR files contain three main types of JSON structures.

## Object

An object contains named fields.

```json
{
  "method": "GET",
  "url": "https://example.com/api"
}
```

In R, this usually becomes a named list.

In Python, this becomes a dictionary.

---

## Array

An array contains multiple items.

```json
[
  {"name": "Accept", "value": "application/json"},
  {"name": "User-Agent", "value": "Chrome"}
]
```

In R, this usually becomes a list.

In Python, this becomes a list.

Arrays often need to be converted into multiple rows.

---

## JSON stored as text

Sometimes a field contains JSON, but the field itself is only a character string.

```json
{
  "text": "{\"actions\":[{\"id\":\"1\",\"state\":\"SUCCESS\"}]}"
}
```

Before navigating into `actions`, the text must be parsed again.

This is common in Salesforce Aura responses.

---

# 4. Core mental model

Use this sequence when navigating nested HAR data:

```text
JSON file
  ↓ parse
nested objects and arrays
  ↓ select useful object
one HAR entry per row
  ↓ extract nested fields
request and response columns
  ↓ parse JSON text
response payload becomes structured data
  ↓ expand arrays
one row per action or result
```

The most important distinction is:

```text
Object → expand into columns
Array  → expand into rows
Text containing JSON → parse first
```

---

# 5. Read a HAR file in R

```r
library(jsonlite)

har <- fromJSON(
  "path/to/file.har",
  simplifyVector = FALSE
)

entries <- har$log$entries
```

`entries` is now a list.

Each element represents one network request.

Check the number of entries:

```r
length(entries)
```

Inspect the first entry:

```r
names(entries[[1]])
```

Inspect the first request:

```r
entries[[1]]$request
```

Inspect the first response:

```r
entries[[1]]$response
```

---

# 6. Create one row per HAR entry in R

```r
library(tibble)

har_entries <- tibble(
  entry_id = seq_along(entries),
  entry = entries
)
```

This creates a table with one row per network call.

```text
entry_id | entry
---------|-------------------
1        | nested HAR object
2        | nested HAR object
3        | nested HAR object
```

The `entry` column is a list-column.

---

# 7. R cheat sheet for nested data

## `hoist()`

Use `hoist()` to pull selected fields out of a nested object.

```r
library(tidyr)

har_entries |>
  hoist(
    entry,
    started_datetime = "startedDateTime",
    time_ms = "time",
    request = "request",
    response = "response"
  )
```

Use `hoist()` when:

* the column contains an object
* you only want selected fields
* you want to avoid expanding everything

Mental model:

```text
Reach into object → lift selected fields into columns
```

---

## `unnest_wider()`

Use `unnest_wider()` to expand all fields in an object into columns.

```r
har_entries |>
  unnest_wider(entry)
```

For example:

```json
{
  "method": "GET",
  "url": "https://example.com",
  "httpVersion": "HTTP/2"
}
```

Becomes:

```text
method | url                 | httpVersion
GET    | https://example.com | HTTP/2
```

Use carefully because HAR objects can contain many deeply nested fields.

---

## `unnest_longer()`

Use `unnest_longer()` to expand an array into rows.

```r
har_actions |>
  unnest_longer(actions)
```

For example:

```json
[
  {"id": "1"},
  {"id": "2"}
]
```

Becomes:

```text
id
1
2
```

Mental model:

```text
Array elements → rows
```

---

## `map()`

Use `purrr::map()` to apply a function to every item in a list-column.

```r
library(purrr)

har_entries |>
  mutate(
    response_json = map(
      response_text,
      \(x) fromJSON(x, simplifyVector = FALSE)
    )
  )
```

This is useful when every row contains JSON text that must be parsed.

---

## `pluck()`

Use `pluck()` to safely navigate a known nested path.

```r
library(purrr)

pluck(entries, 1, "response", "content", "text")
```

Equivalent base R:

```r
entries[[1]]$response$content$text
```

`pluck()` is helpful when values may be missing.

```r
pluck(
  entries,
  1,
  "response",
  "content",
  "text",
  .default = NA_character_
)
```

---

## Base R extraction

Base R is useful when exploring one record manually.

```r
entries[[1]]$request$url
```

```r
entries[[1]]$response$status
```

```r
entries[[1]]$response$content$text
```

This is often the easiest way to understand the structure before building a pipeline.

---

# 8. Extract useful HAR fields in R

```r
library(dplyr)
library(tidyr)
library(tibble)

har_entries <- tibble(
  entry_id = seq_along(entries),
  entry = entries
) |>
  hoist(
    entry,
    started_datetime = "startedDateTime",
    time_ms = "time",
    request = "request",
    response = "response"
  ) |>
  hoist(
    request,
    method = "method",
    url = "url",
    request_headers = "headers",
    query_string = "queryString",
    post_data = "postData"
  ) |>
  hoist(
    response,
    status = "status",
    status_text = "statusText",
    response_headers = "headers",
    content = "content"
  ) |>
  hoist(
    content,
    mime_type = "mimeType",
    response_text = "text",
    encoding = "encoding",
    content_size = "size"
  )
```

Select the most useful columns:

```r
har_entries |>
  select(
    entry_id,
    started_datetime,
    method,
    status,
    url,
    mime_type,
    response_text
  )
```

---

# 9. Filter HAR requests in R

Filter by URL:

```r
har_entries |>
  filter(grepl("aura", url, ignore.case = TRUE))
```

Using `stringr`:

```r
library(stringr)

har_entries |>
  filter(str_detect(url, regex("aura", ignore_case = TRUE)))
```

Filter JSON responses:

```r
har_entries |>
  filter(str_detect(mime_type, "json"))
```

Filter successful requests:

```r
har_entries |>
  filter(status >= 200, status < 300)
```

Filter POST requests:

```r
har_entries |>
  filter(method == "POST")
```

---

# 10. Parse `response_text` in R

The `response_text` column is often plain text.

Even when it looks like JSON, it must be parsed before using `hoist()`.

```r
library(purrr)
library(jsonlite)

har_entries <- har_entries |>
  mutate(
    response_json = map(
      response_text,
      \(x) fromJSON(x, simplifyVector = FALSE)
    )
  )
```

Now `response_json` is a list-column containing structured JSON.

You can inspect one parsed response:

```r
har_entries$response_json[[1]]
```

Check its top-level fields:

```r
names(har_entries$response_json[[1]])
```

---

# 11. Safely parse imperfect JSON in R

Not every response is valid JSON.

Some responses may be:

* HTML
* JavaScript
* images
* empty strings
* compressed or encoded content
* malformed JSON
* error messages

Use `possibly()` to avoid stopping the entire pipeline:

```r
safe_from_json <- possibly(
  \(x) fromJSON(x, simplifyVector = FALSE),
  otherwise = NULL
)

har_entries <- har_entries |>
  mutate(
    response_json = map(response_text, safe_from_json)
  )
```

A stricter version:

```r
safe_from_json <- function(x) {
  if (is.null(x) || length(x) == 0 || is.na(x) || x == "") {
    return(NULL)
  }

  tryCatch(
    fromJSON(x, simplifyVector = FALSE),
    error = function(e) NULL
  )
}
```

---

# 12. Salesforce Aura response pattern

Salesforce Aura responses often contain an `actions` array.

A simplified structure may look like this:

```json
{
  "actions": [
    {
      "id": "1;a",
      "state": "SUCCESS",
      "returnValue": {
        "records": []
      }
    }
  ],
  "context": {},
  "perfSummary": {}
}
```

After parsing `response_text`, extract `actions`:

```r
aura_responses <- har_entries |>
  mutate(
    response_json = map(response_text, safe_from_json)
  ) |>
  hoist(
    response_json,
    actions = "actions",
    context = "context",
    perf_summary = "perfSummary"
  )
```

`actions` is an array, so convert it into rows:

```r
aura_actions <- aura_responses |>
  unnest_longer(actions)
```

Then extract fields from each action object:

```r
aura_actions <- aura_actions |>
  hoist(
    actions,
    action_id = "id",
    state = "state",
    return_value = "returnValue",
    errors = "error"
  )
```

The pattern is:

```text
response_text
  ↓ parse with fromJSON()
response_json object
  ↓ hoist()
actions array
  ↓ unnest_longer()
one row per action
  ↓ hoist()
action fields become columns
```

---

# 13. Double-encoded Salesforce Aura JSON

Some Salesforce responses contain JSON inside another JSON field.

Example:

```json
{
  "data": {
    "message": "{\"actions\":[{\"id\":\"1;a\",\"state\":\"SUCCESS\"}]}"
  }
}
```

The `message` field is still text.

It must be parsed a second time.

```r
aura_actions <- har_entries |>
  mutate(
    outer_json = map(response_text, safe_from_json)
  ) |>
  hoist(
    outer_json,
    data = "data"
  ) |>
  hoist(
    data,
    message_text = "message"
  ) |>
  mutate(
    message_json = map(message_text, safe_from_json)
  ) |>
  hoist(
    message_json,
    actions = "actions",
    context = "context",
    perf_summary = "perfSummary"
  ) |>
  unnest_longer(actions) |>
  hoist(
    actions,
    action_id = "id",
    descriptor = "descriptor",
    state = "state",
    return_value = "returnValue",
    errors = "error"
  )
```

This is known as double parsing:

```text
JSON file
  ↓ first parse
outer JSON
  ↓ extract JSON string
message_text
  ↓ second parse
inner JSON
  ↓ extract actions
```

---

# 14. Read a HAR file in Python

```python
import json

with open("path/to/file.har", "r", encoding="utf-8") as file:
    har = json.load(file)

entries = har["log"]["entries"]
```

Check the number of entries:

```python
len(entries)
```

Inspect the first entry:

```python
entries[0].keys()
```

Inspect the first URL:

```python
entries[0]["request"]["url"]
```

Inspect response text:

```python
entries[0]["response"]["content"].get("text")
```

---

# 15. Create one row per HAR entry in Python

The most direct approach is a list comprehension.

```python
rows = []

for entry_id, entry in enumerate(entries, start=1):
    rows.append({
        "entry_id": entry_id,
        "started_datetime": entry.get("startedDateTime"),
        "time_ms": entry.get("time"),
        "method": entry.get("request", {}).get("method"),
        "url": entry.get("request", {}).get("url"),
        "status": entry.get("response", {}).get("status"),
        "mime_type": (
            entry
            .get("response", {})
            .get("content", {})
            .get("mimeType")
        ),
        "response_text": (
            entry
            .get("response", {})
            .get("content", {})
            .get("text")
        )
    })
```

Convert to a pandas DataFrame:

```python
import pandas as pd

har_entries = pd.DataFrame(rows)
```

---

# 16. Python equivalent of R nested-data tools

There is not always a one-to-one equivalent, but the concepts are similar.

| Task                        | R                      | Python                           |
| --------------------------- | ---------------------- | -------------------------------- |
| Read JSON                   | `jsonlite::fromJSON()` | `json.load()` or `json.loads()`  |
| Extract nested field        | `hoist()`              | dictionary `.get()`              |
| Expand object into columns  | `unnest_wider()`       | `pd.json_normalize()`            |
| Expand array into rows      | `unnest_longer()`      | `explode()`                      |
| Apply function to each item | `purrr::map()`         | list comprehension or `.apply()` |
| Navigate nested path        | `purrr::pluck()`       | chained `.get()`                 |
| Parse JSON string           | `fromJSON(text)`       | `json.loads(text)`               |

---

# 17. `pd.json_normalize()` in Python

`pd.json_normalize()` expands nested dictionaries into columns.

```python
har_entries = pd.json_normalize(entries)
```

This creates columns such as:

```text
startedDateTime
time
request.method
request.url
response.status
response.content.mimeType
response.content.text
```

Select useful columns:

```python
har_entries = har_entries[
    [
        "startedDateTime",
        "time",
        "request.method",
        "request.url",
        "response.status",
        "response.content.mimeType",
        "response.content.text"
    ]
]
```

Rename them:

```python
har_entries = har_entries.rename(
    columns={
        "startedDateTime": "started_datetime",
        "time": "time_ms",
        "request.method": "method",
        "request.url": "url",
        "response.status": "status",
        "response.content.mimeType": "mime_type",
        "response.content.text": "response_text"
    }
)
```

`json_normalize()` is similar to recursively applying `unnest_wider()`.

Use it carefully because it can create many columns.

---

# 18. Parse `response_text` in Python

Use `json.loads()` when a string contains JSON.

```python
import json

parsed = json.loads(har_entries.loc[0, "response_text"])
```

Safely parse every row:

```python
def safe_json_loads(value):
    if not isinstance(value, str) or not value.strip():
        return None

    try:
        return json.loads(value)
    except json.JSONDecodeError:
        return None
```

Apply it:

```python
har_entries["response_json"] = (
    har_entries["response_text"]
    .apply(safe_json_loads)
)
```

---

# 19. Extract Aura actions in Python

```python
action_rows = []

for _, row in har_entries.iterrows():
    response_json = row["response_json"]

    if not isinstance(response_json, dict):
        continue

    actions = response_json.get("actions", [])

    for action in actions:
        action_rows.append({
            "url": row["url"],
            "action_id": action.get("id"),
            "descriptor": action.get("descriptor"),
            "state": action.get("state"),
            "return_value": action.get("returnValue"),
            "error": action.get("error")
        })

aura_actions = pd.DataFrame(action_rows)
```

This is conceptually equivalent to:

```r
hoist(response_json, actions = "actions") |>
  unnest_longer(actions) |>
  hoist(actions, ...)
```

---

# 20. Expand an array with `explode()` in Python

Suppose a DataFrame contains an `actions` column where each cell is a list.

```python
aura_responses = har_entries.copy()

aura_responses["actions"] = (
    aura_responses["response_json"]
    .apply(
        lambda x: x.get("actions", [])
        if isinstance(x, dict)
        else []
    )
)
```

Expand one action per row:

```python
aura_actions = aura_responses.explode(
    "actions",
    ignore_index=True
)
```

Expand the action dictionaries into columns:

```python
action_columns = pd.json_normalize(
    aura_actions["actions"]
)
```

Join them back:

```python
aura_actions = pd.concat(
    [
        aura_actions.drop(columns=["actions"]),
        action_columns
    ],
    axis=1
)
```

The Python pattern is:

```text
dictionary → json_normalize()
list       → explode()
JSON text  → json.loads()
```

---

# 21. Double-encoded Aura JSON in Python

```python
def parse_aura_message(response_text):
    outer = safe_json_loads(response_text)

    if not isinstance(outer, dict):
        return None

    data = outer.get("data", {})

    if not isinstance(data, dict):
        return None

    message_text = data.get("message")

    return safe_json_loads(message_text)
```

Apply it:

```python
har_entries["message_json"] = (
    har_entries["response_text"]
    .apply(parse_aura_message)
)
```

Extract actions:

```python
har_entries["actions"] = (
    har_entries["message_json"]
    .apply(
        lambda x: x.get("actions", [])
        if isinstance(x, dict)
        else []
    )
)
```

Expand:

```python
aura_actions = har_entries.explode(
    "actions",
    ignore_index=True
)
```

Normalize the action object:

```python
action_fields = pd.json_normalize(
    aura_actions["actions"]
)

aura_actions = pd.concat(
    [
        aura_actions.drop(columns=["actions"]),
        action_fields
    ],
    axis=1
)
```

---

# 22. Base navigation examples

## R

```r
entries[[1]]
```

```r
entries[[1]]$request$url
```

```r
entries[[1]]$response$status
```

```r
entries[[1]]$response$content$text
```

```r
names(entries[[1]]$response$content)
```

---

## Python

```python
entries[0]
```

```python
entries[0]["request"]["url"]
```

```python
entries[0]["response"]["status"]
```

```python
entries[0]["response"]["content"].get("text")
```

```python
entries[0]["response"]["content"].keys()
```

---

# 23. Practical troubleshooting

## Problem: `hoist()` does not work

Likely cause:

The value is still a character string rather than a parsed list.

Check:

```r
class(har_entries$response_text[[1]])
```

If it returns `"character"`, parse it first:

```r
fromJSON(
  har_entries$response_text[[1]],
  simplifyVector = FALSE
)
```

---

## Problem: `unnest_longer()` creates too many rows

Likely cause:

You expanded an array that has multiple items per request.

This is expected, but it changes the grain.

Before unnesting, decide what one row should represent:

```text
one row per HAR request
one row per action
one row per header
one row per returned record
```

Always track the original `entry_id`.

---

## Problem: rows multiply unexpectedly

This happens when multiple arrays are unnested.

For example:

```text
2 actions × 5 headers = 10 rows
```

Avoid unnesting unrelated arrays in the same table.

Create separate child tables instead:

```text
har_entries
har_request_headers
har_response_headers
har_actions
```

---

## Problem: missing `response_text`

Some responses do not include text.

Possible reasons include:

* binary content
* cached responses
* browser security limitations
* response body was not preserved
* content is stored using Base64 encoding

Check:

```r
har_entries |>
  count(encoding)
```

---

## Problem: response is Base64 encoded

HAR content may contain:

```json
{
  "text": "eyJhY3Rpb25zIjpbXX0=",
  "encoding": "base64"
}
```

In R:

```r
library(base64enc)

decoded_text <- rawToChar(
  base64decode(encoded_text)
)
```

In Python:

```python
import base64

decoded_text = base64.b64decode(
    encoded_text
).decode("utf-8")
```

Parse the decoded value afterward if it contains JSON.

---

# 24. Recommended workflow

Do not flatten the entire HAR immediately.

A safer workflow is:

## Step 1: Read the HAR

```r
har <- fromJSON(
  "file.har",
  simplifyVector = FALSE
)
```

## Step 2: Isolate entries

```r
entries <- har$log$entries
```

## Step 3: Create one row per request

```r
har_entries <- tibble(
  entry_id = seq_along(entries),
  entry = entries
)
```

## Step 4: Extract only useful metadata

```r
har_entries <- har_entries |>
  hoist(
    entry,
    request = "request",
    response = "response"
  )
```

## Step 5: Extract URL and response text

```r
har_entries <- har_entries |>
  hoist(
    request,
    method = "method",
    url = "url"
  ) |>
  hoist(
    response,
    status = "status",
    content = "content"
  ) |>
  hoist(
    content,
    mime_type = "mimeType",
    response_text = "text"
  )
```

## Step 6: Filter to relevant calls

```r
aura_calls <- har_entries |>
  filter(str_detect(url, "aura"))
```

## Step 7: Parse response JSON

```r
aura_calls <- aura_calls |>
  mutate(
    response_json = map(
      response_text,
      safe_from_json
    )
  )
```

## Step 8: Expand only the array you need

```r
aura_actions <- aura_calls |>
  hoist(
    response_json,
    actions = "actions"
  ) |>
  unnest_longer(actions)
```

---

# 25. Quick decision guide

Use this decision tree:

```text
What is the current value?

├── Character string containing JSON
│   └── Parse it
│       R: fromJSON()
│       Python: json.loads()
│
├── Object / named list / dictionary
│   └── Expand selected fields
│       R: hoist()
│       Python: .get()
│
├── Object and you want every field
│   └── Expand all fields
│       R: unnest_wider()
│       Python: pd.json_normalize()
│
└── Array / list of repeated items
    └── Create one row per item
        R: unnest_longer()
        Python: explode()
```

---

# 26. Compact cheat sheet

## R

```r
# Read JSON
fromJSON(text, simplifyVector = FALSE)

# Reach into a known object
x$field
pluck(x, "field", .default = NULL)

# Pull selected nested fields into columns
hoist(df, nested_col, new_col = "field")

# Expand an object into columns
unnest_wider(df, nested_col)

# Expand an array into rows
unnest_longer(df, array_col)

# Parse JSON text in every row
mutate(
  parsed = map(
    json_text,
    \(x) fromJSON(x, simplifyVector = FALSE)
  )
)
```

## Python

```python
# Read JSON file
json.load(file)

# Parse JSON text
json.loads(text)

# Reach into nested dictionaries
x.get("field")

# Expand dictionaries into columns
pd.json_normalize(data)

# Expand arrays into rows
df.explode("array_column")

# Parse JSON text in every row
df["parsed"] = df["json_text"].apply(safe_json_loads)
```

---

# 27. Final rule of thumb

When working with nested HAR data, always ask:

```text
Is this value:

1. an object,
2. an array,
3. or text containing JSON?
```

Then choose:

```text
Object → hoist or normalize
Array → unnest or explode
JSON text → parse first
```

That single distinction makes HAR files much easier to navigate.
