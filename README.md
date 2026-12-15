# YSE Automations

Two Google Apps Script projects for the **Youth Society for Education (YSE)**. The recruitment team sends candidate emails from Google Sheets. For YSE’s 2025 Myanmar earthquake relief campaign, each donation form submission generates a PDF invoice and emails it to the donor.

![HR reviews a candidate row before sending an email. Donation form submissions automatically generate and email a PDF invoice.](docs/workflows.svg)

[Recruitment setup](#recruitment) · [Donation receipt setup](#donation-receipts) · [Troubleshooting](#troubleshooting)

Each project runs in its own spreadsheet. Start with a private test sheet, fictional records, and an inbox you control. Both scripts send real email through Gmail. You supply the Google Docs templates and Drive files.

## Recruitment

The **YSE HR Tools** menu opens a dialog for the selected candidate. HR can review the details before clicking **Send**.

| Menu action | What HR supplies | What happens after sending |
| --- | --- | --- |
| Send Interview Invitation | Date, day, time, time zone, Meet link and reply deadline | Column N records the interview schedule. |
| Send Offer Letter | Position, branch, start date, letter date and reply deadline | Column R changes to `Sent`. The letter PDF is optional. |
| Send Onboarding Package | Account, start date, reply deadline and supervisor details | Gmail sends the configured documents. Column T stays unchanged. |

### Try the interview dialog

1. In Google Sheets, open **Extensions → Apps Script**. Copy [Code.gs](HR%20AI%20Automation/Code.gs) and create three HTML files named [InterviewDialog](HR%20AI%20Automation/InterviewDialog.html), [OfferDialog](HR%20AI%20Automation/OfferDialog.html) and [OnboardingDialog](HR%20AI%20Automation/OnboardingDialog.html). Paste the matching source into each file.
2. In `HR_CONFIG`, set `SHEET_NAME` to the exact tab name and `HR_EMAIL` to your test inbox. The dialogs copy HR by default. Review the sender name, organization, website and email text before reuse.
3. Use row 1 for headers. Add a test candidate in row 2 using the default columns below. Keep columns A through Y available because `getRowData()` reads 25 cells. Adjust `HR_CONFIG.COL` if your layout differs.
4. Save the script, reload the sheet, select row 2 and choose **YSE HR Tools → Send Interview Invitation**. Review the requested Google permissions when prompted. Check the name, role and branch, then select **Cancel** to finish without sending anything.

| B · Name | C · Position | D · Department | E · Email | F · Branch |
| --- | --- | --- | --- | --- |
| Alex Lin | Coordinator | Education | `alex@example.com` | Yangon |

To test delivery, replace the example address with your own and reopen the dialog. Enter the schedule, an existing Meet link and a reply deadline. Check that the day matches the date, then click **Send Invitation**. Verify the email and cell `N2`.

**Optional edit trigger.** Choose **YSE HR Tools → First-Time Setup (run once)**. On the configured tab, entering `Sent` in column M opens the interview dialog and entering `Done` in column T opens onboarding. These edits only open dialogs. A status can remain in the sheet even if you cancel. Use the menu for offers.

> [!WARNING]
> The onboarding script includes the temporary password in the email and can also put it in the PDF. Use dummy values only. Before onboarding real people, remove password delivery from both places and use an account activation flow.

<details>
<summary><strong>Configure offer and onboarding attachments</strong></summary>

Set the matching file IDs under `HR_CONFIG.DRIVE_FILES`. For a Google Doc, copy the ID between `/d/` and `/edit` in its URL. Put the tags in the document body exactly as shown.

| Setting | File to supply |
| --- | --- |
| `OFFER_LETTER_TEMPLATE` | Google Doc with `{{DATE}}`, `{{NAME}}`, `{{POSITION}}`, `{{BRANCH}}` and `{{START_DATE}}` |
| `ONBOARDING_PACKET_TEMPLATE` | Google Doc with `{{OFFICER_NAME}}`, `{{DEPARTMENT}}`, `{{POSITION}}`, `{{PERSONAL_EMAIL}}`, `{{START_DATE}}`, `{{YSE_EMAIL}}`, `{{SUPERVISOR_NAME}}`, `{{SUPERVISOR_POSITION}}`, `{{SUPERVISOR_PHONE}}` and `{{SUPERVISOR_EMAIL}}` |
| `EMPLOYEE_HANDBOOK`, `BYLAWS`, `ACKNOWLEDGEMENT` | One Drive PDF per setting |

The script skips IDs that still contain `PASTE_`. Verify the attachments in a test email before using the workflow.

</details>

## Donation receipts

[onFormSubmit(e)](Earthquake%20Relife%20Automation/Code.gs) reads a new response from a linked spreadsheet, fills a copy of a Google Docs invoice, and sends `Invoice_<name>.pdf` through Gmail. After sending, it moves the working copy to Trash.

1. Link a Google Form to a **separate response spreadsheet**. Check the column order below. The handler reads [`e.values` in spreadsheet order](https://developers.google.com/apps-script/guides/triggers/events#form-submit), so extra fields such as a second email column can shift the mapping.
2. Create a Google Docs invoice using the tags below and a private Drive folder for working copies.
3. In the response sheet, open **Extensions → Apps Script** and copy [Code.gs](Earthquake%20Relife%20Automation/Code.gs). Set `TEMPLATE_ID` and `DRIVE_FOLDER_ID`. **Remove or replace the example `bcc` addresses** and review the campaign text before enabling delivery.
4. In Apps Script, open **Triggers → Add Trigger**. Choose `onFormSubmit`, **From spreadsheet** and **On form submit**. Save and authorize the [installable trigger](https://developers.google.com/apps-script/guides/triggers/installable) with the account that should send the receipts.

| Sheet column | Response | Google Docs tag |
| --- | --- | --- |
| A | Timestamp | Unused |
| B | Donor name | `<<Name>>` |
| C | Invoice date | `<<Invoice Date>>` |
| D | Recipient email | `<<Email>>` |
| E | Phone number | `<<Phone Number>>` |
| F | Donation amount | `<<Donation Amount>>` |
| G | Payment method | `<<Payment Method>>` |
| H | Optional receipt links | Attached separately |

**Test delivery.** Submit the form with your own email and leave the receipt field blank. Open the invoice and check all six fields. Running the handler from the editor skips the form event it needs.

**Receipt links.** The script expects comma-separated Drive links in the form `https://drive.google.com/file/d/FILE_ID/view`. Only accept links from trusted staff. The script reads files with the trigger owner’s access and sends them to the submitted address. For a public form, disable this step or restrict attachments to verified uploads.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| HR menu missing | Confirm the script is bound to the spreadsheet, save it and reload the sheet. |
| Wrong candidate appears | Check the selected row, tab name and column numbers. Reopen the dialog if the sheet was sorted. |
| Missing invoice or attachment | Open **Apps Script → Executions** and inspect the logs. Check file IDs, permissions and receipt link format. A failed attachment can be logged even when the email goes out. |

## License

[MIT](LICENSE) © 2026 KQCodezX
