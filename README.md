# PDF Stack

**Combine multiple PDFs into one file and print them all at once.**

## [Open PDF Stack for free →](https://wrekafekt.github.io/pdf-stack/)

No downloads. No installation. No account. No subscription.

Use PDF Stack in your web browser on a Windows PC or Mac. Your documents are processed on your own device, not uploaded to a server. All you need is your PDF files and a printer if you want paper copies.

## How to use it

### 1. Open the website

Click [Open PDF Stack](https://wrekafekt.github.io/pdf-stack/). You will see a **Document queue** on the left and a **Document preview** on the right (on smaller screens they are stacked vertically).

Want to try it without using your own files? Click **Try sample PDFs** at the top. Three example documents will appear in the queue. Click **Clear queue** when you're ready to use your own.

### 2. Add your PDF files

1. Click the blue **+ Add PDFs** button.
2. Find the PDFs on your computer. Open your Downloads or Documents folder if you aren't sure where they are saved.
3. Select your PDFs. To select multiple files, hold **Ctrl** on Windows or **Command (⌘)** on Mac while you click each file.
4. Click **Open** in the file picker.

You can also drag PDF files from your File Explorer (Windows) or Finder (Mac) into the dashed box marked **Document queue**. Add more files at any time by clicking **+ Add PDFs** again.

### 3. Put the documents in the order you want

The list goes from top to bottom. The first PDF listed becomes the first pages in the combined document.

- Click a document to preview it on the right.
- Click **↑ Up** or **↓ Down** to move that document. You can also drag it up or down in the list.
- Click **Remove** to take a selected document out of the queue. This does **not** delete the original file from your computer.
- Use **Prev**, **Next** and the zoom menu to review the pages.

The blue page count below the list shows how many total pages will be in your combined PDF.

### 4. Merge and save one PDF

1. Click **Merge and save PDF**.
2. PDF Stack combines all the documents in the order shown.
3. Your browser downloads a file named `PDFStack-merged.pdf`. Look in your Downloads folder, or click **Download PDF** in the green result box if the automatic download was blocked.

That's it! You now have one PDF that contains all your original documents. Your original files are untouched.

### 5. Print the entire batch

You do **not** have to save the file before printing.

1. Click the blue **Open merged PDF to print** button in PDF Stack.
2. A new tab opens containing your combined PDF. (If your browser blocks the new tab, click **Open / print PDF** in the green result box.)
3. Click the printer icon in the PDF viewer, or press **Ctrl + P** on Windows / **Command (⌘) + P** on Mac.
4. Choose your printer, copies, paper size and any page range you want. Select **All pages** to print every document in the batch.
5. Review the print preview, then click **Print**.

PDF Stack does not send anything to your printer until you confirm the browser's print dialog.

### 6. Start a new batch

Click **Clear queue** to remove every document from PDF Stack. This does not delete the originals, the merged file you downloaded, or any pages you've already printed.

## Frequently asked questions

| Question | Answer |
| --- | --- |
| Do I have to pay? | No. PDF Stack is free to use. |
| Do I have to install anything? | No. The [web version](https://wrekafekt.github.io/pdf-stack/) runs in your browser. |
| Are my PDFs uploaded? | No. The website downloads its own PDF-processing tools; your selected documents are processed locally in browser memory. |
| Can I use it without an internet connection? | Yes, after the website finishes preparing its offline files. Look for **LOCAL PROCESSING · OFFLINE READY** at the top. You can then reopen it offline in the same browser, provided its cached site data hasn't been cleared. |
| Will merging change or delete my files? | No. PDF Stack creates a new combined file and leaves the originals untouched. |
| Can I merge a password-protected PDF? | Not in this version. Open the original in a trusted PDF reader and use an unprotected copy if you have permission to do so. |
| Can I edit the text inside a PDF? | Not right now. This is a reader, merger and print helper, not a PDF text editor. |
| Can I use it on my phone? | The web interface adjusts to smaller screens. Printing and saving depend on your phone's browser and printer support. For the easiest experience, use a computer. |

**Privacy note:** The website is hosted on GitHub Pages, which serves the public application files. It does not receive or store the PDF documents you choose. PDF Stack itself includes no analytics or third-party scripts loaded from the internet. Do not use a shared computer for confidential documents unless you trust it.

## Something not working?

| Problem | What to do |
| --- | --- |
| I can't find the merged PDF. | Look in your browser's Downloads list or your computer's Downloads folder. You can also click **Download PDF** again. |
| Nothing happens when I click print. | Check for a blocked pop-up notification. Click **Open / print PDF** in the green result box, then print from the PDF viewer. |
| My printer isn't listed. | Make sure your printer is connected and available in your computer's printer settings. PDF Stack uses the same print options as your browser. |
| A file won't open. | Check that it is actually a PDF and that it opens in another PDF reader. Password-protected or damaged PDFs may be rejected. |
| A large batch is slow. | Give it a moment. Since processing happens on your device, very large PDFs can use a lot of memory. Try a smaller batch if the browser struggles. |
| Offline mode isn't ready yet. | Leave the website open while it finishes preparing its files. Wait for the **OFFLINE READY** label before disconnecting. |

## Optional: Desktop edition (Windows and macOS)

Most people should use the [web version](https://wrekafekt.github.io/pdf-stack/). If you prefer a standalone desktop interface, there is also an offline Python prototype. **The desktop download is source code, not a prebuilt installer.**

1. Install Python **3.12** from [python.org](https://www.python.org/downloads/), if you don't already have it.
2. [Download the desktop ZIP](https://wrekafekt.github.io/pdf-stack/PDFStack-v0.1-source.zip) and unzip/extract it.
3. **Windows:** open the extracted `PDFStack` folder and double-click `run_windows.bat`.
4. **Mac:** open Terminal, type `cd ` (with a space), drag the extracted `PDFStack` folder into Terminal, press Enter, then type `bash run_macos.command` and press Enter again.
5. The first launch uses the internet to install the required Python packages. The desktop edition runs offline after that.

The ZIP includes its own README with developer build instructions and sample PDFs. Native Windows/macOS builds and physical printers have not been tested yet; the web edition is the easiest option.

---

<details>
<summary><strong>For developers: running and deploying the web version</strong></summary>

### Run locally

From the repository directory, run `python -m http.server 8000`, then open `http://localhost:8000` in a browser. The service worker caches only the public application files to support offline use. It does not cache selected PDF documents. Clear the queue or close the tab to release them.

### Deploy to GitHub Pages

This repository is already deployed at [wrekafekt.github.io/pdf-stack/](https://wrekafekt.github.io/pdf-stack/).

To host your own copy, fork or clone the repository, then go to **Settings → Pages → Deploy from a branch → main → / (root)**. No backend or API keys are needed. Keep credentials and `node_modules` out of the repository. The included public assets require normal JavaScript module and WebAssembly MIME types, which GitHub Pages provides.

### Implementation and limitations

PDF.js renders the preview; PDF-lib copies pages into a new PDF. This preserves the page content rather than turning the entire PDF into a screenshot. The merge does not preserve valid original digital signatures. Advanced XFA forms, bookmarks, OCR and annotation editing are outside the prototype's scope. Printing depends on the browser PDF viewer and installed printer driver.

### Third-party code

PDF.js 5.6.205 (Apache 2.0) and PDF-lib 1.17.1 (MIT) are vendored from npm. See [`vendor/`](vendor/) and [`vendor/NOTICES.md`](vendor/NOTICES.md) for notices.

### Verification

Tested in headless Chromium: local and sample PDF loading, page rendering, reordering, merged six-page download, print-viewer handoff, clear queue, 390-pixel mobile layout, and offline reload and merging after cache preparation. Merged output content and order were checked. No unexpected external requests were observed. The live GitHub Pages deployment was also tested with the three example documents and successfully created a six-page merged PDF. Other browser engines and actual physical printing have not been tested.

</details>
