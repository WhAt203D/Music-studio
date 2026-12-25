# Music Studio / Музыкальная студия

A music studio with piano roll, mixer and random song generator. Interface: English and Russian (RU/EN button).

## How it works
1. Press 🎲 to generate a song, or open the **Random** tab to pick a style and length.
2. **Notes** tab: draw and edit notes. **Mixer**: volume, pan, effects. **Sound**: instrument settings.
3. **Project** tab: save and open projects, add your own sounds and add-ons, export.
4. ▶ plays the song. The **RU / EN** button changes the language. It works offline.

**Known issue:** export may not work on some devices. You can use the separate `MIDI-Converter-3.html` (open it in a browser): it turns MIDI into MP3/WAV and audio into MIDI. It needs a MIDI or audio file, and its sound differs from the studio.

## Builds (GitHub Actions)
Open **Actions**, pick a run, download from **Artifacts**.

| Build | Result |
|---|---|
| APK | `MusicStudio.apk` for Android |
| EXE | portable and setup `.exe` for Windows |
| Linux | `.AppImage` |

## License
MIT © 2026 WhAt203D, see [LICENSE](LICENSE).
You may use, change and share this project for free. Keep the author's name and the license text. The software is provided "as is": the author is not responsible for anything that happens from using it.

Third-party code has its own license: [THIRD-PARTY.md](THIRD-PARTY.md). Add-ons: [INSTRUCTIONS.md](INSTRUCTIONS.md).

---

## По-русски
Музыкальная студия: пиано-ролл, микшер, генератор случайных песен. Язык переключается кнопкой RU/EN.
## Как работает
1. Нажми 🎲, и появится случайная песня. Во вкладке **Рандом** можно выбрать стиль и длину.
2. **Ноты**: рисование и правка нот. **Микшер**: громкость, панорама, эффекты. **Звук**: настройки инструмента.
3. **Проект**: сохранить и открыть проект, добавить свои звуки и дополнения, экспорт.
4. ▶ играет песню. Кнопка **RU / EN** меняет язык. Работает без интернета.

**Известная проблема:** на некоторых устройствах экспорт может не работать. Для этого есть отдельный `MIDI-Converter-3.html` (открой в браузере): он переводит MIDI в MP3/WAV и аудио в MIDI. Ему нужен файл MIDI или аудио, а звук отличается от звука в студии.

Сборки лежат во вкладке **Actions → Artifacts**: APK, EXE и AppImage.
Свои звуки и дополнения: [INSTRUKCIYA.md](INSTRUKCIYA.md).

## Лицензия
MIT © 2026 WhAt203D. Проект можно бесплатно использовать, изменять и распространять. Нужно сохранять имя автора и текст лицензии. Проект предоставляется «как есть»: автор не несёт ответственности за последствия его использования.
