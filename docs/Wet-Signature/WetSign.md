#  How to use Wet Signature? 
The **Wet Signature** feature allows recipients to physically sign printed documents as part of the **E-Sign workflow**. After signing, the document is **uploaded in PDF format** for verification and submission.<br>
This process ensures compliance with scenarios that require **handwritten signatures** while maintaining a secure digital audit trail. This section explains how to complete a **Wet Signature** process in Doculan using the E-Sign workflow.

---

### Step 1: Initiating Wet Signature

1. Navigate to the **Doculan Dashboard**.
2. Click **Documents**.
3. Open the required document.
4. Click the **⋮ (three-dot)** icon under the **Actions** column.
5. Click **E-Sign**.
6. Place the required fields in the document and click **Send Mail**.
7. Add the recipient’s **Email ID** and **Name**.
8. Add a **mobile number** to enable SMS or Voice OTP verification.
9. Set the **Validity Date** and **Reminder**.

Under **Security Settings**, We have to enable only the following options:
- **OTP Verification:** Enable OTP verification before signing using **Email**, **SMS**, or **Voice**.
- **Certificate:** Attach a completion certificate to the signed document. (Mandatory when a signature field is present.)
- **Wet Sign:** Allow recipients to sign documents using a physical signature.


**Screenshot 1**

<img src="screenshots/releaseNotes/Wet-Sign1.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

> The above **Screenshot** represent how to **initiate a Wet Signature** request within the **E-Sign workflow**.

---

### Step 2: Sending the Document

1. Enter the **Email Subject** and **Email Body**.
2. Click **Send** to deliver the document to the recipient.


The recipient will receive the email and open the document using **OTP Verification**.<br>
A **“Wet Signature Required”** popup will appear. The recipient must click **“I Understand”** to proceed.<br>
After reviewing the document, the recipient should click the **Print** button to print the document for **physical signing**.

**Screenshot 2**

<img src="screenshots/releaseNotes/Wet-Sign5.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

**Screenshot 3**

<img src="screenshots/releaseNotes/Wet-Sign2.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

> The above **Screenshot** represent that **how to send and print the Document**.

---

### Step 3: Uploading the Wet-Signed Document

After printing the document:

1. Fill in the required fields.
2. Affix a **physical (wet) signature**.
3. Convert the document into **PDF format**.
4. Click the **Upload** button.
5. Attach the PDF file.
    - **Note:** Only **PDF format** files are accepted.
6. **Review** the uploaded document.
7. Click the **Confirm** button.

**Screenshot 4**

<img src="screenshots/releaseNotes/Wet-Sign3.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

> The above **Screenshot** represent that **Uploading the Wet-Signed Document**.

---

### Step 4: Submission and Download

- After clicking **Confirm**, The uploaded document is **automatically** submitted.
- The sender and recipient can view the submitted document.
- The document can be downloaded as a **ZIP file** for record-keeping or sharing purposes.

**Screenshot 5**

<img src="screenshots/releaseNotes/Wet-Sign4.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

> The above **Screenshot** represent that **how to Submit and Download the Document**

---

**Demo Video:**
<!-- Inline HTML in Markdown file -->
<style>
.video-wrap {
  border: 2px solid #000;
  border-radius: 4px;
  width: 100%;
  max-width: 800px;
  overflow: hidden;
  margin-bottom: 1rem;
  line-height: 0; /* removes iframe gaps */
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
    src="https://www.youtube.com/embed/OK5b1D0_khs"
    title="Demo Video"
    allowfullscreen>
  </iframe>
</div>

> The above **Video** represent that how to **Create a wet-sign document and send it to a recipient**.

© Doculan by [Virtualan Software](https://www.virtualan.io)