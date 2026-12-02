# How to use the Zelle Payment Method?

Doculan AI enables convenient payments through **Zelle bank-to-bank transfers**. Users can scan a QR code or enter the recipient's Zelle email address in their banking app to complete the payment and submit the transaction ID for verification. Administrators can review payment records and use **Zelle Reconciliation** to verify transactions against uploaded bank statement.

## Step 1: Payment Settings

The **Payment Settings** section allows administrators to configure payment providers in Doculan, including Stripe, PayPal, and Zelle.

### Navigation

Navigate to **Settings → Payment** to view the available providers.

### Provider Configuration

1. Select **Configure** for the required provider.
2. Enter the necessary credentials and details.
3. Click **Save** to complete the setup.
4. Verify the configuration status.

### Configuration Status

- **Configured**: Green indicator confirms successful setup.
- **Not Configured**: Provider setup is incomplete.

<img src="screenshots\Zelle_Paymentfield\Payment_Providers.png" alt="Payment Providers" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

Administrators can configure each payment provider independently based on their requirements.

---

## Step 2: Zelle Configuration

Connect your Zelle payment account to Doculan by configuring the following details:

### Zelle Setup Steps
1. **Email Address:** Enter the Gmail address linked to your bank's Zelle payment notifications.
2. **App Password:** Enter the Google-generated Gmail App Password.
3. **Zelle QR Code:** Upload your bank's Zelle QR code (PNG, JPEG, or WebP; max 512 KB).
4. **Trusted Bank Email Addresses:** Add authorized bank email addresses to verify payment notifications.
5. **Notification Time Window:** Set the verification time window in minutes (default: 3 minutes).
6. **Enable Zelle:** Turn on the toggle to activate automatic Zelle payment verification.
7. **Review Disclaimer:** Read and accept the trusted bank email processing terms.
8. **Save Changes:** Click to save and apply the Zelle configuration.

### Available Actions

- **Cancel:** Discard unsaved changes.
- **Add:** Add a trusted bank email address.
- **Save Changes:** Apply and save the configuration.

<img src="screenshots\Zelle_Paymentfield\Zelle_Configuration.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

> **Note**: Leave the App Password field blank to retain the previously saved password. Save the configuration to apply changes.

---

## Step 3: Create a New Form

- **Navigate to Dashboard → Forms or Documents → Create → Forms**.
- Click **Create New** Form to build manually or **Generate with AI** to create a form automatically.

<img src="screenshots\Zelle_Paymentfield\Create_New_Form.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

---

## Step 4: Add Ticket Field and Payment Field

Doculan Forms allows form creators to manage ticket options and collect payments directly through the **Ticket Field** and **Payment Field**.

### 1. Ticket Field 

Configure ticket options and pricing using the following settings:

- **Label**: Enter the ticket field name.
- **Ticket Items**: Add ticket names and prices.
- **Add Ticket Item**: Create multiple ticket options.
- **Allow Coupon Codes**: Enable discount codes for eligible purchases.
- **Required Field**: Make ticket selection mandatory.

<img src="screenshots\Zelle_Paymentfield\TP_Field.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

Configured ticket options and prices appear in the form preview.

### 2. Payment Field

Add a Payment Field to collect payments using the following settings:

- **Label**: Enter the payment field name.
- **Fixed Amount**: Set a predefined payment amount.
- **Ticket Total**: Automatically calculate the amount based on selected tickets and link the relevant Ticket Field.
- **Payment Methods**: Enable Stripe, PayPal, or Zelle using the respective checkboxes.
- **Required Field**: Payment is mandatory for form submission.

### 3. Multiple Payment Fields

Add multiple Payment Fields and configure them independently.

- **Ticket-Based Payment**: Link a Payment Field to a Ticket Field to calculate the ticket total automatically.
- **Fixed Amount Payment**: Set a separate fixed amount, such as $10.00.

### 4. Configure and Preview

