# Frame Builder: how to update it

The Frame Builder is `frame-builder/index.html` plus the `frame-builder/vendor/`
folder (the two PDF libraries). Styles, scripts and images are inside `index.html`. It is live at
alldoorsupply.com/frame-builder/ and linked from the Resources page.

## To update it

1. On github.com, open this repository and go into the `frame-builder` folder.
2. Click **Add file > Upload files** and drop in the new `index.html`
   (it must be named exactly `index.html`). Or open `index.html` and use the
   pencil icon to edit it in place.
3. Click **Commit changes**. The site updates in about a minute.
4. Open alldoorsupply.com/frame-builder/ (hard refresh: Ctrl/Cmd + Shift + R),
   press **Send to Alldoor**, fill in the form and send to test. See "Testing" below.

Only change `index.html` (and `vendor/` if a new package ships new libraries). Everything else in the repository is the website, and
a commit to it goes live right away.

## Always start from the copy in GitHub

Download `index.html` from GitHub, edit that, and upload it back. Do not start
from an older copy kept on a computer.

When a new package arrives from the tool's developer (the `web/` folder), it posts to
`/send-quote.php`, which can't run on this host. Re-apply these edits:
- Search for `ALL DOOR SEND SETTINGS`. Set `QUOTE_ENDPOINT` to the Formspree URL
  (`https://formspree.io/f/mvkrovna`, the "Frame Builder Submissions" form; the site's other forms use `myeeagvo`) instead of the `send-quote.php` line.
- In the Send code under it, keep the `_gotcha`, `_replyto`, `_subject` and `page`
  fields and the `Accept: application/json` header on the `fetch` call, and check
  the reply's `ok` value.
- Replace the package's first line (a preview wrapper) with a normal `<head>`, and keep
  the title and link-share tags.
The `server/` and `pdf-forms/` folders in the package are not used here.

## How sending works

- The Send button creates the PDF in the visitor's browser and posts it to
  Formspree (the same service behind the website's contact and quote forms).
- Formspree emails the drawing to the address set in the Formspree dashboard.
  The email contains a download link to the PDF, not an attachment.
- Drawings go to their own Formspree form ("Frame Builder Submissions", mvkrovna), which emails nancy@alldoorsupply.com.
- Submissions count toward the Formspree plan's monthly limit (200 on the
  current plan, shared with all site forms). The plan renews every November 6.
  If it lapses, the Send button stops working but the tool still builds and
  downloads PDFs.
- If the visitor's send fails, the tool shows a download link and the phone
  number instead.

## Testing

After every update:
- Build a frame, then download the PDF.
- Send one job to yourself (put your own email in the Send form).
- Confirm the email arrives with a working PDF link.
- Check it on a phone as well as a computer.

## What this tool loads from the internet

- Google Fonts (optional). jsPDF and svg2pdf.js are served from `vendor/`.

If the PDF button says "The PDF tools didn't load," one of these was blocked.
