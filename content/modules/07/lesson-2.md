## WordPress Themes

!!! keypoints "Key points"
    - WordPress themes can carry an "Accessibility Ready" tag after a review.
    - The requirements were updated in 2026 to follow WCAG more closely.
    - The tag is a good sign, and it doesn't guarantee your site meets WCAG.

WordPress has an "Accessibility Ready" tag for themes in its official directory. Themes with the tag have been reviewed against a set of accessibility requirements. In May 2026, the WordPress accessibility team updated those requirements to follow WCAG more closely. New requirements cover things like reflow and resizing, content that appears on hover or focus, and not recommending inaccessible plugins (WordPress Accessibility Team, 2026).

To find one, go to **Appearance > Themes > Add New Theme** and use the **Feature Filter** to select **Accessibility Ready**. **The tag means the theme was built with care. It doesn't mean your finished site will pass.** That part depends on what you put in it.

### Alt Text and Headings in WordPress

!!! keypoints "Key points"
    - Add alt text in the Image block's settings, or in the Media Library to set a default.
    - Mark purely decorative images as decorative.
    - Use the Heading block and choose the level for its place in the outline.

**Alt text.** Select an image in the block editor. In the block settings sidebar, on the **Content** tab, fill in **Alternative text**. If the image is purely decorative, check **Mark as decorative** so screen readers skip it (WordPress.org, n.d.). Alt text added in the **Media Library** becomes the default whenever you insert that image somewhere new. Alt text added in the block applies only to that page.

**Headings.** Use the **Heading** block and pick its level: H2 for major sections like "About me" and "Services," and H3 for items under them, like "Trauma therapy" or "Grief counseling." Your page title is usually the H1, and it should be the only one. **Choose the level for its place in the outline, and never just because you want that size of text.** Change the size in your theme's styles instead.

### Plugins

!!! keypoints "Key points"
    - WP Accessibility can fix some common theme problems and flag missing alt text.
    - Its own developer says it won't make a site meet accessibility guidelines.
    - Avoid overlay plugins that promise compliance.

The WP Accessibility plugin, by Joe Dolson, adds fixes for common theme problems: skip links, visible focus outlines, labels for search fields, and warnings when an image is missing alt text. It's free and widely used. Its own page says it isn't intended to make a site comply with any accessibility guidelines, and that many problems can only be fixed in the theme itself (Dolson, n.d.).

**That honesty is a good sign.** Be wary of any plugin that promises to make your site compliant with one click. Module 2 covered why overlays don't work and what the FTC said about one company's claims.

The 2025 version of this course listed Yoast SEO and Disable Comments as accessibility plugins. They're useful for other things, and they aren't accessibility tools.
