# How to install Music Studio on Linux

1. Download `MusicStudio-linux` (Actions → Build Linux → Artifacts) and unzip it. You need to be signed in to GitHub.
2. In that folder run: `chmod +x MusicStudio.AppImage`
3. Start it: `./MusicStudio.AppImage`

If it fails because of FUSE, install `libfuse2` (on Ubuntu 24.04: `libfuse2t64`).
