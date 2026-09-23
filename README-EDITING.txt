LATEST UPDATE — profile, tool icons and galleries

Profile photo: assets/images/priyan-portrait.png (Home and About).
Tool icons: assets/images/tools/*.png. Replace the PNG with the same name.
Edit the existing img src / video source tags directly in gallery HTML files.
Gallery images and videos remain unchanged, with unified category sections.
Business cards are grouped by image orientation: horizontal first, vertical next.
Videos use CSS flex-wrap; desktop three columns, tablet two, phone one.

Fullscreen uses the browser Fullscreen API with an internal same-origin frame
so links can navigate between HTML pages without leaving fullscreen. Existing
container widths are preserved. Click the header fullscreen button again, or
press Escape, to exit. On unsupported browsers, an explanatory status is shown.
Serve via a normal HTTP/HTTPS static host for reliable cross-page fullscreen.
Browser support and permissions still apply; F11 browser fullscreen also works.

Original HTML/CSS editing documentation remains in the other README files.

MOBILE GALLERY UPDATE
All mobile sections use data-auto-scroll and data-speed="18" (pixels/second).
Add images as existing figure/img tags in gallery.html; JavaScript builds loop copies automatically.
Hover or focus pauses motion. Arrow buttons, scrollbar and touch swipe work manually.
Play/Pause controls are available. Reduced-motion preference starts paused.
Preview windows have fixed dimensions and preserve the entire image; click for full-resolution zoom.
Toolkit background must be absolute-positioned; never add a normal background img before the heading.

LATEST GALLERY UPDATE
New videos are in assets/videos and their cards are in gallery-video.html.
Keabis website promo uses a 1080p web copy; its original upload remains unchanged.
Some supplied videos have no audio track; native audio controls cannot add missing sound.
Mobile sections alternate data-direction="left" and "right". Edit data-speed for speed.
Images fit the preview width. Tall screens scroll vertically inside the preview window.
Presentation and Social Poster viewers autoplay every 3 seconds; Play/Pause is available.
Zoom and Fit width pause the slideshow; reduced-motion users start paused.
Captions, image alt text and data-caption are all editable directly in gallery HTML.
Works menu content is static HTML; its styling is scoped in portfolio-extras.css.

LATEST UPDATE: Fullscreen host supports nested video fullscreen and exit. Video cards have Play with sound and Fullscreen actions. Native sound requires an audio track in the source file. Skill counts animate once on entering view. Home headline phrases are editable in index.html. Desktop gutters are reduced across all pages.
