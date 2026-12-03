---
title: Send Condition
description: "Altinn Notifications offers a feature called Send Condition,
which allows you to create notification orders that are sent to recipients only when a specified condition is met."
linktitle: Send Condition
tags: [notifications, send conditions]
weight: 30
---

## Introduction

The Send Condition feature enables you to create a notification order that will only be sent to recipient(s)
if a specified condition is met. You can choose to send the notification immediately or schedule it for a future date.

### Example Use Case

A common use case is setting reminders, where a notification is sent only
if a user has not completed a specific action. With the send condition,
both the initial notification requesting the action and the reminder notification can be ordered at the same time with different send dates.

### Condition Evaluation

A send condition is evaluated as either **true** or **false**, and it is considered **true** when the condition for sending the notification is met.

The condition is evaluated separately for each notification, at the time the notification is about to be sent.
This means that the condition endpoint is called when the notification is picked up for sending, not when the order is registered or processed.
For notifications with the `Daytime` sending time policy, this is when the send window is open.
An order with several recipients can therefore result in several calls to the condition endpoint, and the outcome can differ between notifications in the same order.

- If the condition is **true**, the notification is sent.
- If the condition is **false**, the notification is not sent and gets the final status `Email_SendConditionNotMet` or `SMS_SendConditionNotMet`.
  See [Status values]({{< relref "/notifications/reference/notification-status" >}}).
- If the condition could not be evaluated, the notification is retried once. See [Inconclusive condition check](#inconclusive-condition-check).

## Condition Endpoint

The send condition is checked by the application through the condition endpoint
specified in the notification order. Below is an example of a notification order request with the condition endpoint:

```json {linenos=false,hl_lines="11"}
{
  "subject": "Reminder to complete task",
  "sendersReference": "application:qwerty",
  "requestedSendTime": "2024-07-24T12:00:00Z",
  "body": "Reminder to complete application by 31.07. Kind regards, service owner",
  "recipients": [
    {
      "emailAddress": "recipient@domain.com"
    }
  ],
  "conditionEndpoint": "https://serviceowner.com/application/qwerty/reminderRequired"
}
```

### Request

The API client in Altinn Notifications will send a GET request to the provided endpoint with a bearer token.
The token will be a Maskinporten token that includes Digitaliseringsdirektoratet's organization number as part of
the consumer claim, along with the scope `altinn:system/notifications.condition.check`.

- **Method:** GET
- **Headers:**
  - `Authorization: Bearer <maskinporten_token>`
  - `Content-Type: application/json`
- **URL Parameters:** None

#### Example Request

```http
GET /application/qwerty/reminderRequired HTTP/1.1
Host: serviceowner.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI...
Content-Type: application/json
```

#### Example Decoded Token 

Here is an example displaying some of the claims in a decoded Maskinporten token from Altinn Notifications:

```json
{
  "scope": "altinn:system/notifications.condition.check",
  "iss": "https://maskinporten.no/",  
  "consumer": {
    "authority": "iso6523-actorid-upis",
    "ID": "0192:991825827"
  }
}
```
- scope: Specifies the scope of the token. This will always be  `altinn:system/notifications.condition.check`
- iss: Specifies the issuer of the token.
  - Production: _https://maskinporten.no/_ 
  - Test: _https://test.maskinporten.no/_ 
- consumer: Specifies the consumer information. ID will always be `0192:991825827`, representing Digdir.


### Response

After evaluating the condition specified in the request,
the endpoint should respond with a JSON object indicating whether the notification should be sent.
The response code must be 200 OK, regardless of whether the condition is met.

Any other status code, or no response from the endpoint, means that the condition check is inconclusive.
See [Inconclusive condition check](#inconclusive-condition-check).

#### Example Response

```json
{
  "sendNotification": true
}
```

- sendNotification: A boolean value (true or false) indicating whether the notification should be sent (true) or not (false).

### Inconclusive condition check

A condition check is inconclusive when the endpoint does not respond with `200 OK` and a valid response, for example because it is unavailable or returns an error.
Altinn Notifications then handles the notification as follows:

1. The notification is not sent, and its status is shown as `Email_Sending` or `SMS_Sending` while it waits for a new attempt.
2. After about 90 seconds (the default delay), the condition endpoint is called again for the same notification.
   The retry only happens if the notification has not expired.
3. If the second attempt also fails, the condition is treated as **met** and the notification is sent.
   An unavailable condition endpoint therefore does not hold back notifications, but it can cause notifications to be sent even though the condition would have stopped them.
4. If the second attempt returns a valid response, that response decides: `true` sends the notification and `false` prevents it.

The notification is retried only once. Make sure the condition endpoint is available and responds with `200 OK` when the condition is checked.
