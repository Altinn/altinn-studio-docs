---
title: Authorisations and guardianship in services for private individuals
linktitle: Services for private individuals
description: How to build a service for private individuals where users can act on behalf of others, and how to use the service owner APIs to grant, request and check authorisations
toc: true
hidden: true
---

This guide is for service owners building services for private individuals. It explains how a logged-in private individual can use your service on behalf of another person, either as a guardian or through an authorisation. The guide shows how to

- set up your service in the Resource Registry
- connect to Altinn with Maskinporten
- grant and request authorisations on behalf of the user with the service owner API
- let users choose whom to represent, and check that they have access

We assume your service already uses ID-porten for login. All examples use the TT02 test environment (`platform.tt02.altinn.no`). In production, use `platform.altinn.no`.

## General information

A private individual can get the right to act on behalf of another person in three ways. Your service decides in its access rules (the policy) which of these grant access.

### Private individual (own access)

Everyone in the National Population Register has the **private individual** role, with the role code `priv`. The role gives people access to their own services. The role cannot be delegated, and Altinn retrieves it automatically from the National Population Register. If your service should be available to private individuals themselves, the access rules must grant access to the `priv` role.

Read more about [the private individual role and the access packages that come with it]({{< relref "/authorization/what-do-you-get/accesspackages/citizens/privatperson" >}}).

### Access packages for private individuals (authorisation)

An access package is a collection of services within an area, for example "Tax, duties, banking and insurance". A private individual can authorise another person by delegating an access package in Altinn. The recipient gets access to all services linked to the package.

Access packages for private individuals have URNs starting with `urn:altinn:accesspackage:innbygger-`. See the [overview of access packages for private individuals]({{< relref "/authorization/what-do-you-get/accesspackages/citizens" >}}).

Private individuals can also authorise access to a single service instead of a whole package.

### Guardianship

The County Governor (Statsforvalteren) establishes guardianships and decides what the guardian can do for the person under guardianship. Altinn retrieves guardianships from the Guardianship Register and turns them into access packages with URNs starting with `urn:altinn:accesspackage:vergemal-`, for example `urn:altinn:accesspackage:vergemal-husbanken-bostotte`.

Neither the person under guardianship, the guardian nor the service owner can grant or revoke guardianship authorisations in Altinn. Only the County Governor can. Your service therefore only needs to link to the right guardianship packages, and guardians get access automatically.

Read more about [how guardianship works in Altinn]({{< relref "/authorization/what-do-you-get/guardianship" >}}), and see the [list of all guardianship packages]({{< relref "/authorization/what-do-you-get/accesspackages/citizens/verger" >}}).

## Creating the service in the Resource Registry

Before Altinn can grant access to your service, you must register it as a resource in the Resource Registry and create access rules for it. The general procedure is described in [Create a resource in Resource Administration]({{< relref "/authorization/guides/resource-owner/create-resource-resource-admin" >}}). This section covers what is specific to services for private individuals.

### Make the resource delegable

If users or you as service owner should be able to grant authorisations for the service, the resource must be delegable (`delegable: true`).

### Grant access to the private individual role

Under **Emne** in the policy editor, select the **Privatperson** role. In the policy file the rule looks like this:

```xml
<xacml:Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
  <xacml:AttributeValue DataType="http://www.w3.org/2001/XMLSchema#string">priv</xacml:AttributeValue>
  <xacml:AttributeDesignator AttributeId="urn:altinn:rolecode"
    Category="urn:oasis:names:tc:xacml:1.0:subject-category:access-subject"
    DataType="http://www.w3.org/2001/XMLSchema#string" MustBePresent="false"/>
</xacml:Match>
```

### Grant access to access packages for private individuals

Under **Emne**, select the access package or packages that suit your service, for example **Støtte og tilskudd**. In the policy file, use `AttributeId="urn:altinn:accesspackage"` with the package URN as value.

### Grant access to guardianship packages

Under **Emne**, select the guardianship packages relevant to your service. If your service concerns housing allowance from Husbanken, for example, select **Husbanken – bostøtte** (`vergemal-husbanken-bostotte`).

Consider which actions the guardian should have. Often the guardian should be able to both read (`read`) and submit (`write`) on behalf of the person under guardianship.

## Connecting to Altinn with Maskinporten

All APIs in this guide require a Maskinporten token that your service obtains on its own behalf. To set up access:

1. Create a Maskinporten client in Samarbeidsportalen. Follow the guide [Create a Maskinporten client]({{< relref "/authorization/getting-started/maskinportenclient" >}}).
2. Request access to the scopes in the table below by emailing servicedesk@altinn.no.
3. Add the scopes to the Maskinporten client.

When you request a token from Maskinporten, you sign a JWT with the client's private key. Remember to include `kid` (key ID) in the JWT header, or Maskinporten will reject the request. You can request several scopes in the same token. Cache the token and reuse it until it is about to expire.

### Scopes

| Scope                                                     | Gives access to                                                                |
| --------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `altinn:accessmanagement/authorizedparties.resourceowner` | Retrieve whom a user can represent (party selection)                           |
| `altinn:authorization/authorize`                          | Check whether a user has access (authorisation lookup, PDP)                    |
| `altinn:serviceowner/delegations:accesspackage.write`     | Grant an authorisation for an access package                                   |
| `altinn:serviceowner/delegations:resource.write`          | Grant an authorisation for a single service, and retrieve the service's rights |
| `altinn:serviceowner/delegationrequests.write`            | Request an authorisation and withdraw a request                                |
| `altinn:serviceowner/delegationrequests.read`             | Retrieve the status of a request                                               |

### When you must exchange the token

The service owner API and the authorised parties API accept the Maskinporten token directly. The authorisation lookup (PDP), however, only accepts an Altinn token. Before calling PDP, exchange the Maskinporten token:

```http
GET https://platform.tt02.altinn.no/authentication/api/v1/exchange/maskinporten
Authorization: Bearer {maskinporten-token}
```

The response is an Altinn token in plain text, which you then use in the `Authorization` header.

## Granting and requesting authorisations with the service owner API

With the service owner API, your service can help users authorise another person without having to go into Altinn themselves. Use it when

- a user wants to give another person access to your service directly from the service
- a person wants to ask someone else for an authorisation, and you want to pass the request on to Altinn

The API has two parts:

- **Grant authorisation** creates the authorisation immediately. Your service is responsible for making sure the user actually wants to grant it, so you must show what will be granted and ask the user to confirm.
- **Request authorisation** creates a draft request. The user making the request must complete it in Altinn. Then the person who will grant the authorisation must approve it in Altinn.

You can only grant and request authorisations for access packages and resources that your organisation owns. See [Check that you are registered as owner of the resource](#check-that-you-are-registered-as-owner-of-the-resource).

The base address for all calls is `https://platform.tt02.altinn.no/accessmanagement/api/v1`. The full API description is in [Access Management Service Owner API]({{< relref "/api/accessmanagement/serviceownerOpenAPI" >}}).

Specify persons as URNs: `urn:altinn:person:identifier-no:{national identity number}`. The API also accepts `urn:altinn:organization:identifier-no:{orgnr}` and `urn:altinn:party:uuid:{partyUuid}`.

### Grant an authorisation for an access package

`POST /serviceowner/connections/accesspackages`, with scope `altinn:serviceowner/delegations:accesspackage.write`.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/connections/accesspackages
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "packageUrn": "urn:altinn:accesspackage:innbygger-stotte-tilskudd"
}
```

`from` is the person granting the authorisation, and `to` is the person receiving it. Both must be URNs. If you send only the national identity number, the API rejects the call. The response is `200 OK` with the new assignment.

To revoke the authorisation, send the same body to `POST /serviceowner/connections/accesspackages/revoke`.

### Grant an authorisation for a single service

With scope `altinn:serviceowner/delegations:resource.write`, you grant the authorisation in two steps:

1. Retrieve the service's rights with `GET /serviceowner/connections/resources/rights`.
2. Grant the authorisation with `POST /serviceowner/connections/resources`.

**Step 1: Retrieve the right keys**

An authorisation for a single service applies to one or more actions, such as `read` or `write`. The API does not want the action name, but a right key (a hash) for each action. Retrieve the keys like this:

```http
GET https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/connections/resources/rights?resource=digdir-altinn-autorisasjon-demo-tilgangsressurs
Authorization: Bearer {maskinporten-token}
```

```json
[
  {
    "key": "01c4d5677a5b1e2c...",
    "name": "Les",
    "resource": [
      {
        "type": "urn:altinn:resource",
        "value": "digdir-altinn-autorisasjon-demo-tilgangsressurs"
      }
    ],
    "action": {
      "type": "urn:oasis:names:tc:xacml:1.0:action:action-id",
      "value": "read"
    }
  }
]
```

Find the element where `action.value` is the action you want to grant, and use its `key`.

**Step 2: Grant the authorisation**

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/connections/resources
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "resource": "digdir-altinn-autorisasjon-demo-tilgangsressurs",
  "rightKeys": {
    "directRightKeys": ["01c4d5677a5b1e2c..."]
  }
}
```

