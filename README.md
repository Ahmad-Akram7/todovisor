# TodoVisor

**One viewer for your files on Android. No permissions, no internet, no tracking, no ads.**

TodoVisor opens documents, spreadsheets, presentations, books, photos, video, audio, Markdown, code, 3D models, CAD drawings and ZIP archives directly on your phone. Open files from the app, use **Open with**, or share them from another app. TodoVisor is strictly a viewer: it does not edit or upload your files, and it does not require an account.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84.svg?logo=android&logoColor=white)](https://github.com/Ahmad-Akram7/todovisor/releases)
[![No permissions](https://img.shields.io/badge/Permissions-none-1D3E63.svg)](#zero-permissions-and-fully-offline)
[![Downloads](https://img.shields.io/github/downloads/bsolutionrd/TodoVisor/total?label=Downloads&color=1D3E63)](https://github.com/Ahmad-Akram7/todovisor/releases)

- **Application ID:** `com.todovisor`
- **Requirements:** Android 8.0 (API 26) or later
- **Languages:** English and Spanish, selectable from the in-app menu

## Download and install

1. Download the latest APK from [Releases](https://github.com/Ahmad-Akram7/todovisor/releases).
2. Open the APK on your phone and allow installation from that source if Android asks.
3. If Play Protect warns that the developer is unknown, review the prompt and choose whether to continue.

To update, install the newer APK over the existing one. Your recent files and folders are retained.

TodoVisor is currently distributed as an APK rather than through Google Play. This fork publishes installable APKs through its [GitHub Releases](https://github.com/Ahmad-Akram7/todovisor/releases) page. It is not currently listed on Google Play.

## Language selection

TodoVisor uses English by default and includes a Spanish translation. Open the app's overflow menu, choose **Language**, and select **Use device language**, **English**, or **Spanish**. Your choice is saved across app restarts. The device-language option follows Android's current language preference.

## Zero permissions and fully offline

- **No Android permissions.** The final manifest requests no `android.permission.*`, including neither internet nor storage access. A build check fails if a dependency introduces an unexpected permission.
- **Fully offline.** The viewers are bundled in the APK and run in an isolated WebView without network access. Your files stay on your device.
- **No tracking or ads.** There are no analytics, third-party tracking SDKs, accounts or advertisements.
- **Verifiable privacy.** The About screen asks Android which permissions the app actually has and displays the result.

Files arrive through Android's Storage Access Framework and the **Open with** and **Share** actions. Android grants access only to the files and folders you select.

## Features

- **Recent files:** thumbnails, file sizes and reading progress. Pin, remove or clear recent entries.
- **Folders:** search by name, sort by name, type, date or size, and filter by file type.
- **Viewer:** hide the bars with a tap for full-screen reading, lock rotation and inspect file details.
- **Unknown formats:** open unrecognized files as plain text when possible.
- **In-document search:** PDF, Word, OpenDocument, RTF, EPUB, spreadsheets, slides, Markdown, text and code.
- **Reading position:** return to the page, line, slide or cell where you stopped.
- **Night mode** for PDF, Word and spreadsheets.
- **Light, dark or system theme**, selected inside the app.
- **Share, locate and print** the open file using Android's own interfaces.
- **In-app language switcher** for English, Spanish or the device language.

## Supported formats

| Category | Formats |
| --- | --- |
| Documents | PDF, Word `.docx` `.docm` `.dotx`, Word 97–2003 `.doc`, OpenDocument `.odt`, Rich Text `.rtf` |
| Books | DRM-free EPUB `.epub` |
| Spreadsheets | `.xlsx` `.xls` `.xlsm` `.xlsb` `.xltx` `.csv` `.ods` |
| Presentations | PowerPoint `.pptx` `.ppsx` `.pptm` `.potx` |
| Images | JPG, PNG, WebP, HEIC/HEIF, BMP, animated GIF, SVG, AVIF, ICO |
| Video | MP4, M4V, MOV, MKV, WebM, 3GP, AVI, FLV, MPEG-TS |
| Audio | MP3, M4A, AAC, FLAC, WAV, OGG, Opus, AMR |
| Markdown | `.md`, including formulas |
| Web pages | `.html` `.htm`, without their scripts |
| Text and code | `.txt`, `.json`, `.xml`, logs, subtitles `.srt` `.vtt`, playlists `.m3u`, `.nfo` and most source files |
| Archives | `.zip`, browsed like a folder; files open without extraction |
| 3D models | Binary and text STL `.stl` |
| CAD drawings | Text DXF `.dxf` |

The legacy binary `.ppt` format is not supported. The app explains this and suggests saving the file as `.pptx`.

## Build from source

You need JDK 21 and the Android SDK.

```sh
./gradlew test
./gradlew assembleDebug
./gradlew assembleRelease
```

The release signing configuration is enabled only when `keystore/todovisor.jks` and the `TODOVISOR_STORE_PASSWORD` and `TODOVISOR_KEY_PASSWORD` Gradle properties are provided. Never commit the signing key or passwords. Without them, Gradle produces an unsigned release APK. See [the release guide](docs/RELEASING.md) for the one-time GitHub Actions signing setup and publishing process.

## Credits

TodoVisor is an adaptation of [Gander](https://github.com/mokshablr/gander), created by [Arjun Maniyani](https://arjun.maniyani.com/). The viewing engine, native readers and zero-permission architecture originate in Gander. TodoVisor adds its visual redesign, product identity, translations and usability improvements.

Bundled libraries and their licenses include:

- pdf.js (Apache-2.0), JSZip (MIT), docx-preview (Apache-2.0), SheetJS CE (Apache-2.0)
- PPTXjs and divs2slides (MIT), jQuery 1.11 (MIT), D3 3.x and NVD3 (BSD/Apache)
- marked (MIT), DOMPurify (Apache-2.0/MPL), KaTeX (MIT, with OFL-1.1 fonts)

The full license texts are included in the app under **About** and in the repository.

## License

[MIT](LICENSE). Copyright © 2026 Arjun Maniyani for Gander and © 2026 bsolutionrd for TodoVisor modifications. The original copyright notice is retained in `LICENSE`, as required by the MIT license.
