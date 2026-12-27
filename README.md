# Lead management with n8n

A customer submits a test-drive request twice. The sales team needs one lead and the customer needs one confirmation. This workflow checks recent enquiries before saving a row or sending either email.

## 🎥 Project Demonstration

[▶ Watch the narrated video demonstration](https://drive.google.com/file/d/1bdUMPI8oCFBY7TfTyoAVra79b5wLUNl-/view?usp=sharing)

This short walkthrough demonstrates the automation in action:

- Business enquiry form submission
- Automated lead storage in Google Sheets
- Sales team email notifications
- Customer confirmation emails
- Duplicate detection and prevention within 24 hours
- Error handling workflow configuration

**Duration:** 1 minute 10 seconds  
**Format:** Full HD video with narration and captions


## Walkthrough

```mermaid
flowchart TD
 A[Enquiry form] --> B[Find rows by email in Google Sheets]
 B --> C[Compare service, message and timestamp in JavaScript]
 C --> D{Duplicate within 24 hours?}
 D -->|Yes| E[Stop]
 D -->|No| F[Append lead]
 F --> G[Notify sales via Gmail]
 G --> H[Email customer confirmation]
```

The [intake workflow](workflows/lead-management.json) compares email, service and message after trimming, collapsing whitespace and converting to lowercase. It checks rows returned by the email lookup. A match from exactly 24 hours ago still counts. Name and phone changes alone do not create a new lead.

The [error handler](workflows/error-handler.json) emails the operator with the workflow name, failed node, execution ID and error message when available.

## Run a demo

1. Create a Google Sheet with a tab named **Sheet1**. Paste the tab-separated header below into cell A1. Keep the lowercase **at** in the last column.

   ```text
   Full Name	Email Address	Phone Number	Service Required	Message	Submitted at
   ```

2. Import both JSON files separately into n8n. Connect Gmail in all three email nodes. Replace alerts@example.com in the error handler and sales@example.com in the intake workflow with inboxes you control. Save and publish the handler.
3. Connect Google Sheets in both sheet nodes. Select the same spreadsheet and tab in each. Verify the append mappings and the email lookup.
4. In the intake workflow settings, select the imported error handler as the error workflow. Save. Test the form with synthetic details and an email address you control. The workflow sends real email.

| Form submission | Expected result |
|---|---|
| Test drive, Saturday morning | One new row, sales alert and confirmation |
| Repeat within 24 hours | No new row or emails |
| Same email and service, Sunday morning | Another row and both emails |

## Verification and limits

The JavaScript check passed eight isolated cases with simulated inputs, including the 24-hour boundary. Live Google Sheets and Gmail connections require separate testing.

The initial email lookup can miss variations before normalization. Simultaneous submissions can both pass the check before either writes a row. If email delivery fails after a row is saved, review the execution before retrying because resubmission may be suppressed. Use synthetic data for demonstrations and keep the form private during testing.
