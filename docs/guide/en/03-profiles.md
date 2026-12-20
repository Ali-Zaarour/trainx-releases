# Profiles

A profile holds the data of a person who is assessed. Assessed people never sign in. This chapter shows how to find, add and edit profiles, attach their documents, assign app users to them, archive them and import them from Excel. You need the **Profiles** page permission; adding, editing, archiving, documents, assignment and import each need their own permission. Administrators see all profiles; other users see only the profiles assigned to them. The examples use the demo people TX-0001 to TX-0050.

## Find a profile

1. In the navigation bar, choose **Profiles**.
2. Type an employee ID or a name in **Search ID or name**, for example `TX-0012`.
3. Use the **Department** and **Job title** filters, or leave them on **All**.
4. Tick **Show archived** to include archived profiles.
5. If more profiles exist than are shown, choose **Load more**.

![The Profiles page](../images/en/profiles.png)

## Add a profile

1. On the **Profiles** page, choose **+ New profile**.
2. Fill in the required fields (marked *): **Employee ID**, **Work name**, **Full name (English)**, **Full name (Arabic)**, **Date of birth**, **Gender**, **Nationality**, **Department** and **Job title**. Type dates as YYYY-MM-DD, for example 1990-07-14. TrainX shows the age next to the date of birth.
3. If you wish, add **Phone numbers**: choose **+ Add number**, enter the **Label** and the **Number**, and mark one number as **Primary**. Use **Remove number** to delete a row.
4. If you wish, choose the **Manager** (type a name or ID and pick another profile) and the **Hire date**.
5. To add a photo, choose **Choose photo…** and pick a JPG or PNG file of up to 2 MB. Use **Remove photo** to take it away.
6. Choose **Save profile**, or press `Ctrl+S`. TrainX never keeps an email address.

![The profile form](../images/en/profile-form.png)

## Open and edit a profile

1. Select the profile in the list and choose **Open**.
2. The profile window has the tabs **Overview**, **Documents**, **Assigned users** and **Plans**. You see only the tabs your permissions allow.
3. To change the data, choose **Edit profile**, change the fields, then choose **Save profile**.
4. If you close the form with changes that are not saved, TrainX asks you first.

## Attach a document

1. Open the profile and choose the **Documents** tab.
2. Choose **+ Attach document**.
3. In the **Attach document** dialog, choose the **Document type**. The dialog shows which formats and sizes the type accepts.
4. Choose **Browse…** and pick the file.
5. If the type asks for dates, enter the **Issue date** and the **Expiry date**.
6. Choose **Attach**. The file is kept in the attachments folder; the database keeps its details.
7. In the list, the **State** column shows **Valid**, **Expires in 12 days** (for example), **Expired** or **Missing · required**.
8. Use **Open file** to view a document, **Replace…** to put a new file in its place, and **Remove** to take it off the profile. Replaced and removed files are kept in the history.

## Assign app users to a profile

An app user works on a profile only when their role allows the action and the profile is assigned to them. Administrators see all profiles and are not assigned.

1. Open the profile and choose the **Assigned users** tab.
2. Choose **+ Assign app user**.
3. Search for the users in **Search app users**, tick them, then choose **Assign**.
4. To take a user off the profile, select the row and choose **Remove assignment**. Work that was done stays.

## Archive or restore a profile

Profiles are never deleted.

1. Select the profile and choose **Archive**, then confirm. The profile stays with its documents and results.
2. To bring it back, tick **Show archived**, select the profile and choose **Restore**.

## Import profiles from Excel

1. On the **Profiles** page, choose **Import…**. The wizard **Import profiles from Excel** opens.
2. Choose **Download template** and save the Excel file.
3. Fill in one row for each person and keep the columns of the template. Use only departments, job titles and nationalities that exist in the lists; the import never creates list items.
4. Back in the wizard, choose **Choose file…** and pick the filled template.
5. In step **2 Check**, TrainX checks every row. Rows marked **Ready** can be imported; other rows show their errors. Nothing is saved yet.
6. If some rows have errors, choose **Download error report**. You get the file back with an Errors column. Correct it and choose the file again.
7. Choose **Import the ready rows**, or **Import nothing until all rows are ready**.
8. Choose the import button (for example **Import 12 rows**), then choose **Done**.

## Common errors

- **This employee ID is already used.** — Another profile has this employee ID. Check whether the person already exists.
- **Use 1 to 30 letters, digits, - or _.** — The employee ID has characters that are not allowed or is too long.
- **The date of birth must be in the past.** — Correct the date. Type it as year-month-day, for example 1990-07-14.
- **Choose exactly one primary number.** — Tick **Primary** for one phone number only.
- **This file format is not allowed. Allowed: PDF, JPG, PNG.** — The document type does not accept this kind of file. Save the file in one of the allowed formats.
- **This file is not a TrainX template for this import. Download the template and fill it in.** — Use the template from **Download template** and keep its columns.