1. Add the Ticket Field and configure ticket names and prices.
2. Enable coupon codes if required.
3. Add the Payment Field and select the payment amount source.
4. Link the Ticket Field if using Ticket Total.
5. Enable the required payment providers.
6. Preview and verify ticket options, discounts, and payment settings.
7. Click Send Form to distribute the form.

<img src="screenshots\Zelle_Paymentfield\TP_Field_3.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

### 5. Automatically Collect Payer Name

Enable the **Collect Payer Name** option in the Zelle Payment field. This automatically adds a text field to the form, allowing attendees to enter their payer name during registration. The collected name is used during the payment process.

<img src="screenshots\Zelle_Paymentfield\TP_Field_4.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">


> **Note:** Coupon codes apply eligible discounts to ticket purchases, and the final payment amount reflects the applicable pricing and discount.

---

## Step 5: Two Ways to Send a Form

After configuring the form, share it with recipients using either of the following methods.

### 1. Send via Email

Use the Email option to send the form directly to a specific recipient.

1. Enter the **Recipient Name and Email Address.**
2. Set the **Validity Date.**
3. Configure the **Reminder schedule.**
4. Enable **OTP Verification**, if required.
5. Click **Generate Email Content** to create the email subject and message.
6. Review the details and click **Send.**

<img src="screenshots\Zelle_Paymentfield\Send_via_Email.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

The recipient receives a personalized email with a secure link to access and complete the form.

## 2. Share an Anonymous Link

Use the **Anonymous Link** option to share the form without sending individual email invitations.

1. Select **Anonymous Link.**
2. Configure the access and validity settings.
3. Copy the generated link.
4. Share it through your preferred communication channel.

<img src="screenshots\Zelle_Paymentfield\Anonymous_Link.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

Users can access the form directly using the shared link.

> **Note:** Available fields and access settings depend on the form configuration.

---

## Step 6: Payment Amount Source

Select how the payment amount should be calculated:

- **Fixed Amount:** Charges a predefined amount configured in the Payment Field.
- **Ticket Total:** Automatically calculates the amount based on selected tickets and quantities.

> **Note:** Both options use the same Payment Field; only the amount calculation differs.

## Payment Provider

Select a payment provider to process transactions: **Stripe, PayPal, or Zelle.**

### 1. Form Details

Enter your Name, Mobile Number, Email Address, and Date

### 2. Ticket Selection

- **Product Selection:** Select items using checkboxes.
- **Quantity:** Adjust quantities using the + / − buttons.
- **Item Price:** Displays each item's price.
- **Total:** Automatically calculates the selected items' total.

### 3. Payment Details

View the total payable amount and select an available payment method: **Stripe, PayPal, or Zelle** to complete the transaction.

### 4. Multiple Payment Fields

Multiple Payment Fields are displayed separately, each with its own amount and payment options.

**Example:**

- **Payment Field 1:** $7.00 (Ticket Total)
- **Payment Field 2:** $10.00 (Fixed Amount)

<img src="screenshots\Zelle_Paymentfield\Payment_Provider.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;"><br>

<img src="screenshots\Zelle_Paymentfield\Payment_Provider_2.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

Each field independently displays its payment amount and available payment methods.

---

## Step 7: How to Complete a Payment Using Zelle

Use the **Pay with Zelle** option to complete your payment through your Zelle-enabled banking app.

1. **Open Zelle Payment:** Select **Pay with Zelle** to view the total amount due.
2. **Personal Details:** The first name, last name, and email address are automatically populated. Ensure your name matches your bank records before proceeding with the payment.
3. **Get Payment Instructions:** Click Get **Zelle Payment Instructions** to view the recipient details and payment instructions.

<img src="screenshots\Zelle_Paymentfield\Pay_with_Zelle.png" alt="Zelle Payment Instructions" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

---

## Step 8: Complete Zelle Payment and Verify Transaction

After entering the required details, click Get Zelle Payment Instructions to open the Zelle payment page.

### 1. Review Payment Details

Review the following information:

- **Amount Due:** Total payment amount.
- **Zelle QR Code:** Scan using your banking application.
- **Zelle Email:** Recipient's registered Zelle email.
- **Memo / Reference:** Unique payment reference. Use Copy if needed.

