# Task 1 A — HTML Email Compatibility Review

## Email 1 — DTP LPGA Entry Email 2-2

<img src="./_readme/preview.png" alt="Email Preview" width="600">

## Overview

### Overall Assessment

The original email appears to have been exported from a template/vendor platform. As a result, it contains several editor-specific elements that are not required for the final HTML email.

- Comments
```html
<!-- Brand Header from TemplateLibrary --><!-- ============================================================= --><!-- IBSRELA header banner + hero — plug-and-play section          --><!-- Navy panel: #262262                                            --><!-- ============================================================= --><!-- Top part: border on top + sides, no bottom -->
```

- Custom data attributes
```html
data-sol-section
data-sol-column
data-sol-element
data-sol-el-type
```
These elements can be safely removed without affecting the email structure or rendering.

In addition, the following structural issues were identified:

- CSS style breaking, causing some links to appear blue instead of the intended black color
- Preheader using only a Markup
- Some links contained only placeholder markup (`href="#"`)
- Some images contained generic or incorrect alternative text.

### Accessibility Review

The updated HTML includes accessibility improvements such as:

- Document language declaration
- Heading hierarchy
- Improved alternative text
- Decorative images marked appropriately
- Layout tables using `role="presentation"`
- Semantic email wrapper (`role="article"`)

The original HTML was reviewed and updated for compatibility with major email clients, including Microsoft Outlook, Gmail, Apple Mail, iOS Mail, Android email clients, and Dark Mode environments.

The work included structural HTML corrections, Outlook-specific compatibility improvements, responsive behavior review, accessibility enhancements, image optimization, link validation, and cross-client rendering tests in Email on Acid.

The updated version preserves the intended visual design while improving code quality, maintainability, accessibility, and email-client compatibility.

### 1. Added HTML5 DOCTYPE
A standard HTML5 DOCTYPE has been added.

`<!DOCTYPE html>`

This ensures the document is rendered in standards mode across modern email clients and improves HTML validation.

### 2. Removed Duplicate Viewport Declarations
The document contained seven viewport meta tags. The `<head>` section now contains a single viewport declaration.

Duplicate viewport tags are unnecessary and may create inconsistent behavior in some rendering engines. A single declaration follows current HTML best practices.

### 3. Fixed Invalid CSS
The stylesheet contained orphan CSS declarations:

```css
color: #333333;
text-decoration: none;
```

These properties existed outside any selector, making the stylesheet syntactically invalid.
As a result, some links were displayed in blue instead of the intended black. This was particularly visible in the footer.

The orphan declarations were moved into an explicit `a` selector. Since they appeared immediately before the existing `a:hover` rule, they were most likely intended to be part of the anchor styling.

Correcting the CSS improves maintainability, prevents parser errors, and restores valid stylesheet syntax.

<img src="./_readme/03-css.png" alt="" width="600">

### 4. Reorganized the HTML Declaration
The HTML declaration was expanded to include standard HTML email namespaces and language attributes. 

While the simplified `<html>` declaration is valid, the expanded version is considered a best practice for HTML emails, particularly for Outlook compatibility.

- `lang="en"` identifies the document language for screen readers and accessibility tools.
- `xmlns="http://www.w3.org/1999/xhtml"` aligns the document with standard XHTML email markup.
- `xmlns:v` declares the VML namespace required for Outlook-specific VML elements.
- `xmlns:o` declares the Microsoft Office namespace used by Outlook-specific Office settings.

This change does not affect rendering in most email clients but aligns the document with common HTML email conventions.

### 5. Reformatted and Optimized the HTML
The document was reformatted using consistent indentation and spacing, improving readability, debugging, code reviews, and future maintenance without intentionally changing the visual rendering.

The following cleanup was also performed:

- Closed incomplete or unclosed HTML elements.
- Added the Apple-specific meta tag that helps prevent message reformatting.
- Added a format-detection meta tag to prevent telephone numbers, addresses, dates, email addresses, and URLs from being automatically converted into links where supported.
- Removed unnecessary `<div>`, `<tbody>`, and `<span>` elements where they did not provide a structural or compatibility benefit.
- Removed nested `<span>` elements where the same result could be achieved with a single element.
- Removed duplicated elements and attributes.
- Resolved conflicting styles by preserving the declaration that should take precedence.
- Removed empty `class=""` and `style=""`

