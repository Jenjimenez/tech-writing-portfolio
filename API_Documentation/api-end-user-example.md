---
title: "API reference: End User Schema API"
last_updated: 2026-10-14
---
# API reference: End User Schema API

<div class="intro-facts" markdown="1">
<div class="intro-col" markdown="1">

This is a fictionalized GuideFlow sample, based on documentation I wrote for a digital adoption platform while building and testing customer integrations with Postman. Developers needed to manage custom user fields without guessing at authentication, data types, or error handling. I documented authentication, data types, and errors first, then gave an example request and response for each endpoint, tested with curl and Postman. The result is a complete reference for the End User Schema API, with error tables and examples for every endpoint.

</div>
<div class="facts-col" markdown="1">

<p class="facts-title">At a glance</p>

<table class="facts-table">
<tr><th scope="row">Role</th><td>Author of the reference; fictional GuideFlow sample based on real work</td></tr>
<tr><th scope="row">Audience</th><td>Developers integrating their user data with GuideFlow</td></tr>
<tr><th scope="row">Scope</th><td>One REST API reference, three endpoints</td></tr>
<tr><th scope="row">Used for</th><td>Managing custom user fields in an account's end user schema</td></tr>
</table>

</div>
</div>

<p class="full-playbook-cta"><a href="#full-api-reference"><strong>Read the full API reference&nbsp;&rarr;</strong></a><span class="full-doc-sub">The complete reference, on this page. Selecting a section below opens it and jumps to that section.</span></p>

<div class="case-summary">
  <dl>
    <div><dt>Product and role</dt><dd>End User Schema API, a fictionalized GuideFlow sample based on real work. I wrote the reference.</dd></div>
    <div><dt>Challenge</dt><dd>Developers needed to manage custom user fields without guessing at auth, data types, or error handling.</dd></div>
    <div><dt>Approach</dt><dd>Documented authentication, data types, and errors first, then gave an example request and response for each endpoint, tested with curl and Postman.</dd></div>
    <div><dt>What I did</dt><dd>Wrote the full reference, including error tables and examples.</dd></div>
    <div><dt>Result</dt><dd>No usage outcome to claim for this sample. It shows API reference structure and accuracy, not a measured result.</dd></div>
    <div><dt>Tools</dt><dd>REST, JSON, curl, Postman</dd></div>
  </dl>
</div>

## Goal

Developers needed to manage custom user fields, such as role, department, or start date, without guessing at authentication, data types, or error handling. Good would look like a reference that answers the setup questions first, then gives a working example request and response for each endpoint.

## Action

{:.steps}
1. **Documented the setup first.**

   Covered the base URL, account ID, format, authentication, data types, status codes, and errors before any endpoint, so a developer does not hit an unknown while reading an example.
1. **Gave every endpoint an example request and response.**

   Wrote a curl example and a JSON example response for getting the schema, adding or updating fields, and getting a field by name, plus example errors for the cases a developer will actually hit.
1. **Tested the examples with curl and Postman.**

   Ran the requests as written so the examples show real responses, including the error bodies a developer sees when a field type is invalid or a field does not exist.

### Decisions worth naming

What I did not do was list the endpoints first and leave authentication and errors for later. The setup questions come first because a developer who cannot authenticate cannot use any endpoint.

<div class="excerpt-box" markdown="1">

<p class="evidence-label">Evidence · Excerpt 1 of 2</p>

### Errors

<table class="evidence-table">
<tr><th scope="row">Why this excerpt</th><td>a developer usually reads a reference because something went wrong, so the error section has to say what to build on and what will change.</td></tr>
<tr><th scope="row">What it shows</th><td>the error body format, with a worked example, and the rule to use <code>code</code> for logic and <code>message</code> for troubleshooting.</td></tr>
<tr><th scope="row">What it does not prove</th><td>that these are the only errors. Each endpoint section carries its own example errors.</td></tr>
</table>

<div class="excerpt-content" markdown="1">

When a request fails, the response body includes an error code and a message that explains what went wrong:

```json
{
  "error": {
    "code": "FIELD_LIMIT_EXCEEDED",
    "message": "An account can have up to 50 custom fields. This request would bring the total to 52."
  }
}
```

Use `code` to handle errors in your integration, and show or log `message` to help with troubleshooting. Messages can change over time, so don't build logic that depends on their exact wording.

</div>