Note that `rightKeys` is an object with the list `directRightKeys`, not a list.

{{% notice warning %}}
If you send action names such as `read` in `directRightKeys`, the API responds with the error "Policy does not contain all rightkeys in delegation request". Always use the keys from step 1.
{{% /notice %}}

To revoke the authorisation, send the same body to `POST /serviceowner/connections/resources/revoke`.

### Request an authorisation for an access package

`POST /serviceowner/delegationrequests/package`, with scope `altinn:serviceowner/delegationrequests.write`.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/delegationrequests/package
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "package": "urn:altinn:accesspackage:innbygger-stotte-tilskudd"
}
```

`from` is the person who will grant the authorisation, and `to` is the person requesting it. Note that the field is called `package` here, whereas it is `packageUrn` when you grant an authorisation.

The response is `202 Accepted` with the request as a **draft** (`Draft`):

```json
{
  "id": "01a1e3ce-f1c9-7974-8d88-764a21a11ce0",
  "status": "Draft",
  "type": "package",
  "package": {
    "id": "3df18544-67ec-4725-a199-94aa998c5920",
    "referenceId": "urn:altinn:accesspackage:innbygger-stotte-tilskudd"
  },
  "links": {
    "detailsLink": "https://am.ui.tt02.altinn.no/accessmanagement/ui/requests/resource?requestId=01a1e3ce-f1c9-7974-8d88-764a21a11ce0",
    "statusLink": "https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/delegationrequests/01a1e3ce-f1c9-7974-8d88-764a21a11ce0/status"
  },
  "from": {
    "id": "dc663509-...",
    "name": "...",
    "type": "Person",
    "personIdentifier": "02013299997"
  },
  "to": {
    "id": "6b0631ba-...",
    "name": "...",
    "type": "Person",
    "personIdentifier": "16816199852"
  },
  "by": {
    "id": "cdda2f11-...",
    "name": "DIGITALISERINGSDIREKTORATET",
    "type": "Organisasjon"
  }
}
```

### Request an authorisation for a single service

`POST /serviceowner/delegationrequests/resource`, with the same scope.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/serviceowner/delegationrequests/resource
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "from": "urn:altinn:person:identifier-no:02013299997",
  "to": "urn:altinn:person:identifier-no:16816199852",
  "resource": "digdir-altinn-autorisasjon-demo-tilgangsressurs",
  "rightKeys": ["read"]
}
```

<!-- TODO: Confirm whether rightKeys here should be action names or keys from /connections/resources/rights. -->

Here `rightKeys` is a plain list, not an object as when you grant an authorisation. The response has the same shape as for access packages.

### How the user completes the request

The draft is not sent to the person who will grant the authorisation until the user making the request has confirmed it in Altinn. To complete it:

1. Open `links.detailsLink` in a **new tab**. Altinn has no return URL to your service and only shows a message saying the user can close the window.
2. The user logs in and confirms the request. The status changes from `Draft` to `Pending`.
3. The person who will grant the authorisation approves or rejects the request in Altinn.

{{% notice tip %}}
Many browsers block tabs opened after an asynchronous call. Open an empty tab as soon as the user clicks, and send the tab to `detailsLink` once the API response has arrived.
{{% /notice %}}

### Retrieve status and withdraw a request

| Call                                                 | Scope                                          |
| ---------------------------------------------------- | ---------------------------------------------- |
| `GET /serviceowner/delegationrequests/{id}/status`   | `altinn:serviceowner/delegationrequests.read`  |
| `PUT /serviceowner/delegationrequests/{id}/withdraw` | `altinn:serviceowner/delegationrequests.write` |

Both calls respond with the status as a plain JSON string, not as an object:

```json
"Approved"
```

Possible statuses:

| Status      | Meaning                                                                                 |
| ----------- | --------------------------------------------------------------------------------------- |
| `Draft`     | Draft. The user has not yet confirmed the request in Altinn.                            |
| `Pending`   | The request is waiting for a response from the person who will grant the authorisation. |
| `Approved`  | The authorisation has been granted.                                                     |
| `Rejected`  | The request has been rejected.                                                          |
| `Withdrawn` | The request has been withdrawn.                                                         |

