# ipad-now-playing-demo

A demo for a UX team show-and-tell. Press "Alexa, play music" and watch a voice-started home setup wake up: the smart speaker listens, the hi-fi speaker lights up, and a wall-mounted iPad goes from its clock to a now-playing screen with synced lyrics, play, pause, previous and next. "Alexa, stop" runs it backwards. The timing is sped up; in real life it takes about ten seconds.

Files: `index.html` (the scene and the sequence), `screen.html` (the iPad's real now-playing page with a small data layer for the demo), `scene-wall-ext.jpg` (a generated photo of the room). No build step.

Nothing is stored here except the page: song previews stream from Apple's iTunes Search API, cover art loads from Apple, and lyrics load live from LRCLIB. Nothing plays until a visitor presses the button. Song previews courtesy of Apple Music.