### 2. Complete Zelle Payment

1. Open your banking application and navigate to Zelle.
2. Scan the QR code or enter the recipient's Zelle email.
3. Enter the exact payment amount.
4. Complete the Zelle transfer.

### 3. Submit Transaction Details

- **Transaction ID:** Enter the ID from your payment confirmation.
- **Verify Payment:** Click to submit the transaction for verification.

### 4. Verify Payment Status

Doculan checks the **Transaction ID, Payer Name, and Payment Amount** against the received Zelle payment notification.

**Verification Status:**

- **Successful:** Payment verified successfully.
- **Pending:** Verification is in progress.
- **Failed:** Payment details could not be verified.

If **Verification Fails:** Check the transaction details and retry verification. If the issue persists, contact the administrator for assistance.

<img src="screenshots\Zelle_Paymentfield\Verify_Transaction_2.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

---

## Step 9: Payment Received

Once Doculan verifies the submitted Transaction ID against the Zelle payment notification, the confirmation page displays:

**Transaction ID:** Verified transaction ID.
**Payment Received:** Confirms successful payment.
**Received Status:** Green indicator showing payment received.

### Return to Form

Click Return to Form to go back to the payment form and continue submission.

<img src="screenshots\Zelle_Paymentfield\Payment_Confirmation.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

> **Note:** Payment is confirmed only after successful transaction verification.

---

## Step 10: Payment Confirmation and Form Submission

After successful payment verification, Doculan updates the payment status to Paid, confirming that the transaction is complete.

### 1. Review Payment Status

- **Amount to Pay:** Displays the total amount.
- **Paid:** Confirms successful payment with a green indicator.
- **Payment Successful:** Confirms the transaction.
- **View Payment Details:** Access transaction information.

### 2. View Payment Details

Click **View Payment Details** to review the completed transaction.

### 3. Multiple Payment Confirmations

Each Payment Field displays its amount and payment status independently.

Example:

**Payment Field 1:** $7.00 – Ticket Total.<br>
**Payment Field 2:** $10.00 – Fixed Amount.

### 4. Submit the Form

Once all required fields are completed and payments are confirmed:

1. Review the form and payment details.
2. Click **Submit Form.**
3. Doculan records the submitted response.

<img src="screenshots\Zelle_Paymentfield\Payment_Conform.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

> **Note:** Successful payment verification is required before form submission.

---

## Step 11: Review Form Details

1. Navigate to Forms, open the required form, and click the **Action Menu.**
2. Select **Details** to view the submitted payment information.

<img src="screenshots\Zelle_Paymentfield\Review_Form_Details.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

### Payment Details

The table displays:

- **Payer Name:** First and last name.
- **Transaction Status:** Payment status (Received / Not Verified).
- **Total Paid:** Amount received.
- **Transaction Date:** Payment date and time.
- **Gateway:** Payment method (Zelle).
- **Action:** Available transaction actions.
- **Reviewed At:** Date and time of review.

### Zelle Reconciliation

1. Click **Zelle Reconcile.**
2. Review the payer details, transaction ID, and payment amount.
3. Verify the payment and update its reconciliation status.

### Additional Options

- **Table:** View payment records.
- **Summary:** View submission summaries.
- **Search Submissions:** Find specific records.
- **Refresh:** Reload payment details.
- **Download:** Download form details.

<img src="screenshots\Zelle_Paymentfield\Verify_form_details.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;"><br>

<img src="screenshots\Zelle_Paymentfield\Verify_form_details_2.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

> **Note:** **Received** and **Not Verified** indicate that the payment has been received but is awaiting verification.

---

## Step 12: Verify and Review Zelle Payment

The **Payment Verification** window allows administrators to review Zelle payment details and accept or reject transactions.

### Payment Details

Displays the provider reference, payer name, payment date, gateway, received amount, payment status, and Zelle transaction ID.

### Verify Payment

