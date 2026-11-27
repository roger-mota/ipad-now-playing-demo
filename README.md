# ipad-now-playing-demo

A demo for Level Up day. Press "Alexa, play music" and watch a voice-started home setup wake up: the smart speaker listens, the hi-fi speaker lights up, and an iPad mini goes from its clock to a now-playing screen with synced lyrics, with controls. "Alexa, stop" runs it backwards.

Files: `index.html` (the scene and the sequence), `screen.html` (the iPad's real now-playing page with a small data layer for the demo), `scene-wall-ext.jpg` (a generated photo of the room). No build step.

Nothing is stored here except the page: song previews stream from Apple's iTunes Search API, cover art loads from Apple, and lyrics load live from LRCLIB. Nothing plays until a visitor presses the button. Song previews courtesy of Apple Music.