### 6. Improved Heading Semantics
The attributes `role="heading"` and the appropriate aria-level values were added to visual headings.

Compatible screen readers can use these attributes to announce the document hierarchy and allow users to navigate between sections more efficiently.

Support varies by email client, but clients that do not support these attributes generally ignore them without affecting the layout.

### 7. Empty Title Element
Original
`<title>Email</title>`

Updated
`<title></title>`

The generic placeholder title has been removed.

For HTML emails, the subject line and preheader are provided by the email platform rather than the HTML title, so this change has no direct rendering impact, but some email clients may expose the document title as part of the preview text or browser tab title.

However, it is important to keep the `<title>` element because some validators report an incomplete `<head>` when the element is omitted.

### 8. Added `target="_blank"` to External Links
External links were updated to use `target="_blank"`.
This allows recipients to open referenced content without replacing the email in their browser.
Some email clients may still ignore this attribute and control link behavior themselves.

### 9. Document Language
The email previously used `lang="und"` and `dir="auto"` on the email container.

Since the content is entirely in English, these attributes were updated to `lang="en"` and `dir="ltr"`.
This improves language detection, pronunciation in screen readers, and text-direction handling.

### 10. Incorrect Alt Text
One image previously used the generic alternative text "Image". It was replaced with a descriptive alternative text reflecting the image content: `"Golfer preparing to take a shot on the course... BECAUSE IBSRELA CAN"`.

<img src="./_readme/10-alt.png" alt="" width="600">

### 11. Image URL Containing Spaces
Two hosted image URLs contained spaces in their filenames.

Although many clients automatically encode spaces, using `%20` is more reliable and avoids potential inconsistencies between email clients and hosting environments.

- https://solstice-public-forever.s3.us-east-1.amazonaws.com/permanent_assets/d15e2d2c0969402f921f994d74ebe6e2_Email_Primary%20column%20golf.png
- https://solstice-public-forever.s3.us-east-1.amazonaws.com/permanent_assets/07e026f4cc9b4a0a80f3874092165b59_Swoosh%20Desktop-light-Blue.png

Note: The updated HTML references local image assets included with this submission. They were updated as part of the optimization process.

### 12. HTML Image Height Attribute
Several images previously included: `height="auto"`

Although many email clients ignore this value, `auto` is not a valid HTML value for the `height` attribute.

The invalid HTML attribute `height="auto"` was replaced with the intrinsic height value. The responsive CSS declaration `height:auto` was intentionally preserved.

### 13. Image Best Practices

For HTML email, images should ideally be exported at their displayed dimensions (1×) to minimize file size.

If improved sharpness on high-density (Retina) displays is desired, images may be exported at 2× their displayed dimensions and rendered at half their intrinsic size.

For digital content, image dimensions (pixels) are more important than the embedded DPI value. The DPI metadata does not affect how images are rendered in email clients.

Images displayed at non-integer scaling ratios (for example, 1.5×) may appear slightly blurred. In Microsoft Outlook, fractional scaling can also contribute to thin white gaps appearing below or beside images.
Whenever possible, images should be displayed at integer scaling ratios (1× or 2×) to maximize rendering quality.

If an image is intended to blend seamlessly with the email background, use transparency instead of baking the background color into the image. This allows the image to adapt better in clients that modify background colors in Dark Mode (for example, the hero and swoosh images).

<img src="./_readme/13-image-bg-a.png" alt="" width="600">

<img src="./_readme/13-image-bg-b.png" alt="" width="600">

For logos, consider including a background that matches the surrounding email or adding a subtle shadow or glow. This helps preserve visibility in email clients that modify background colors in Dark Mode.

<img src="./_readme/13-logo-b.png" alt="" width="600">

- Original Images Size: 773 KB
- Updated Images Size: 211 KB

### 14. Alternative Text Optimization

A known limitation in Safari-based email clients, including Apple Mail on iPhone and Outlook for Mac, is that visible fallback alt text may not be displayed when the complete text does not fit inside the image area.

This limitation affects the visual fallback text shown when images are disabled. It does not prevent screen readers or VoiceOver from accessing the image’s alt attribute.

The ideal approach is to use short, concise, and descriptive alternative text. Important campaign copy should not exist exclusively inside an image and should also be available as live HTML text whenever possible.

The alternative text was reviewed and adjusted to maximize its visible size within the available image area.

