# rohan-preview

Rohan Preview - simple video preview page.

A single-page video player titled **ROHAN'S STORAGE**, kept in one
self-contained `index.html` file with no build step and no dependencies.

## Features

- Dark, minimal player page with a short intro animation
- Native video controls with inline playback on mobile (`playsinline`)
- Rotates to landscape automatically when the video goes fullscreen,
  and unlocks the orientation again on exit
- Responsive layout that caps the player height to the viewport

## Usage

Open `index.html` in any modern browser, or serve the folder with any
static file server. Set the video source on the `<video>` element in
`index.html` to the file you want to preview.
