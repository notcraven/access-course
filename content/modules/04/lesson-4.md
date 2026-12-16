## Understandable

!!! keypoints "Key points"
    - Pages should behave the way people expect.
    - Forms need labels and clear error messages.
    - Plain language helps everyone, and it isn't "dumbing down."

Understandable is about clarity. Is your site full of therapy jargon? Do things happen that the reader didn't ask for?

| Criterion | Level | What it asks |
| --- | --- | --- |
| 3.1.1 Language of Page | A | The page's language is set, so screen readers pronounce it correctly |
| 3.2.1 On Focus | A | Nothing changes just because something receives focus |
| 3.2.2 On Input | A | Changing a setting doesn't jump the reader somewhere new without warning |
| 3.3.1 Error Identification | A | Form errors are described in text |
| 3.3.2 Labels or Instructions | A | Form fields have labels or instructions |
| 3.3.7 Redundant Entry | A | People don't have to type the same information twice in one process |
| 3.3.8 Accessible Authentication (Minimum) | AA | Logging in doesn't depend on memorizing or solving a puzzle, unless there's help or another way |

These are from WCAG 2.2 (World Wide Web Consortium [W3C], 2024). Redundant Entry and Accessible Authentication are new in 2.2, and both matter for client portals and intake.

**Plain language isn't in the AA list.** WCAG's reading level criterion is AAA (W3C, 2024). It's still one of the most useful things you can do. "Services for teens" is clearer than "developmentally appropriate adolescent interventions," and clients searching at 2 a.m. will thank you. Module 8 covers plain language in depth.

### Robust

!!! keypoints "Key points"
    - Robust means your site works with assistive technology now and later.
    - Standard building blocks usually take care of it.
    - Real text beats pictures of text, and "fix-it" plugins can break things.

Robust means content can be interpreted by a wide range of browsers and assistive technologies (W3C, 2024). Its main criterion, 4.1.2 Name, Role, Value, asks that every control tell assistive technology what it is and what it does. Standard form fields and buttons already do this. Custom widgets often don't.

Think of robust like a house's foundation. A few habits keep it strong:

- Type your text. A scan of your business card in the footer can't be read by a screen reader.
- Use your platform's built-in blocks for buttons, forms, and headings, instead of building them out of images.
- Skip plugins that promise to fix accessibility in one click. Module 2 explained why.

**Robust is the principle you control least directly, so choose well-made templates and avoid workarounds.** Module 7 covers choosing a theme.
