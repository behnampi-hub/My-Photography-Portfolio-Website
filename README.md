# Behnam Pishali Photography Portfolio

A dark, gallery-style portfolio website: one full-window slideshow with Home, Portrait Photography and Street Photography galleries, an about page and a contact page.

## Files

- `index.html`: the whole site (markup, styles and script in one file).
- `img/`: every photograph in two sizes, `name-l.jpg` (up to 1600 px on the long edge) and `name-s.jpg` (up to 1000 px), plus a small `name-t.jpg` thumbnail (168 px tall) for the carousel. The page picks the size that fits the screen.

There is no build step and no dependency. Open `index.html` in a browser, or upload the folder to any static host (GitHub Pages, Netlify, and so on).

## Editing

Everything editable sits at the top of the `<script>` block in `index.html`:

- `NAV`: the main menu items.
- `PHOTOS`: one entry per photograph, in display order. `n` is the file name, `c` is its category (`street` goes to Street Photography, everything else to Portrait Photography), `home: true` also shows it on Home, `w` and `h` are the pixel size of the large file, `alt` is the description read by screen readers.
- `INTERVAL`: seconds per photo during autoplay, in milliseconds.

To add a photograph, save the three sizes into `img/` and add an entry to `PHOTOS`.

## Behaviour

- Photos can't be right-clicked, long-pressed (phones), dragged or selected, so the browser's "save image" menu never appears.
- Photos are always shown whole: never cropped, stretched, or enlarged past their real size.
- Home plays automatically and pauses while the mouse is over the image. Portrait Photography and Street Photography start paused.
- Street Photography and Portrait Photography show a row of thumbnails under the photo. Click one to jump to it; the current photo is highlighted and kept in view. The row scrolls sideways with the mouse wheel or a swipe.
- Arrows on either side of the photo, the left and right arrow keys, and swiping all change the photo. Space pauses and resumes.
