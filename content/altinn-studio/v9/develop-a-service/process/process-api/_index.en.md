---
draft: true
title: Moving the process on from a system
linktitle: The API
description: How the app answers when a system moves the process on.
toc: true
---

A system can move the process on through the app's API, just as when the user clicks **Send inn**. This applies to end-user systems that submit on behalf of users, and to the service owner's systems that have processed a submission.

In v9 the [process engine](/nb/altinn-studio/v9/develop-a-service/process/) (documentation available in Norwegian only) runs the transition, so the app answers in new ways.

The paths on this page are relative to the app's address, for example `https://{org}.apps.tt02.altinn.no/` in the test environment.

## Moving the process on

```http
PUT {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/process/next
```

The app checks access, validates the data and chooses the path, as before. It then hands the transition to the process engine and waits up to 100 seconds for it to finish. The response tells you how it went:

| Response | Meaning |
| --- | --- |
| `200 OK` | The transition has finished. The response holds the new process state, or the whole instance if the system sent `returnInstance=true`. |
| `202 Accepted` | The transition is saved, and the process is in a service task that is waiting for an answer from another system. The response has the same shape as `200 OK`. The task carries on after the app has answered, so [follow the process](#following-the-process) until it has finished. |
| `409 Conflict` | The process cannot move on right now. [The response says why](#when-the-app-answers-409). |
| `500 Internal Server Error` | If the response has a `workflowFailure` field, a step in the transition has failed and the process engine has given up. If it also has `processStateChanged: true`, the process had moved on before the step failed, and `processState` shows where it is. The system can [restart the transition](#restarting-a-failed-transition). |
| `504 Gateway Timeout` | The transition took more than 100 seconds, but the process engine [carries on](#when-the-process-engine-takes-a-long-time). |

### When the process engine takes a long time

The app waits up to 100 seconds for the process engine. If the transition has not finished by then, the app answers `504 Gateway Timeout`, but the process engine carries on with the transition. The response looks roughly like this:

```json
{
  "title": "Something went wrong while moving to the next task.",
  "detail": "Timeout while waiting for workflows to complete.",
  "status": 504,
  "workflowFailure": {
    "kind": "timeout"
  }
}
```

If the process engine has already saved that the process has moved on, the response also has `processStateChanged: true` and `processState`. [Follow the process](#following-the-process) until `status` is `idle` or `failed`.

If the system sends the same call twice at the same time, for example after a double click, there is only one transition. The second call waits for the first transition. If the system wants to retry after a timeout, it must read the process first. If the transition is still running, the app answers `409 Conflict` with `retrying`. If the transition has finished, a new call moves the process one step further.

### `completeProcess` no longer exists

In v8 a system could call `PUT .../process/completeProcess` to run the process through all the remaining tasks, right to the end. That endpoint [does not exist in v9](/nb/altinn-studio/v9/new-in-v9/upgrade/changes/#vi-har-fjernet-processcompleteprocess) (documentation available in Norwegian only). Use `process/next` instead.

After a service task, the process moves on by itself. If only service tasks remain, one call to `process/next` is therefore enough to take the process to the end. If several tasks remain that wait for a user or a system, the system calls `process/next` once for each of them.

### When the app answers 409

If the response has a `processNextState` field, it tells you why the process cannot move on:

| Value | Meaning |
| --- | --- |
| `retrying` | The process engine is still working on a transition for the instance. Wait, and follow the process. |
| `resumeRequired` | A transition has failed. Someone must restart it before the process can move on. |
| `concurrentTransition` | Another call moved the process from the same state at the same time, with a different action. Fetch the instance again, and check whether the process has already moved on. |
| `instanceChanged` | The instance changed before the transition started. Fetch the instance again, and try again. |

If the response has a `processStatus` field instead, the instance is marked as busy, even though the process engine has nothing in progress for it. This can mean that the transition finished just before the call. Fetch the instance again, and try again. If the system gets the same answer again, the instance is stuck, and the system cannot move it on by itself.

If the response has neither field, `409 Conflict` means the same as before, for example that validation failed.

### Changing data while the process engine is working

While the process engine is working on a transition, the instance is locked. If the system tries to change data in the instance then, the app answers `409 Conflict`. Wait until the transition has finished, and try again.

## Following the process

```http
GET {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/process
```

The response has a `workflow` field, which shows what the process engine is doing with the task the instance is in:

| Field | Meaning |
| --- | --- |
| `status` | `idle` when nothing is running, `processing` while a transition runs or a service task waits, and `failed` when a transition has failed. |
| `targetTask` | The task the transition is heading for. |
| `retrying` | `true` while the process engine waits to retry a step. |
| `waitingReason` | What the service task is waiting for, in the task's own words. |
| `failure` | What kind of failure it was, and `workflowId`, the reference to the workflow that failed. |

Read the process at regular intervals until `status` is `idle` or `failed`. If a service task is waiting for an answer from another system, this can take a long time, so ask less often the longer it takes.

Once the process has ended, the app does not ask the process engine, and `status` is always `idle`. The system therefore cannot see the steps that run after the end, such as the code the app runs when the process is finished, nor whether one of them fails. The `app.instance.process.completed` event arrives only once those steps have finished as well.

If the system only needs the saved process state, for example when it reads many instances, it can send `includeWorkflowStatus=false`. The app then does not ask the process engine, and the response has no `workflow` field.

## Restarting a failed transition

```http
POST {org}/{app}/instances/{instanceOwnerPartyId}/{instanceGuid}/process/resume
```

If a transition has failed, `process/resume` restarts the workflow from the step that failed. The app waits and answers in the same way as for `process/next`. The system needs the same rights as for moving the process on.

Fix the cause of the failure first. Otherwise the workflow fails again if the failure was permanent.

`process/resume` does not work once the process has ended. If something failed after the process ended, the service owner must [restart the workflow in Altinn Studio]({{< relref "/altinn-studio/v9/manage-a-service/failed-workflows" >}}).

## Following the process through events

If the app sends [events to Altinn Events](/nb/altinn-studio/v9/develop-a-service/integration/events/) (documentation available in Norwegian only), they run as separate jobs in the background. A system that follows the process through events must cope with the same event arriving more than once, and with events arriving in a different order from the steps in the process. The `app.instance.process.completed` event arrives only once the process has finished. If such a job fails, the event does not arrive until the service owner has restarted the job in Altinn Studio.
