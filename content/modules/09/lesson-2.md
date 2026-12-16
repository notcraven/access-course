## Labels and Instructions

!!! keypoints "Key points"
    - Every field needs a visible label that stays put.
    - Group related questions and keep instructions next to the field they're about.
    - Mark required fields in words, with more than color.

Module 5 covered contact forms. Intake forms follow the same rules, with more at stake and many more fields.

WCAG requires labels or instructions whenever content asks for input (World Wide Web Consortium [W3C], 2024). That means a visible label for every field, one that doesn't vanish when the client starts typing the way placeholder text does. The W3C's forms tutorial adds a few practical habits: group related questions under a heading, like "Emergency contact," and put instructions such as "MM/DD/YYYY" right next to the field they're about (W3C, 2026).

Mark required fields with a word or symbol that's explained at the top of the form, such as "Required fields are marked with an asterisk." **Red text alone tells some clients nothing** (W3C, 2024).

Let browsers fill in the basics. Name, address, phone, and email can be filled in automatically by most browsers and password managers, if the form is built to allow it. WCAG calls this identifying input purpose, at Level AA (W3C, 2024). Most form builders handle it when you use their built-in name, email, and address fields. **For a client with a tremor or limited energy, that can save dozens of keystrokes.**

### Errors and Time Limits

!!! keypoints "Key points"
    - When something's wrong, say which field and how to fix it, in words.
    - Let clients review their answers before a form with legal or financial weight is submitted.
    - Time limits need a way to turn them off, adjust them, or extend them.

When a client makes a mistake, the form should say which field has the problem and describe it in text (W3C, 2024). "Please enter a date like 03/14/1985" helps. A red outline around the field doesn't help screen reader users or anyone who can't see red. And if the form knows how to fix the problem, WCAG AA says it should suggest the fix (W3C, 2024).

Consent forms and payment authorizations carry legal and financial weight. For those, WCAG AA asks for at least one safeguard: the submission can be undone, errors are checked and can be corrected, or the client can review and confirm before it's final (W3C, 2024). A review page before "Sign and submit" does the job.

Time limits are a common trap in portals. WCAG's Level A rule says that for each time limit, the user can turn it off, adjust it to at least ten times the default, or get a warning with at least 20 seconds to extend it with a simple action (W3C, 2024). **If your portal logs clients out mid-form with no warning, ask your vendor about it.**

### Logins and Repeated Questions

!!! keypoints "Key points"
    - Don't make clients type the same information twice in one process.
    - Logging in shouldn't depend on remembering or retyping a code from memory.
    - Ask your portal vendor how they meet these.

Two newer WCAG 2.2 criteria matter for portals. The first is Redundant Entry: information a client already gave in the same process should be filled in for them or available to select (W3C, 2024). An intake that asks for the client's address on page one and again on page four fails it.

The second is Accessible Authentication, at Level AA. Logging in shouldn't require a memory or puzzle test, like remembering a password or solving a puzzle, unless there's an alternative or a helper. Letting the browser fill in a password counts, and so does pasting a code (W3C, 2024). **A login screen that blocks pasting can lock out clients with memory or motor disabilities.**

You may not control your portal's login. You can ask, and Lesson 9.5 has questions you can send.

### Choosing a Form Tool

!!! keypoints "Key points"
    - Your client portal is often the best place for intake, if its forms are accessible.
    - General form builders can be accessible and may need a HIPAA business associate agreement.
    - Test any tool yourself by keyboard before clients use it.

Your options are usually your client portal's built-in forms, or a general form builder like Jotform. Either can work. Either can fail.

If a form collects health information on your behalf, HIPAA usually requires a business associate agreement with the company that hosts it. HHS lists a cloud service that stores electronic health information as an example of a business associate (U.S. Department of Health and Human Services [HHS], 2026). Jotform says it signs one for customers who've turned on its HIPAA features (Jotform, 2026). Check the current terms with any vendor before you rely on them, since plans and terms change.

**Then test the form yourself, by keyboard, before a client ever sees it.** Tab through every field, make an error on purpose, and submit. If you get stuck, a client will too.