For the IBSRELA logo, a 9 px fallback font size was required for the complete text to fit. However, text this small may be difficult to read. From an accessibility perspective, a shorter alt description at a more readable size would generally be preferable.

<img src="./_readme/14-alt-safari.png" alt="" width="600">

The fallback text color for the Ardelyx logo and golfer image was changed to white because black did not provide sufficient readability against the image container background.

<img src="./_readme/14-alt-color.png" alt="" width="600">

These visual fallback adjustments do not change how screen readers announce the alternative text.

### 15. Special Characters
Special characters such as bullets were encoded as HTML entities where appropriate to improve rendering consistency across email clients, particularly Microsoft Outlook.

### 16. Controlled Email Address Styling
The footer email address was converted into an explicit `mailto:` link so that its color and text decoration could be controlled consistently in Outlook.

Zero-width joiners (`&zwj;`) and zero-width spaces (`&#8203;`) were also inserted to reduce Outlook's automatic reformatting of the displayed address.

### 17. Added Bulletproof VML Buttons for Outlook

The original CSS-based CTAs did not render correctly in Outlook 2019/2021 because these clients use the Microsoft Word rendering engine.

Outlook-specific VML buttons were added for Find Out Why.

### 18. Known Outlook Limitation: Nested VML RoundRect
In the email we have a purple box with rounded corner and inside a CTA with rounded corners.
In Outlook, achieving this layout would require nesting one VML RoundRect inside another, this causes rendering issues (the CTA becomes misaligned), to avoid this problem the CTA was prioritized, while the purple container intentionally uses square corners in Outlook to ensure consistent rendering.

## Items Requiring Confirmation

### 1. Preview Text
The hidden preheader previously contained: `Preview text` and was updated to `"Enjoying the view... because IBSRELA can"`, using the hero banner copy.

Please confirm the final preheader copy.

### 2. Confirm Updated URLs
These links previously used the placeholder `href="#"`. They were updated using the URLs currently available on the Ardelyx website. Please confirm that these are the correct production URLs.
- Medication Guide: https://ardelyx.com/wp-content/uploads/2021/11/IBSRELA-Prescribing-Information-1.pdf#page=14
- Prescribing Information: https://ardelyx.com/wp-content/uploads/2021/11/IBSRELA-Prescribing-Information-1.pdf
- Privacy Policy: https://ardelyx.com/privacy-policy/

### 3. Placeholder Links
The following links still use only the placeholder `href="#"`:
- View in Browser
- Unsubscribe

Please confirm whether these URLs are automatically populated by the deployment platform.

If these links are populated dynamically by the deployment platform, please provide the appropriate placeholder for each one.

If not, they should be replaced before production deployment.

---

# Quality Assurance Checklist

The emails were tested for:

- Client compatibility through Email on Acid
  - Original EOA preview: https://app.emailonacid.com/app/acidtest/dVugTlVBfPYfwyjHO9rFyOzXBbbcBzfKGtzRsbEnkzaWt/list
  - Updated EOA preview: https://app.emailonacid.com/app/acidtest/K1l41gxD9vxWb9Du8ACdUN4WGu6flE9K9moZ7VLcY9jEo/list
- No unused image assets
- Images optimized for file size and rendering quality
- Content and layout review
- Email without images (test alt)
- Preheader implementation
- Links
- HTML validation using the W3C Markup Validator
- WCAG contrast review (EOA Test)

## Most Relevant Email Clients Tested

1. Windows - Outlook Microsoft 365: Uses the Microsoft Word rendering engine and is the most challenging client for HTML emails.
2. Windows - Outlook 2021/2019: Still widely used in corporate environments.	
3. macOS - Apple Mail: One of the most popular email clients for Apple users.	
4. macOS - Outlook for Mac: Has different rendering behavior compared to Outlook for Windows.	
5. iPhone - Apple Mail (Latest iOS): One of the most widely used mobile email clients.	
6. iPhone - Gmail App: Uses Gmail's own rendering engine on iOS.	
7. Android - Gmail App: Represents the majority of Android email users.	
8. Android - Outlook App: Commonly used in corporate environments.	
9. Web -	Gmail (Chrome): The most important webmail client.	
10. Web -	Outlook.com: Important for Microsoft account users.	
11. Web -	Yahoo Mail: Still relevant for certain audiences.	