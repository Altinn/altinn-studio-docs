---
headless: true
hidden: true
---

When you drag a signing task into the process designer, Altinn Studio creates the data types the task needs, with no upper limit on the number of signatures (`maxCount` 0). If the app uses version 8.6.0 or later, Studio also sets `minCount` to 1 on the signature data type. If the app uses an earlier version, set `minCount` to at least 1 yourself. You need to do the rest of the setup manually. Take a look at the **Manual setup** tab for guidance.