1. Review the payer details, payment amount, and transaction ID.
2. Match the transaction ID with the submitted payment information.
3. Select **Yes or No** to confirm the transaction ID.
4. Review the **Updated By** and **Updated On details.**

## Review and Submit

1. Add optional comments in **Notes.**
2. Select **Accept** or **Reject.**
3. Click **Submit** to save the verification decision.

## Additional Options

- **Download CSV:** Export payment verification details.
- **Cancel:** Close the window without saving changes.

<img src="screenshots\Zelle_Paymentfield\Verify_Zelle_Payment.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

> **Note:** Verify the transaction ID and payment amount before approving or rejecting the payment.

## Step 13: Zelle Reconciliation – Bulk Payment Verification

The **Zelle Reconciliation** feature allows administrators to verify multiple payments by uploading a bank statement in PDF format. The system automatically extracts transaction IDs and amounts and compares them with expected payment details.

### Upload Bank Statement

1. Click **Zelle Reconcile** in the form submissions view.
2. Download your Zelle bank statement in PDF format (maximum 10 MB).
3. Click **Browse** or drag and drop the PDF file.
4. The system automatically extracts transaction IDs and payment amounts.

### Review Reconciliation Results

The results table displays:

- **Transaction ID:** Extracted transaction reference.
- **Amount (PDF):** Payment amount from the statement.
- **Expected Amount:** Expected payment amount.
- **Recipient Email:** Associated recipient's email.
- **Result:** Verification status.
- **Verified:** Transaction ID and payment amount match.
- **Not Verified:** Details do not match and require manual review.

### Complete Reconciliation

- Click **Audit** to review reconciliation activity.
- Click **Upload another PDF** to process another statement.
- Click **Done** to complete the process.

<img src="screenshots\Zelle_Paymentfield\Zelle_Reconciliation.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;"><br>

<img src="screenshots\Zelle_Paymentfield\Zelle_Reconciliation_2.png" alt="Step 1 — view all Docs" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

> **Note:** Only transactions with matching IDs and amounts are automatically verified. All other transactions require manual review.

---


## Step 14: Review Zelle Payment Reconciliation Status

The **Payment Submissions** table allows administrators to review Zelle payment details and check reconciliation status. Once reconciliation is completed, the updated payment statuses are displayed.

### Payment Details:

- **First Name & Last Name:** Displays customer details.
- **Transaction Status:** Shows the transaction ID and payment statuses.
- **Total Paid:** Displays the amount received.
- **Transaction Date:** Shows the transaction date and time.
- **Gateway:** Identifies the payment gateway (Zelle).
- **Action:** Displays available actions.
- **Reviewed At:** Shows when the payment was reviewed.

### Payment Status Indicators:

- **Received:** Confirms the payment was received.
- **Verified:** Confirms successful Zelle reconciliation.

### Additional Options:

**Zelle Reconcile:** Upload a bank statement to reconcile multiple transactions.
**Search:** Find specific payment records.
**Refresh:** Update the submission records.
**Download:** Export payment records.
**Cancel:** Close the submissions view.

<img src="screenshots\Zelle_Paymentfield\Payment_Submissions.png" alt="Payment Submissions" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;">

> **Note:** Successfully reconciled transactions display both **Received** and **Verified** statuses.

---

<!-- **Demo Video:** -->
<!-- Inline HTML in Markdown file -->
<!-- <style>
.video-wrap {
  border: 2px solid #000;
  border-radius: 4px;
  width: 100%;
  max-width: 800px;
  overflow: hidden;
  margin-bottom: 1rem;
  line-height: 0; 
}

.video-wrap iframe {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
  margin: 0;
  padding: 0;
}
</style>

 <div class="video-wrap" role="region" aria-label="Demo: Creating an E-Sign">
  <iframe
    src="https://www.youtube.com/embed/bweFB9LVG5o?si=Bhh-fmLLRAoPQ_WN"
    title="Demo Video"
    allowfullscreen>
  </iframe>
</div> -->


<!-- © Doculan by [Virtualan Software](https://www.virtualan.io) -->