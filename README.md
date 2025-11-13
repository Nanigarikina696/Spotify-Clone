# Spotify Clone

Fully front-end recreation of the Spotify web player interface built with vanilla HTML, CSS, and JavaScript. The project demonstrates how to structure audio playback, a playlist UI, and minimal player controls without external frameworks.

---

## Table of Contents
1. Overview
2. Tech Stack
3. Project Structure
4. Application Architecture
5. Audio Playback Flow
6. Styling Approach
7. Assets and Data
8. Getting Started
9. Extending the Project
10. Known Limitations

---

## 1. Overview
- Single-page web application that mimics the look and feel of Spotify.
- Provides a static playlist of 10 tracks along with cover art.
- Implements core playback controls (play/pause, next, previous, seek) using the HTML5 Audio API.
- Uses basic DOM manipulation and event handling; no build tooling or bundlers required.

## 2. Tech Stack
- HTML5 for markup and semantic structure.
- CSS3 for layout, theming, and responsive adjustments.
- Vanilla JavaScript (ES6) for player logic and user interactions.
- Font Awesome icon kit loaded via CDN for playback icons.

## 3. Project Structure
```
project root
|-- index.html        # Entry point and DOM structure
|-- style.css         # Visual styling, fonts, layout rules
|-- script.js         # Audio player logic and UI bindings
|-- bg.jpg            # Background image used by the main container
|-- covers/           # Cover art thumbnails (1.jpg ... 10.jpg)
|-- songs/            # Audio tracks (1.mp3 ... 10.mp3)
|-- playing.gif       # Animated indicator shown while playing
|-- icon.png          # Browser tab favicon
|-- logo.png          # Brand logo displayed in navbar
```

## 4. Application Architecture
- **HTML (`index.html`)**
  - Navigation bar with the Spotify logo.
  - `div.container` split into a song list and a banner placeholder.
  - Ten `.songItem` rows pre-rendered with empty `<img>` tags and placeholder metadata that JavaScript populates.
  - Sticky `.bottom` player containing the seek bar, control icons, and the "Now Playing" section.
  - Loads `script.js` and the Font Awesome CDN script at the end of the body.
- **CSS (`style.css`)**
  - Imports the Ubuntu and Varela Round fonts from Google Fonts.
  - Applies a dark theme with responsive flexbox layout.
  - Styles the playlist rows as pill-shaped list items and ensures the player sticks to the bottom of the viewport.
  - Controls visibility transitions for the playing GIF.
- **JavaScript (`script.js`)**
  - Declares global state: `songIndex`, `audioElement`, cached DOM references.
  - Expects a `songs` array describing each track (`songName`, `filePath`, `coverPath`).
  - Provides helper functions (`playSong`, `playNextSong`, `makeAllPlays`, `initializeSongItems`) to manage playback and UI state.
  - Attaches event listeners for master play/pause, next/previous, and automatically advances when the current track ends.

## 5. Audio Playback Flow
1. **Initialization**
   - `audioElement` starts with `songs/1.mp3`.
   - `initializeSongItems()` populates cover art and song names and wires individual item click handlers.
2. **Master Play Button**
   - Toggles playback on the current `audioElement`.
   - Updates Font Awesome icon (play ↔ pause) and the animated GIF visibility.
3. **Playlist Item Buttons**
   - `makeAllPlays()` resets all item icons to the play symbol.
   - Clicked item sets `songIndex`, updates the icon to pause, and delegates to `playSong()`.
4. **Automatic Next Track**
   - `audioElement` listens for the `ended` event.
   - `playNextSong()` increments the index or loops back to the first track.
5. **Seek Bar (Progress Slider)**
   - `myProgressBar` is a range input intended to mirror playback progress and accept user scrubs (implementation hooks can be added within `script.js`).

## 6. Styling Approach
- Flexbox is used to align playlist rows and center controls within the sticky footer.
- The main container (`.container`) uses a background image and rounded corners to mimic Spotify’s card layout.
- Consistent typography is achieved with Google Fonts and bold branding for the navbar.
- All interactive icons receive pointer cursors and hover feedback via Font Awesome.

## 7. Assets and Data
- Audio tracks are stored locally under `songs/` and referenced by index.
- Cover thumbnails live in `covers/` with matching numbering.
- Background imagery (`bg.jpg`) and animated playback indicator (`playing.gif`) provide contextual polish.
- The `songs` array in `script.js` should match these assets, for example:
  ```javascript
  const songs = [
    { songName: "On & On - Cartoon, Daniel Levi", filePath: "songs/1.mp3", coverPath: "covers/1.jpg" },
    // Add the remaining tracks...
  ];
  ```

## 8. Getting Started
1. Clone or download this repository.
2. Ensure the `songs/` and `covers/` directories contain the referenced files.
3. Open `index.html` directly in any modern browser (no server required).
4. Click the individual play buttons or use the master controls at the bottom to interact with the player.

## 9. Extending the Project
- **Add more tracks**: Append entries to the `songs` array and add matching files in `songs/` and `covers/`.
- **Enhance controls**: Wire up `previous`, `next`, and the progress bar using additional event listeners in `script.js`.
- **Responsive behavior**: Add media queries in `style.css` for small screens and mobile gestures.
- **Data fetching**: Replace the static `songs` array with dynamic loading from an API or JSON file.
- **State management**: Introduce modules or classes if the player logic grows more complex.

## 10. Known Limitations
- The `songs` array ships as an empty placeholder and must be populated before use.
- Progress bar updates and next/previous button handlers can be expanded for richer UX.
- There is no persistence layer, playlist management, or authentication; this is a static learning project.

---

Enjoy exploring and extending the Spotify Clone!