[See the full errors section in the reference&nbsp;&rarr;](#errors)

</div>

<div class="excerpt-box" markdown="1">

<p class="evidence-label">Evidence · Excerpt 2 of 2</p>

### Add or update custom fields

<table class="evidence-table">
<tr><th scope="row">Why this excerpt</th><td>this endpoint shows the reference's hardest judgment call: one endpoint that both adds and updates, and a 50-field limit that shapes how developers use it.</td></tr>
<tr><th scope="row">What it shows</th><td>the PUT request, the field object table, the curl example, the response, and the 400 error for an unsupported type.</td></tr>
<tr><th scope="row">What it does not prove</th><td>that the examples cover every field type. They show the pattern, not an exhaustive list.</td></tr>
</table>

<div class="excerpt-content" markdown="1">

Adds one or more custom fields to the end user schema. If a field with the same name already exists, GuideFlow updates it instead, so you can use this endpoint for both tasks.

An account can have up to 50 custom fields.

```text
PUT /v1/accounts/{entId}/endUserSchema
```

**Path parameters**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `entId` | string | Yes | Your account ID. |

**Request body**

An array of field objects:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | Yes | The field name. Must be unique in the account. Use lowercase letters, numbers, and underscores. |
| `type` | string | Yes | One of the [data types](#data-types). |
| `description` | string | No | What the field is for. |

**Example request**

```bash
curl -X PUT https://api.example.com/v1/accounts/acme-123/endUserSchema \
  -H "x-guideflow-integration-key: YOUR_INTEGRATION_KEY" \
  -H "x-guideflow-user: admin@example.com" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "name": "department",
      "type": "string",
      "description": "Department the user works in."
    },
    {
      "name": "start_date",
      "type": "timestamp",
      "description": "First day of work."
    }
  ]'
```

**Example response**

`200 OK`

```json
{
  "updated": [
    {
      "name": "department",
      "type": "string",
      "description": "Department the user works in."
    },
    {
      "name": "start_date",
      "type": "timestamp",
      "description": "First day of work."
    }
  ],
  "customFieldCount": 4
}
```

**Example error**

`400 Bad Request`, returned when a field uses a type that isn't supported:

```json
{
  "error": {
    "code": "INVALID_FIELD_TYPE",
    "message": "Field 'start_date' has type 'date'. Use one of: boolean, double, string, timestamp, encrypted_string."
  }
}
```

</div>

[See the full endpoint in the reference&nbsp;&rarr;](#add-or-update-custom-fields)

</div>

## Result

The reference covers all three endpoints with example requests, responses, and errors, tested with curl and Postman. No usage outcome to claim for this sample: it shows API reference structure and accuracy, not a measured result.

## What I learned

An API reference is read backwards from the error. Developers arrive with a failure, so the error format and the setup questions have to come before the endpoints, and every example has to be one a developer can run as written.

## What's in the API reference

Selecting a section opens the full API reference below and jumps to that section.

<table class="contents-table">
<tr><th scope="row"><a href="#before-you-begin">Before you begin</a></th><td>Base URL, account ID, and JSON format.</td></tr>
<tr><th scope="row"><a href="#authentication">Authentication</a></th><td>The two headers every request needs.</td></tr>
<tr><th scope="row"><a href="#data-types">Data types</a></th><td>The five field types and their example values.</td></tr>
<tr><th scope="row"><a href="#status-codes">Status codes</a></th><td>What each code means, from 200 to 504.</td></tr>
<tr><th scope="row"><a href="#errors">Errors</a></th><td>The error body format and how to use it.</td></tr>
<tr><th scope="row"><a href="#get-the-end-user-schema">Get the end user schema</a></th><td>Returning every field in the account's schema.</td></tr>
<tr><th scope="row"><a href="#add-or-update-custom-fields">Add or update custom fields</a></th><td>Adding fields, or updating them if they exist.</td></tr>
<tr><th scope="row"><a href="#get-a-field-by-name">Get a field by name</a></th><td>Returning the details of one field.</td></tr>
</table>

## Full API reference

<details class="full-doc" markdown="1">
<summary><strong>Open the full API reference</strong><span class="full-doc-sub">The complete full api reference, expand to read it on this page.</span></summary>

<div class="full-doc-body" markdown="1">

> **About this sample**
>
> - **Type:** REST API reference
> - **Audience:** Developers integrating their user data with GuideFlow
> - **My role:** Documented the API while building and testing customer integrations with Postman
>
> This sample is based on documentation I wrote for a digital adoption platform. Product names, URLs, identifiers, and example data have been replaced with a fictional product, *GuideFlow*, to protect client and employer confidentiality. Example requests and responses are illustrative.

Use the End User Schema API to manage the custom fields that describe your users, such as their role, department, or start date. GuideFlow uses these fields to decide which users see which content.

With this API, you can:

- Get every field in your account's end user schema.
- Add custom fields or update existing ones.
- Get the details of a single field by name.

### Before you begin

- **Base URL:** All requests in this reference use `https://api.example.com`.
- **Account ID:** Each endpoint needs your account ID, called `entId`. You can find it on the GuideFlow dashboard under **Settings** > **Account**.
- **Format:** Requests and responses use JSON. For requests with a body, set the `Content-Type` header to `application/json`.

### Authentication

Every request needs two headers:

| Header | Value |
| --- | --- |
| `x-guideflow-integration-key` | Your API integration key. To create one, see "Generate an API integration key" in the GuideFlow Help Center. |
| `x-guideflow-user` | The email address of the GuideFlow user making the request. |

If either header is missing or invalid, the API returns `401 Unauthorized`.

<div class="callout callout-important">
<p class="callout-title">Important</p>
<p>Treat your integration key like a password. Don't commit it to source control or include it in client-side code.</p>
</div>

### Data types

Each custom field has one of the following types:

| Type | Description | Example value |
| --- | --- | --- |
| `boolean` | True or false. | `true` |
| `double` | A number, with or without decimals. | `20.78` |
| `string` | Text. | `"manager"` |
| `timestamp` | A date and time in ISO 8601 format. | `"2001-07-04T12:08:56.235-0700"` |
| `encrypted_string` | Text that GuideFlow stores encrypted. Use this type for sensitive values. | `"john.doe@example.com"` |

### Status codes

| Code | Meaning |
| --- | --- |
| `200 OK` | The request succeeded, and the response body contains the result. |
| `400 Bad Request` | The request body or parameters aren't valid. The response explains what to fix. |
| `401 Unauthorized` | The integration key or user header is missing or not valid. |
| `403 Forbidden` | The integration key doesn't have permission for this account or action. |
| `404 Not Found` | The account or field doesn't exist. |
| `429 Too Many Requests` | You sent too many requests in a short time. Wait, and then retry. |
| `500`, `502`, `503`, `504` | A server error occurred. These requests often succeed if you retry after a short wait. |

### Errors

When a request fails, the response body includes an error code and a message that explains what went wrong:

```json
{
  "error": {
    "code": "FIELD_LIMIT_EXCEEDED",
    "message": "An account can have up to 50 custom fields. This request would bring the total to 52."
  }
}
```

Use `code` to handle errors in your integration, and show or log `message` to help with troubleshooting. Messages can change over time, so don't build logic that depends on their exact wording.

### Get the end user schema

Returns every field in your account's end user schema, including the default fields that GuideFlow provides and any custom fields you've added.

```text
GET /v1/accounts/{entId}/endUserSchema
```

#### Path parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `entId` | string | Yes | Your account ID. |

#### Example request

```bash
curl https://api.example.com/v1/accounts/acme-123/endUserSchema \
  -H "x-guideflow-integration-key: YOUR_INTEGRATION_KEY" \
  -H "x-guideflow-user: admin@example.com"
```

#### Example response

`200 OK`

```json
{
  "defaultFields": [
    {
      "name": "user_id",
      "type": "string",
      "description": "Unique ID for the user."
    },
    {
      "name": "first_seen",
      "type": "timestamp",
      "description": "When GuideFlow first saw the user."
    }
  ],
  "customFields": [
    {
      "name": "employee_role",
      "type": "string",
      "description": "Job role of the user."
    },
    {
      "name": "is_new_hire",
      "type": "boolean",
      "description": "Whether the user started in the last 30 days."
    }
  ]
}
```

### Add or update custom fields

Adds one or more custom fields to the end user schema. If a field with the same name already exists, GuideFlow updates it instead, so you can use this endpoint for both tasks.

An account can have up to 50 custom fields.

```text
PUT /v1/accounts/{entId}/endUserSchema
```

#### Path parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `entId` | string | Yes | Your account ID. |

#### Request body

An array of field objects:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | Yes | The field name. Must be unique in the account. Use lowercase letters, numbers, and underscores. |
| `type` | string | Yes | One of the [data types](#data-types). |
| `description` | string | No | What the field is for. |

#### Example request

```bash
curl -X PUT https://api.example.com/v1/accounts/acme-123/endUserSchema \
  -H "x-guideflow-integration-key: YOUR_INTEGRATION_KEY" \
  -H "x-guideflow-user: admin@example.com" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "name": "department",
      "type": "string",
      "description": "Department the user works in."
    },
    {
      "name": "start_date",
      "type": "timestamp",
      "description": "First day of work."
    }
  ]'
```

#### Example response

`200 OK`

```json
{
  "updated": [
    {
      "name": "department",
      "type": "string",
      "description": "Department the user works in."
    },
    {
      "name": "start_date",
      "type": "timestamp",
      "description": "First day of work."
    }
  ],
  "customFieldCount": 4
}
```

#### Example error

`400 Bad Request`, returned when a field uses a type that isn't supported:

```json
{
  "error": {
    "code": "INVALID_FIELD_TYPE",
    "message": "Field 'start_date' has type 'date'. Use one of: boolean, double, string, timestamp, encrypted_string."
  }
}
```

### Get a field by name

Returns the details of one field in the end user schema.

```text
GET /v1/accounts/{entId}/endUserSchema/{fieldName}
```

#### Path parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `entId` | string | Yes | Your account ID. |
| `fieldName` | string | Yes | The name of the field to get. |

#### Example request

```bash
curl https://api.example.com/v1/accounts/acme-123/endUserSchema/department \
  -H "x-guideflow-integration-key: YOUR_INTEGRATION_KEY" \
  -H "x-guideflow-user: admin@example.com"
```

#### Example response

`200 OK`

```json
{
  "name": "department",
  "type": "string",
  "description": "Department the user works in.",
  "isDefault": false
}
```

#### Example error

`404 Not Found`, returned when the field doesn't exist:

```json
{
  "error": {
    "code": "FIELD_NOT_FOUND",
    "message": "No field named 'department' exists in this account's end user schema."
  }
}
```

</div>

</details>
