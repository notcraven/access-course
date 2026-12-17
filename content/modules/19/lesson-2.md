## Three Kinds of Testing

!!! keypoints "Key points"
    - Automated tools find some problems quickly and miss many others.
    - Manual review by a skilled person catches what tools can't.
    - Testing with disabled users finds problems the other two miss.

An audit is a structured check of how well something meets an accessibility standard. Good ones combine three kinds of testing.

Automated tools, like the WAVE checker from Module 4, scan code for known patterns. The W3C, which publishes WCAG, says such tools "can not *determine* accessibility, they can only *assist* in doing so," and that human judgment is required (W3C Web Accessibility Initiative [WAI], 2024b). The Department of Justice says the same: a clean report doesn't necessarily mean everything is accessible (U.S. Department of Justice [DOJ], 2022).

Manual review means a trained person works through the site with a keyboard, a screen reader, zoom, and the WCAG success criteria. User testing means people with disabilities try real tasks, like booking a consultation. The W3C says involving users finds usability problems that a conformance check alone won't find, and also that it can't, by itself, tell you whether a site conforms (WAI, 2024a). **You need both kinds of human testing, plus the tools.**

### How a Careful Audit Works

!!! keypoints "Key points"
    - The W3C publishes a free method for evaluating a site against WCAG.
    - It defines the scope, samples pages, tests them, and reports.
    - A small site can be tested in full.

The W3C's WCAG Evaluation Methodology, called WCAG-EM, describes how a careful evaluator works. Version 2.0, published in July 2026, has five steps (World Wide Web Consortium [W3C], 2026):

1. Define the scope: which site, which WCAG version and level.
2. Explore the site: its common pages, key functions, and technologies.
3. Choose a representative sample of pages, plus some random ones.
4. Evaluate the sample.
5. Report the findings.

**A therapy practice's website is usually small enough to test every page.** WCAG-EM says small products can skip sampling and be evaluated in full (W3C, 2026). Make sure "every page" includes your contact form, your booking flow, and the intake forms clients reach from your site.

### What a Good Report Looks Like

!!! keypoints "Key points"
    - It names the standard, version, and level it tested against.
    - It lists each problem, where it is, who it affects, and how to fix it.
    - It's dated and says how testing was done.

A useful report tells you what to fix, in what order, and why. Look for these:

- The standard, version, and level tested, such as WCAG 2.1 Level AA
- Which pages and processes were tested, and the date
- How testing was done: tools, assistive technology, and whether disabled people took part
- Each problem with its location, the WCAG criterion, who it affects, and a suggested fix
- Some sense of priority

**A one-page certificate with a badge is a sales document, and it tells you very little.**