The service owner API has no calls for listing requests. Keep the `id` from the response when you create the request if you want to show its status later.

### Error messages

On validation errors the API responds with `400 Bad Request` and a ProblemDetails body with a list of errors:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "One or more validation errors occurred.",
  "code": "STD-00000",
  "validationErrors": [
    {
      "code": "AMSO.VLD-00006",
      "detail": "Requested resource is not owned by serviceowner",
      "paths": ["resource"]
    }
  ]
}
```

Show the error in a way the user understands, and consider including the technical error code for user support.

## Party selection and authorisation lookup

When a user logs in to your service, you need answers to two questions:

- **Whom can the user represent?** You use the answer to show a party selection, where the user chooses whether to act for themselves or for someone else.
- **Does the user have access to the service for the selected person?** You use the answer to decide whether to show or store data.

### Retrieve whom the user can represent

`POST /resourceowner/authorizedparties`, with scope `altinn:accessmanagement/authorizedparties.resourceowner`.

```http
POST https://platform.tt02.altinn.no/accessmanagement/api/v1/resourceowner/authorizedparties?includeAltinn2=false&includeAccessPackages=true&includeRoles=false&includeResources=false&includeInstances=false
Authorization: Bearer {maskinporten-token}
Content-Type: application/json

{
  "type": "urn:altinn:person:identifier-no",
  "value": "16816199852"
}
```

The response is a list of persons and organisations the user can act on behalf of. The user is always included. If the user is a guardian, the guardianship packages appear in `authorizedAccessPackages`:

```json
[
  {
    "partyUuid": "dc663509-f690-4ab1-a941-98028811cf2b",
    "name": "REFLEKTERENDE HANDLINGSROM",
    "personId": "02013299997",
    "type": "Person",
    "authorizedAccessPackages": [
      "vergemal-husbanken-bostotte",
      "innbygger-stotte-tilskudd"
    ],
    "subunits": []
  }
]
```

Note that packages appear here with short names (for example `vergemal-husbanken-bostotte`), not the full URN. You can use the response to

- show only the persons who have a package your service requires
- distinguish between guardianship (`vergemal-`) and authorisation (`innbygger-`) if you want to explain to the user why they have access

See [Access Management Resource Owner API]({{< relref "/api/accessmanagement/resourceownerOpenAPI" >}}) for all parameters, and [External authorisation]({{< relref "/authorization/guides/resource-owner/generic-access-resource/integrating-link-service" >}}) for a complete response example.

### Check whether the user has access (PDP)

Even if the party selection shows that the user has an authorisation, you should ask Altinn for an access decision before showing or storing data. That way you always get the current decision, even if the authorisation has been revoked.

`POST /authorization/api/v1/authorize`, with scope `altinn:authorization/authorize`. Remember to [exchange the Maskinporten token for an Altinn token](#when-you-must-exchange-the-token) first.

```http
POST https://platform.tt02.altinn.no/authorization/api/v1/authorize
Authorization: Bearer {altinn-token}
Content-Type: application/json

{
  "Request": {
    "AccessSubject": [
      { "Attribute": [
        { "AttributeId": "urn:altinn:person:identifier-no", "Value": "16816199852" }
      ] }
    ],
    "Action": [
      { "Attribute": [
        { "AttributeId": "urn:oasis:names:tc:xacml:1.0:action:action-id", "Value": "read",
          "DataType": "http://www.w3.org/2001/XMLSchema#string" }
      ] }
    ],
    "Resource": [
      { "Attribute": [
        { "AttributeId": "urn:altinn:resource", "Value": "digdir-altinn-autorisasjon-demo-tilgangsressurs" },
        { "AttributeId": "urn:altinn:person:identifier-no", "Value": "02013299997" }
      ] }
    ]
  }
}
```

- `AccessSubject` is the logged-in user (for example the guardian).
- `Resource` is your service and the person the user acts on behalf of (for example the person under guardianship).
- `Action` is the action the user wants to perform.

You must wrap the request in a `Request` object. Without it, the API responds with an error.

The response contains `Decision`, which is `Permit` if the user has access. Other possible values are `Deny`, `NotApplicable` and `Indeterminate`. Only grant access on `Permit`.

See [Authorization API]({{< relref "/api/authorization/spec" >}}) for the full API description, and the [XACML reference]({{< relref "/authorization/reference/xacml" >}}) for more about the format.
