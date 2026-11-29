# Quartz Photo

**Current status:** Signed releases are public at [quartz-photo-releases](https://github.com/aidenmarcus805-coder/quartz-photo-releases). The source code is private.

Quartz Photo is a project I built to work with RAW photos. A RAW file is like a camera's full notebook of light data before the camera flattens it into a regular JPEG picture. Because it keeps more information, photographers can adjust brightness and color much more carefully.

I experimented with using edits from prior shoots as a training reference. In an early version, I split the Python model work into a separate process from the Rust, Tauri, and TypeScript app. I also worked on matching how different camera sensors record color, since two cameras taking a picture of the same room can still produce slightly different tones.

Focusing on prior edits and sensor color matching keeps the tool tied to how the photographer already likes their photos to look.
