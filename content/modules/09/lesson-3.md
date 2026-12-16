## Three Kinds of PDF

!!! keypoints "Key points"
    - A scanned PDF is a picture of a page. Screen readers can't read it.
    - An untagged PDF has text but no structure.
    - A tagged PDF has headings, reading order, and labeled fields that assistive technology can use.

PDFs look the same on screen whether or not they're accessible. Underneath, they come in roughly three kinds.

A **scanned PDF** is an image of paper. There's no text in it at all, only pixels shaped like letters. A screen reader finds nothing to read, and zooming just makes the picture blurry. If you can't highlight a word with your cursor, this is probably what you have.

An **untagged PDF** has real text, usually because it was exported from a word processor without accessibility settings. A screen reader can read the words, but it may read them in the wrong order, run columns together, and skip over form fields it can't identify.

A **tagged PDF** carries a hidden structure that says what each piece is: heading, paragraph, list, table, form field, image with alt text. The PDF Association describes PDF/UA, the international standard for accessible PDFs, as a way of making PDFs that conform to WCAG (PDF Association, n.d.). **A fillable intake form needs to be this kind, with labels on every field.**

### Checking a PDF

!!! keypoints "Key points"
    - Try to select the text. If you can't, it's a scan.
    - Acrobat Pro and the free PAC checker can find many problems.
    - Automated checks miss things, just as they do on websites.

Start with a quick test: open the PDF and try to highlight a sentence. Then press Tab and see whether the cursor moves through the form fields in a sensible order.

For a fuller check, Adobe Acrobat Pro includes an accessibility checker and tools to fix what it finds (Adobe, 2026). PAC, a free PDF accessibility checker from axes4, is widely used too. Its 2026 version was in beta as of late 2025 (PDF Association, 2025). Both will catch missing tags, missing alt text, and unlabeled fields.

Like the website checkers in Module 4, PDF checkers can't tell whether your alt text makes sense or whether the reading order matches the meaning. **A clean report means the checker found nothing it knows how to find.** If you can, ask a screen reader user to try the form, and pay them for their time.

### Make It a Web Page

!!! keypoints "Key points"
    - Many PDFs are easier to replace than to fix.
    - A web page or web form works on phones, with screen readers, and with zoom.
    - Keep a PDF only if there's a real reason for one, such as printing.

Fixing a PDF properly takes time and, for complex forms, skill. Often the better move is to stop using the PDF.

A welcome letter, a fee policy, or directions to your office can live on a web page. An intake form can live in your portal or a form builder. A web page reflows on a phone, works with screen readers, and responds to the client's own text size settings. **Most PDFs on a therapy website could be web pages.**

Keep a PDF when people need to print it or when a third party requires one. Then make it tagged, and offer the same information another way. Module 8 covered the writing. This module covers the container.
