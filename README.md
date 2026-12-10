# Graphics Integration

This was originally a test set, which I have since dropped into a fresh instance of Vite to continue building out.

:heavy_check_mark: Code in pure React / TypeScript

:heavy_check_mark: No jQuery

## Original specs

More can be built out here as per the original specs of the test, summarised below.

The task was to play a short video with broadcast-style graphics animated on top of it, driven by a timeline of timecoded events:

- **Timeline** - an object listing the events, each with a start and end timecode (HH:MM:SS:FF), a caption type and its text. It should be easy to extend with more events.
- **Graphics** - a logo (top left), a two-line name super (bottom left) and a larger title (middle left), each switched on or off programmatically over a transparent background.
- **Triggers** - the video pauses when it reaches each event's start time and resumes when play is pressed, with each graphic shown and animated according to its event's start and end times.

The video is [Big Buck Bunny](https://peach.blender.org/) (© Blender Foundation, CC BY 3.0).

## Available Scripts

In the root directory you can run:

### `npm install`

Will perform a usual installation of any dependencies.

### `npm run dev`

Will perform a usual launch of the dev environment.

## NOTE:

As this is a Vite app, I hosted it on GitHub pages using this guide:

https://medium.com/@aishwaryaparab1/deploying-vite-deploying-vite-app-to-github-pages-166fff40ffd3
