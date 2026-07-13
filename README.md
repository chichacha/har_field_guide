# HAR Field Guide

A practical guide to reading and navigating HAR files in R and Python.

HAR files are JSON archives of browser network activity. They are useful for discovering API calls, inspecting request and response payloads, and understanding how web applications retrieve data behind the scenes.

The main challenge is usually not reading the file. It is understanding the nested structure.

The core rule is:

```text
Object → extract fields into columns
Array → expand items into rows
JSON stored as text → parse it first
```

This repository includes examples for:

* reading HAR files
* creating one row per network request
* extracting request and response fields
* parsing nested response JSON
* expanding arrays such as Salesforce Aura `actions`
* comparing equivalent workflows in R and Python

