# Administrator setup

This chapter is for the system administrator. It shows how to manage the people who sign in to TrainX (app users) and how to keep the shared values that every other page uses: rating bands, lists, document types, specification defaults and reminder windows. The **App users** page needs the permission to open it, and **System settings** is given only to the System administrator role. Users without a write permission see a section as **Read only**. The examples use the demo administrator `demo.admin` (Nadia Haddad).

## Find app users

1. In the navigation bar, choose **App users**. App users are the people who sign in; the profiles of assessed people are separate.
2. Type in **Search username or name** to filter the list.
3. Use **All roles** to show one role only, and the status filter (**All**, **Active**, **Locked**, **Suspended**) to show one status only.
4. The list shows **Username**, **Display name**, **Role**, **Status** and **Last sign-in**. Use **Previous page** and **Next page** when the list is long.

![The App users page](../images/en/app-users.png)

## Add an app user

1. On the **App users** page, choose **+ New**.
2. In the **New app user** dialog, type the **Username** and the **Display name**.
3. Choose the **Role**: **System administrator**, **Assessor**, **Supervisor** or **Management**.
4. If this user needs more than the role gives, tick the permissions they need under **Extra permissions (on top of the role)**. For example, give an assessor the permissions of the **Plans** page so they can enter results.
5. Choose **Create user**.
6. The **Temporary password** dialog shows the new password. Choose **Copy** and give it to the user in person. This password is shown once and is not stored, and the clipboard is cleared after 60 seconds.
7. Choose **Done**. The user must change the password at first sign-in.

## Change the role or permissions of a user

1. Select the user in the list and choose **Edit** (or press `Enter`).
2. In the **Edit app user** dialog, change the **Display name**, the **Role** or the **Extra permissions (on top of the role)**.
3. Choose **Save**. The new permissions count the next time the user opens a page.

## Reset a password

1. Select the user and choose **Reset password**.
2. Confirm the question. The present password stops working at once.
3. The **Temporary password** dialog shows the new password. Choose **Copy**, give it to the user, then choose **Done**. They must change it at the next sign-in.

## Unlock, suspend or reactivate a user

TrainX never deletes an app user. To stop someone from signing in, suspend the account.

1. To unlock an account that is **Locked** after failed attempts, select it and choose **Unlock**.
2. To stop a user from signing in, select the user, choose **Suspend** and confirm. They cannot sign in until somebody reactivates the account.
3. To let a suspended user sign in again, select the user and choose **Reactivate**.

## Open the system settings

1. In the navigation bar, choose **System settings**.
2. Choose a section in the list: **Rating bands**, **Departments**, **Job titles**, **Nationalities**, **Document types**, **Specification defaults**, **Reminders** and **Calculation rules**.
3. If you leave a section with unsaved changes, TrainX asks whether to save them. You can press `Ctrl+S` to save a section.

![The System settings page](../images/en/settings.png)

## Set the rating bands

Rating bands give the rating shown next to every score, in Arabic and English.

1. Open **Rating bands**.
2. For each band, fill in **Arabic name**, **English name**, **From**, **To** and **Colour**. Choose **+ Add band** for a new row, or **Remove band** to delete the chosen row.
3. Check the line under the table. It must say **Covers 0 to 100 with no gap and no overlap.**
4. Choose **Save**. TrainX saves the bands as a new version. Changes apply to plans assigned after you save; existing plans keep the bands they started with.

## Keep the lists of departments, job titles and nationalities

1. Open **Departments**, **Job titles** or **Nationalities**.
2. Choose **+ Add**. In the dialog (for example **New department**), type the **Code**, the **Arabic name** and the **English name**, then choose **Save**. The code cannot change later.
3. To change the names, select the item and choose **Edit**.
4. To change the order of the drop-down list, use **Move up** and **Move down**.
5. Items in use are never deleted. Choose **Deactivate** to hide an item from new profiles; profiles that use it keep it. Tick **Show inactive** and choose **Activate** to use it again.

## Define the document types

1. Open **Document types** and choose **+ Add**.
2. In the **New document type** dialog, type the **English name** and the **Arabic name**.
3. Choose the **Allowed formats** and enter the **Maximum size (MB)** (1 to 50).
4. Under **Rules**, tick what applies: **Required for every profile**, **Several files of this type allowed**, **Ask for issue and expiry dates** and **Active**.
5. Choose **Save**. Changed rules apply to new uploads only. To stop a type from being used, select it and choose **Deactivate**; documents of this type stay.

## Set the specification defaults

1. Open **Specification defaults**.
2. Enter **قبول · Required: default minimum score** (0 to 100), **كمال · Bonus: default maximum points**, and the status texts **لاغي · Disqualified: status text (English)** and **لاغي · Disqualified: status text (Arabic)**.
3. Choose **Save**. The values are suggested when someone adds a specification to a framework.

## Set the reminder windows

1. Open **Reminders**.
2. Enter the **Due-soon window (days)** (1 to 14, default 3) and the **Expiring-document window (days)** (7 to 90, default 30).
3. Choose **Save**. The reminders are refreshed at once.

## Read the calculation rules

1. Open **Calculation rules** to see how TrainX calculates scores: the scale, the weights, the final score, missing scores and the status order.
2. These rules are read only. They change only with a new version of the app.

## Common errors

- **This username is already used.** — Another app user has this username. Choose a different one.
- **You cannot suspend your own account.** — Ask another administrator if your account must be suspended.
- **At least one active administrator must remain.** — You tried to suspend or change the role of the last active administrator. Make another user an administrator first.
- **There is a gap between 59.99 and 61.00.** — The bands must cover 0 to 100 without holes. Change **From** or **To** so that each band starts where the previous one ends.
- **This code is already used in the list.** — Each item in a list needs its own code. Choose another code.
- **A document type with this English name already exists.** — Choose a different English name, or edit the existing type.
