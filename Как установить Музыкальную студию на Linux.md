# Как установить Музыкальную студию на Linux

1. Скачай `MusicStudio-linux` (Actions → Build Linux → Artifacts) и распакуй ZIP. Нужно войти в аккаунт GitHub.
2. В папке с файлом выполни: `chmod +x MusicStudio.AppImage`
3. Запусти: `./MusicStudio.AppImage`

Если не запускается из-за FUSE, установи `libfuse2` (на Ubuntu 24.04: `libfuse2t64`).
