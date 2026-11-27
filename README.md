# ipad-now-playing-demo

A single-page demo for a UX team show-and-tell: an old iPad resting on a speaker, showing a now-playing screen with synced lyrics, play, pause, previous, next and seek. It is one static file, `index.html`, with no build step. Nothing is stored in the repo except the page itself: the song previews stream from Apple's iTunes Search API, the cover art loads from Apple, and the lyrics load live from LRCLIB. Nothing plays until a visitor presses play. Song previews courtesy of Apple Music.
