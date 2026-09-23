# Shanmuga Priyan Portfolio

## September 23 update

295 new Design Files images are included, unchanged, under assets/images/designs-sep23.
Presentation screenshots are displayed as images; the Full Presentations download
section and downloadable PPTX assets have been removed from this deliverable.
Brochure Designs is a new Works category. TMS placeholder screens are replaced.
Every page has a Works category dropdown (hover on desktop; toggle on touch).
Gallery headings and Our Works footers link to all ten categories. Edit those
links and image tags directly in HTML. Premiere Pro proficiency is 60% in About.
Web Applications uses a measured CSS grid masonry layout that reflows after
images load and on resize. Fullscreen expands content to the viewport width,
supports standard/WebKit APIs and provides a labelled expanded-view fallback.
The image viewer fits the complete image initially; Fit width makes tall images
readable with vertical scrolling. Escape/close and resize remain supported.
Three large videos (Klarioq colour logo, Event App Promo, Company Products) have
smaller H.264 web encodings with original dimensions and audio retained.

## September 22 update

- Five additional MP4 videos appear in Animation & Video Edits (10 videos total).
  Final-Video is encoded as a smaller 1080p H.264 web copy with its audio retained.
  No GIF files were present in this upload. On desktop, hovering starts a muted
  looping preview. Leaving stops the preview. Interacting with player controls
  switches to manual playback; touch devices use the native player controls.
  Reduced-motion preferences disable automatic hover previews.
- Web Applications uses responsive measured CSS grid for a masonry layout
  with natural image heights. Its HTML remains directly editable.
- A fullscreen toggle beside the theme selector follows Escape and browser
  fullscreen state. Browsers without the Fullscreen API use expanded page view.
- Photography is linked in the navigation. Local SVG sample illustrations are
  explicitly labelled placeholders, not personal photographs. In photography.html,
  replace each image src, alt, caption and data-categories. Category values are
  lowercase, separated by spaces. Filtered image viewing skips hidden cards.
- Presentation Designs displays screenshots, without PowerPoint download links.
- The blue P favicon is a vector mark at assets/images/favicon.svg.

Keabis-website-promo-video(1).mp4 was unavailable and is not included.
All normal gallery content stays in HTML; interaction code is in
assets/js/portfolio-extras.js and layout styles in assets/css/portfolio-extras.css.

This portfolio is built from the supplied Gridx HTML template.

## Start

## September 2026 Works update

All supplied My-Designs images are included in the relevant Works galleries.
Business Card Designs and Presentation Designs have dedicated category pages.
Images are in `assets/images/my-designs/`; every gallery card is static HTML.
Duplicate a figure block or replace its image `src` to maintain your work.
Mobile groups keep native swipe scrolling and the existing full-image viewer.

Five supplied videos are in `assets/videos/`: Event App Promo, Klarioq Colour
Logo, Klarioq Logo, Q Logo, and Company Products Animation. Their source tags
are editable in `gallery-video.html`. Some large videos use smaller web encodings;
metadata is moved to the start for faster playback. Videos load on demand,
with local poster images and standard playback, volume and fullscreen controls.

Keabis-website-promo-video.mp4 was unavailable in the upload and is not included.

Open `index.html` directly, or run a local server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Main pages

- `index.html` — portfolio overview
- `about.html` — professional summary and experience
- `credentials.html` — detailed experience, skills and resume download
- `service.html` — design capabilities
- `works.html` — category-based project hub
- `gallery.html` — Mobile App Designs (static HTML image tags)
- `gallery-webapp.html` — Web Application Designs
- `gallery-social.html` — Social Media Posters
- `gallery-email.html` — Email Templates
- `gallery-logo.html` — Logo Designs
- `gallery-website.html` — Website Designs
- `gallery-video.html` — Promo Videos & Editing
- `case-tms.html` — Transport Management System case study
- `case-retail-billing.html` — retail billing case study
- `case-field-representative.html` — field representative app case study
- `contact.html` — contact information and email-draft form

## Safe customization

The supplied template's original `assets/css/style.css` file has not been changed.
All new portfolio styles are isolated in:

```
assets/css/portfolio.css
```

Portfolio-specific JavaScript is isolated in:

```
assets/js/portfolio.js
```

Gallery content is written directly in the individual `gallery-*.html` files.
You do not need to edit JavaScript to replace screenshots or videos.

### Replace a screenshot

Inventory Management App now includes all 14 supplied Keabis IMS screens in
`gallery.html`. Original PNGs are stored in `assets/images/inventory/` with
web-safe filenames. Replace a PNG there or edit its individual HTML image tag;
no JavaScript data changes are needed. The IMS image rule preserves the full
824 × 1834 screen ratio without cropping.

Find the matching card in its gallery HTML file and change only the image path:

```html
<img src="assets/images/your-dashboard.png" alt="TMS mobile dashboard">
```

