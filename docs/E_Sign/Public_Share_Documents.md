# How to Use Public Document Sharing?

The **Public Document Sharing** feature in Doculan allows users to share documents with external recipients through a publicly accessible link without requiring them to sign in to Doculan. Users can configure link expiration, enable or disable document downloads, request visitor email verification, and generate a shortened URL using the Tiny URL option.

Doculan also provides link activity information, including the number of views, downloads, and identified visitors, allowing users to monitor document access.

## Steps to Share a Document Using a Public Link

### Step 1: Navigate to Documents

1. Navigate to the **Documents** section.
2. Open the folder containing the document you want to share.
3. Locate the required document.

<img src="screenshots\Public Document\Share Document.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

---

### Step 2: Open the Share Document Option

1. Click the **Action** menu (three-dot menu) next to the document.
2. Select **Share**.
3. The **Share Document** window will appear.
4. Select **Share via Public Link**.

<img src="screenshots\Public Document\Choose Share Option.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

This option allows you to create a link that anyone with access to it can use to open the document.

---

### Step 3: Configure Public Link Settings

In the **Public Link** window, configure the following settings according to your sharing requirements.

**1. Expiry Date**

- Select an expiry date for the public link.
- The link remains accessible until the end of the selected date.
- Once the expiry date is reached, the link will no longer be available.

**2. Never Expire**

- Enable the **Never Expire** option to keep the public link active without an end date.
- When enabled, the link will remain active until it is manually disabled.

**3. Allow Download**

- Enable this option to allow visitors to download a copy of the shared document.
- Disable this option when visitors should only be able to view the document.

**4. Ask for Visitor Email**

- Enable this option to require visitors to enter their email address before opening the document.
- Visitors must provide their email address to proceed with document access.

**5. Enable Tiny URL**

- Enable this option to generate a shortened URL instead of sharing the full public link.
- This makes the link easier to share through messages, emails, and other communication channels.

<img src="screenshots\Public Document\Configure permission.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

---

### Step 4: Create the Public Link

1. Review the configured public link settings.
2. Click **Create Public Link**.
3. Doculan generates a public sharing link.
4. The generated link will be displayed in the **Public Link** window.
5. Copy the link and share it with the intended recipients.

After creating the public link, users can manage the link and monitor its activity through the Public Link window.

**The generated public link provides the following actions:**

- **Open Link:** Opens the generated public document link.
- **Copy Link:** Copies the public URL for sharing.
- **QR Code:** Provides a QR code associated with the public link.

<img src="screenshots\Public Document\Generate Public Link.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling"><br>

<img src="screenshots\Public Document\QR Code Share.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

---

## Step 5: View the Shared Document
When recipients open the public link, the document is displayed in the Doculan public document viewer.

The viewer provides the following actions:
- **Print:** Allows visitors to print the document.
- **Download:** Allows visitors to download the document, depending on the configured download permission.
- **Full Screen:** Allows visitors to view the document in full-screen mode.
- **Exit:** Allows visitors to exit the document viewer.
If the Ask for Visitor Email option is enabled, visitors must identify themselves before accessing the document.

<img src="screenshots\Public Document\View Document.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

---

## Step 6: Track Document Engagement
Doculan automatically updates the sharing analytics as visitors interact with the public document.

**Doculan provides the following activity details:**

- **Views:** Displays the total number of times the document has been viewed through the public link.
- **Downloads:** Displays the total number of document downloads.
- **Identified Visitors:** Displays the number of visitors identified through the email verification option

<img src="screenshots\Public Document\Analytics.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

These analytics help document owners understand how recipients interact with shared documents.

---

## Important Notes

- Anyone with access to the public link can open the document without signing in to Doculan.
- Configure the expiry date or Never Expire option according to your sharing requirements.
- Disable Allow Download when you want visitors to view the document without downloading a copy.
- Enable Ask for Visitor Email when visitor email identification is required.
- Disabling the public link prevents further access through that link.
- If a document already has an active public link, disable it before sharing the same document through the Share via Email option.

<img src="screenshots\Public Document\Restricted.png" style="border:2px solid black; border-radius:4px; width:100%; max-width:800px;" alt="PDF Scrolling">

> Note: When a document already has an active public link, the Share Document window displays a notification indicating that the existing public link must be disabled before sharing the document through the Single or Bulk email-sharing options.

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
    src="https://www.youtube.com/embed/8q4igE8VAM8?si=3sgkWP-OGX5md_8c" 
    title="Demo Video"
    allowfullscreen>
  </iframe>
</div>

© Doculan by [Virtualan Software](https://www.virtualan.io)