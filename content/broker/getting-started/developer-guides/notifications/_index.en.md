---
title: Notifications in Altinn 3 Broker
linktitle: Notifications
description: How to get started with notifications in Altinn 3 Broker, for developers
tags: [Broker, guide, events]
toc: true
weight: 40
---

{{<children />}}

To use notifications in a broker service, you add a notification order when you create a file transfer.
The notification is sent 5 minutes after the file transfer's publication time. If the publication time is in the past, the notification is sent 5 minutes after the current time.
If a reminder is activated, the reminder is sent after 7 days.

In the test and staging environments, the reminder is sent after 1 day.
{{% notice info %}}
Note: The reminder interval in the test and staging environments is currently set to 1 day due to limitations in the notification service. This is a temporary change, and work is in progress to restore the previous 1-hour interval.
{{% /notice %}}

Notifications can be sent via either email or SMS. While email does not have a time window, SMS notifications are sent between 9:00 AM and 5:00 PM.
If the sending time falls outside this window, the notification is sent the following day if the file has not been downloaded in the meantime.
{{% notice warning %}}
In the test environment, you can only send SMS notifications to whitelisted phone numbers.  
Send an email to [tjenesteeier@altinn.no](mailto:tjenesteeier@altinn.no?subject=Whitelist%20phone%20number) with the phone number that needs to be whitelisted.
{{% /notice %}}

To order a notification, add the following when you initialise a file transfer:

```json
{
  "fileName": string,
  "resourceId": string,
  "sendersFileTransferReference": string?,
  "sender": string,
  "recipients": [string],
  "propertyList": { string: string }?,
  "checksum": string?,
  "checksumAlgorithm": "MD5" | "SHA256",
  "disableVirusScan": boolean?,
  "notification": {
    "sendReminder": boolean,
    "customRecipients": [
      {
        "emailAddress": string?,
        "mobileNumber": string?,
        "relatedOrganizationNumber": string?
      }
    ]
  }
}
```

## Notification channels

Notifications created through Altinn Broker use the notification channel EmailPreferred for the main notification and EmailAndSms for the reminder.

- **EmailPreferred:** Uses email as the main communication channel, and SMS as a fallback if email is not available.
- **EmailAndSms:** Sends both an email and an SMS to the recipient at the same time.

## Errors when ordering notifications

If there is no contact information for a recipient, the file transfer is still published as planned.
You can see information about the notification by retrieving the details of the specific file transfer, or in the Broker user interface.

## Optional notification recipients

When you initialise a file transfer with notifications enabled, the notification is sent to the recipient organisation's registered notification address.
You can also use optional notification recipients, who are not necessarily recipients of the file transfer.
In practice, this means that optional recipients receive notifications **in addition to** the original recipient.

This is achieved by using the `customRecipients` field under `notification` to specify multiple recipients:

```json
{
  "notification": {
    ...,
    "customRecipients": [
      {
        "organizationNumber": "string",
        "nationalIdentityNumber": "string",
        "relatedOrganizationNumber": "string"
      },
      {
        "mobileNumber": "string",
        "emailAddress": "string",
        "relatedOrganizationNumber": "string"
      }
    ]
  }
}
```

**Note**: Notifications are sent to both the default recipient AND all optional recipients listed above.

### Validation rules for optional recipients

The following validation rules apply when you use optional recipients:

1. **Additional recipients**: Optional recipients receive notifications **in addition to** the default recipient, not instead of them.

2. **Only one identifier required**: Each optional recipient must have exactly one identifier field filled in:
   - `emailAddress` (for direct email notifications)
   - `mobileNumber` (for direct SMS notifications)

3. **Linked to a file transfer recipient**: An optional recipient must be notified on behalf of one of the organisations that are recipients of the file transfer.

4. **Format validation**:
   - **Email addresses**: Must be in a valid email format (e.g. `user@example.com`)
   - **Mobile numbers**: Must follow the E.164 standard and be valid phone numbers. They can start with `+` or `00` for international format. Norwegian numbers starting with 4 or 9 automatically get the `+47` prefix if no country code is provided.
