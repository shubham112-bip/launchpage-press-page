# Case Study No. 8 – LAUNCHPAGE – PRESS PAGE FOR A HARDWARE START-UP'S PRODUCT LAUNCH

## 1. Project Overview

**LaunchPage** is a simple product-launch press webpage for **TerraSense Technologies**, a fictional Pune-based hardware startup introducing **TerraSense SoilSense**, an affordable soil-moisture sensor for farmers.

The page demonstrates proper HTML5 `<head>` metadata, Open Graph social preview tags, semantic HTML elements (`<header>`, `<main>`, `<section>`, `<figure>`, `<figcaption>`, `<blockquote>`, `<footer>`), a downloadable PDF press kit, and clean project folder organization.

---

## 2. Technology Used

- **HTML5** — Page structure, document metadata, Open Graph tags, and PDF download link.
- **External CSS3** — Simple responsive styling in `style.css` without any frameworks or inline styles.
- **Git and GitHub** — Version control and repository hosting (`launchpage-press-page`).

No JavaScript, CSS frameworks, or external libraries are used.

---

## 3. Project Folder Structure

```text
launchpage/
├── index.html
├── style.css
├── README.md
├── assets/
│   ├── images/
│   │   ├── sensor-main.jpg
│   │   ├── sensor-field.jpg
│   │   ├── sensor-installation.jpg
│   │   ├── sensor-closeup.jpg
│   │   ├── og-preview.jpg
│   │   └── favicon.png
│   └── docs/
│       └── press-kit.pdf
└── screenshots/
    ├── website-preview.png
    └── project-structure.png
```

All local references to CSS, images, favicon, and the PDF file use relative paths.

---

## 4. HTML Head Tags and One-Line Explanations

- `<!DOCTYPE html>` — Tells the browser to render the document in HTML5 standards mode.
- `<html lang="en">` — Declares English as the page language for accessibility and search engines.
- `<meta charset="UTF-8">` — Sets UTF-8 character encoding so text and symbols display properly.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` — Scales the page properly to match mobile and tablet screen widths.
- `<title>` — Sets the browser tab title and the main heading shown in search engine results.
- `<meta name="description">` — Gives search engines a short summary of the page to show below the title.
- `<link rel="icon" type="image/png" href="assets/images/favicon.png">` — Adds the small icon displayed in the browser tab and bookmarks.
- `<meta property="og:title">` — Sets the title displayed when the page link is shared on social media.
- `<meta property="og:description">` — Sets the short summary shown in social media link previews.
- `<meta property="og:image">` — Specifies the `1200 × 630` preview image (`assets/images/og-preview.jpg`) for social sharing.
- `<meta property="og:type">` — Identifies the shared resource type as `website`.
- `<meta property="og:url">` — Provides the public page URL (`https://example.com/launchpage/` placeholder; replace with the live deployed URL before publishing).
- `<link rel="stylesheet" href="style.css">` — Connects the external CSS file using a relative path.

---

## 5. `<figure>` and `<figcaption>` Explanation

Each of the four product photographs in the gallery is placed inside a `<figure>` element with a `<figcaption>` below the `<img>`. This semantically links each image directly to its caption so screen readers, browsers, and search engines understand that the text describes that specific photograph.

---

## 6. `<blockquote>` Explanation

The statement from founder **Aarav Kulkarni** is wrapped in a `<blockquote>` element to mark it semantically as a quotation, while the founder's name and role are placed outside the quotation.

---

## 7. Press-Kit Download Implementation

The press kit PDF is stored at `assets/docs/press-kit.pdf` and includes the company introduction, product overview, key benefits, founder quotation, Pune location, and fictional media contact (`press@terrasense-example.in`) on one readable A4 page.

It is linked in `index.html` using a relative path and the `download` attribute:

```html
<a class="download-btn" href="assets/docs/press-kit.pdf" download="TerraSense-SoilSense-Press-Kit.pdf">
  Download Press Kit (PDF)
</a>
```

---

## 8. Analytical Questions and Answers

### Q1. What happens on a mobile phone if the viewport meta tag is missing?

Without the viewport meta tag, a mobile browser treats the page like a wide desktop webpage (usually around 980px wide) and shrinks everything down to fit the phone screen. Text becomes very small, buttons are hard to tap without zooming in, and mobile CSS media queries do not work properly.

### Q2. How do title and meta description affect search results?

In search engine results, the `<title>` appears as the main clickable headline, and the `<meta name="description">` usually appears as the short summary underneath it. A clear title and description help users quickly understand what the page is about and make them more likely to click the link.

### Q3. Why is `<figure>` with `<figcaption>` better than an image followed by an ordinary paragraph?

Using `<figure>` and `<figcaption>` creates a clear HTML relationship between the image and its caption. Screen readers announce the caption as belonging to the image, and search engines recognize the text as describing that photo. An ordinary `<p>` tag after an `<img>` has no built-in connection to the image and is treated as regular text.

---

## 9. Testing Results

- **Files and Relative Paths**: Verified all 12 project files exist and all relative links to `style.css`, images, favicon, and `press-kit.pdf` return `200 OK` over a local HTTP server.
- **60-Word Summary**: Programmatically verified the product description is **exact 60 words**.
- **Semantic HTML & No Inline CSS**: Verified all 4 gallery photos use `<figure>` + `<figcaption>`, founder quote uses `<blockquote>`, all 13 required `<head>` tags are present, and `index.html` has `0` inline `style` attributes.
- **PDF Download**: Verified `assets/docs/press-kit.pdf` is a valid 1-page PDF and downloads cleanly using the `download` attribute.
- **Responsive Testing**: Checked layout at `1440px`, `768px`, and `375px` widths in Chrome with no horizontal overflow.
- **HTML Validation**: Validated `index.html` using the official W3C Nu HTML Checker (`https://validator.w3.org/nu/`) — **0 errors, 0 warnings**.
- **Note on Social Preview**: Open Graph link previews require a publicly deployed HTTPS URL; after deploying (e.g., on GitHub Pages) and updating `og:url` (and `og:image`), test the live URL with an Open Graph preview checker.

---

## 10. Website Screenshot

![Complete LaunchPage Website](screenshots/website-preview.png)

---

## 11. Project Folder Screenshot

![Project Folder Structure](screenshots/project-structure.png)

---

## 12. Project Outcome

This project delivers a simple, clean, and standards-compliant HTML5 press page for **TerraSense SoilSense**. It satisfies every assignment requirement—including complete `<head>` and Open Graph metadata, semantic `<figure>`/`<figcaption>` and `<blockquote>` usage, an exact 60-word product summary, a 1-page downloadable PDF press kit, responsive CSS3 styling, and a neat folder structure hosted on GitHub.