Use `.priyan-screen-card` for mobile screens, `.priyan-gallery-card` for
posters/logos/email artwork and `.priyan-web-card` for long website or web-app
screenshots. Duplicate the complete `<figure>...</figure>` block to add a card.

To add a completely new mobile app, duplicate one full
`<section class="priyan-gallery-section">...</section>` block in `gallery.html`.
Change its heading, description and image paths. The same CSS supports any
number of app sections and cards. Desktop uses gentle auto movement; tablet and
mobile use native finger swipe, snap scrolling and a visible scrollbar.

### Replace a video

Open `gallery-video.html` and change only the source path:

```html
<source src="assets/videos/your-promo-video.mp4" type="video/mp4">
```

Duplicate the complete `<article class="priyan-video-card">...</article>` block
to add another video with the same controls and responsive layout.

LinkedIn, Instagram, X/Twitter, Behance, Adobe Portfolio and WhatsApp are
visible in the compact 3 × 2 Social Profiles card. Replace those URLs directly
inside `index.html` and `about.html`. The floating shortcut dock contains Email,
WhatsApp and Resume Download on every page.

The common resume shortcut always downloads:

```text
assets/docs/Shanmuga-Priyan-Resume.pdf
```

To update the resume everywhere, replace only that PDF and keep the same
filename. The Home page Resume card opens this PDF in a new browser tab.

The blue `P` favicon is `assets/images/favicon.svg` and is linked from every
HTML page.

### Update tool proficiency

The responsive Tools & Proficiency panel is in `about.html`, directly below
Experience and Education. It is static HTML/CSS and does not use JavaScript.

Each tool card has one editable CSS value and one visible percentage:

```html
<article class="priyan-tool-card" style="--skill-level: 80%;">
    ...
    <strong>80%</strong>
</article>
```

Change both values together. Replace an icon by keeping the same filename in:

```text
assets/images/tools/photoshop.svg
assets/images/tools/figma.svg
assets/images/tools/davinci-resolve.svg
assets/images/tools/after-effects.svg
assets/images/tools/vscode.svg
```

The layout automatically changes from five columns on desktop to three on
tablet, two on small screens and one on narrow phones.

LinkedIn, Instagram, X/Twitter, Behance and WhatsApp use Font Awesome brand
icons. The brand-icon stylesheet is loaded from `assets/css/portfolio.css`.

The contact form uses `mailto:`. It opens the visitor's email app with the
message filled in; the visitor must press Send. Automatic background email
delivery requires a hosted form service or server-side endpoint.

Every gallery item has `data-lightbox`. Clicking it opens a full-screen viewer
with zoom, previous, next, reset and close controls. Pressing Escape also closes
the viewer. Mobile galleries move slowly and pause on hover or touch.

Web application and website galleries use two columns on desktop. Their tall
page previews scroll automatically on hover. The social gallery uses square
Instagram-size placeholders with festival, greeting, office and hiring groups.

The video category has Mobile App Promo, Logo Intro, Product Video, Social
Media Video and Motion Graphics groups. Every card uses standard browser
controls for playback, seeking, sound and volume. Replace:

```
assets/videos/sample-portfolio-promo.mp4
```

with your video, or edit each `<source src="...">` directly in
`gallery-video.html`.

The corrected transparent profile cutout is
`assets/images/priyan-profile-cutout-v3.png`. It is used on the Home, About and
Credentials pages; its container background adapts to the selected theme.

Dark, Light and Digital Blue are click-to-apply themes. Hovering or focusing
the selector opens a guided menu, but the active theme changes only after a
visitor clicks an option.

The header has one compact theme button. Hover or tap it to open the choices;
click a theme option to apply it:

- Dark — default portfolio theme
- Light — white surfaces with dark text
- Digital — deep navy surfaces with a `#2563EB` accent

The first visit starts in Dark theme. After a visitor selects Light or Digital
Blue, that choice is saved in the browser and remains active after refresh or
page navigation. Clearing the `priyan-portfolio-theme` local-storage value
returns the next visit to Dark.

Responsive rules cover desktop, tablet and mobile layouts. On small screens
the navigation becomes a menu, galleries become one column, the contact panel
stacks above the form, and the three summary statistics remain aligned in one
compact row.

Long project images in the lightbox use real width-based zoom rather than a
visual transform, so the full image can be scrolled from top to bottom at every
zoom level.
Replace the PDF in `assets/docs/Shanmuga-Priyan-Resume.pdf` when the resume changes.

## Before publishing

- Add your real LinkedIn, Instagram, X/Twitter, Behance and Adobe Portfolio URLs
  directly in `index.html` and `about.html`.
- Replace dummy image `src="..."` values directly in each gallery HTML page
  or add more image paths and labels using the same pattern.
- Add verified project metrics only when you can support them.
- Confirm that confidential work is approved for public display.
