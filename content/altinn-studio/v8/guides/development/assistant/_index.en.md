---
title: Assistant
description: How to use the AI assistant in Studio
hidden: true
---

{{% notice info %}}
The assistant is in closed beta and only available to a few service owners. Would your organisation like to join the beta too? [Contact us](https://altinn.studio/info/contact).
{{% /notice %}}

The assistant is an AI agent that can help you build apps in Altinn Studio. Among other things, it can help you

- generate an app from an existing PDF form
- translate the app into other languages
- set up dynamic visibility of elements
- find and fix errors in the app

The assistant has access to the Studio documentation and can also answer questions about form setup, access control and other features in the tool.

{{% notice warning %}}
The assistant is specially adapted for Altinn and app development, and is not suited to other uses. It can give answers that are not always precise, so always check the changes before you publish the app.
{{% /notice %}}

## Access

You can use the assistant if you are a member of a service owner that is in the closed beta. You can then use it in that service owner's apps and in apps you own yourself.

If you do not have access, Studio shows a message when you open **Assistent**.

## Turn on the assistant

The assistant is hidden behind a feature flag while it is in closed beta. To turn it on:

1. Go to [altinn.studio/info/flags](https://altinn.studio/info/flags).
2. Turn on the switch for **ai-assistant**.
3. Open an app in Studio. You will now see **Assistent** in the top menu bar.

## Asking questions

When **Tillat endringer i appen** is off, the assistant works as a chatbot and answers based on the Altinn documentation.

## Changing the app

When **Tillat endringer i appen** is on, the assistant makes changes to the app based on your instructions. The clearer your instructions are, the better the result.

The assistant works on the app as you have it in Altinn Studio, including changes you have not shared. When the assistant is done, the changes are in the branch you are on, but they are not shared yet. To review and share the changes:

1. Click **Del dine endringer** in the menu bar.
2. Click **Se siste endringer** to see what the assistant changed.
3. Describe the changes in the text box and click **Del endringer**.

When you have shared the changes, the history of the app shows that the assistant helped make them.

If you are on a branch other than `master`, you must merge the branch into `master` before you can publish the changes. Read more about [how to work with branches in Altinn Studio]({{< relref "../branching" >}}).

### When you have changes you have not shared

If you have changes you have not shared when you send a message, Altinn Studio warns you first. The assistant builds on your changes, so if you delete the assistant's changes later, you also delete your own. You can

- click **Fortsett uten å dele** to send the message
- click **Avbryt** and share your changes with **Del dine endringer** before you send the message again

### When the assistant does not add its changes

If you change a file that the assistant also changes, or switch branches while the assistant works, the assistant adds none of its changes. It tells you so in its answer. Ask for the changes again if you still want them.

## Attaching files

You can attach files to your messages, for example a PDF form you want to turn into an app. Click **Last opp vedlegg** and choose the files. The assistant accepts:

- PDF files (`.pdf`)
- text files (`.md` and `.txt`)
- images (`.png`, `.jpg`, `.jpeg`, `.gif` and `.webp`)

You cannot attach other file types. Each file can be up to 20 MB, and all the attachments in one message can be up to 45 MB in total.

## Threads

Threads let you start new conversations without context from old messages. We recommend using one thread per topic and creating new threads often. Inactive threads are deleted automatically after 90 days.

## Privacy

Do not send personal or sensitive information to the assistant. We store messages for 90 days and use the data to debug and improve the assistant. We also use it for billing, but not to train AI models.

## AI models

The assistant uses OpenAI models that run on Microsoft's infrastructure in the EEA.

## Cost

The assistant is free to use during the closed beta. Afterwards, use may incur costs for service owners.

## Give feedback

We would like to hear what you think. Use the feedback feature under each assistant message to tell us how it works for you. Do you have a suggestion for improvement? Create an issue in the [altinn-studio repository on GitHub](https://github.com/Altinn/altinn-studio/issues).
