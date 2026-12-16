## Most Mistakes Aren't Negligence

!!! keypoints "Key points"
    - Most barriers on therapy websites come from never being taught how to avoid them.
    - The same handful of problems show up on most sites.
    - Each one has a fix that doesn't require code.

Most of the mistakes in this module aren't made out of negligence. They happen because no one ever taught people how to build an inclusive website, or even that they needed to.

The good news is that the problems repeat. In WebAIM's February 2026 scan of a million home pages, six kinds of errors topped the list: low-contrast text, missing alt text, missing form labels, empty links, empty buttons, and a missing page language (WebAIM, 2026). **If you fix the few problems that repeat, you've fixed most of what a scanner would flag.**

This module walks through the barriers therapy clients hit most often, in roughly the order they meet them.

### The Beige Abomination

!!! keypoints "Key points"
    - Pale text on a pale background is the most common failure on the web.
    - It's hard to read with low vision, a migraine, older eyes, or a bright screen.
    - Dark text on a light background, checked with a contrast tool, fixes it.

So many therapy websites use pale text on white because it looks gentle. It's soft and calm, and it's nearly impossible to read for people with low vision, older adults, or anyone reading on a bright screen. Low-contrast text turned up on 83.9% of the home pages WebAIM scanned (WebAIM, 2026).

I made mockups of a few of these for the 2025 version of this course, because I don't believe in shaming anyone who's trying their best. My favorite was the beige abomination: tan text on a cream background, and you had to lean in to read the headline. That's the test. **If you have to lean in, someone else can't read it at all.**

WCAG Level AA asks for a contrast ratio of at least 4.5:1 for regular text and 3:1 for large text (World Wide Web Consortium [W3C], 2024). You don't need to calculate it. Free tools like WebAIM's Contrast Checker do it for you: paste in your text color and background color, and it tells you whether they pass (WebAIM, n.d.).

### Text Size

!!! keypoints "Key points"
    - WCAG doesn't set a minimum font size. It asks that text can be enlarged to 200%.
    - A body text size of at least 16 pixels, and ideally 18, is a good rule of thumb.
    - Thin, light fonts make contrast problems worse.

WCAG doesn't name a minimum font size. It asks that text can be resized to 200% without breaking the page (W3C, 2024). Still, starting small makes everything harder. My rule of thumb is body text of at least 16 pixels, and 18 is even better.

Font weight matters too. A thin, elegant font at a passing contrast ratio can still be hard to read, because there's so little ink on each letter. **If your site uses a light or decorative font, check it on your phone, outdoors, before you trust the numbers.**

Very stark contrast isn't the goal either. Some readers find pure black on bright white glaring. A very dark gray on an off-white background still passes easily and is gentler on the eyes.
