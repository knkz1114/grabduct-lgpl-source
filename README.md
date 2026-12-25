# grabduct-lgpl-source

Corresponding source for the LGPL libraries bundled with [GrabDuct Receiver](https://github.com/knkz1114/grabduct-release).

GrabDuct Receiver が同梱している LGPL ライブラリの対応ソース（Corresponding Source）を提供するリポジトリです。

## 目的 / Purpose

**日本語:** GrabDuct Receiver は、GStreamer・GLib・FFmpeg などの LGPL ライブラリを、アプリとは別のファイル（動的ライブラリ）として同梱しています。GNU LGPL に基づき、各バージョンの Receiver が同梱するライブラリに対応するソースコードを、本リポジトリの [Releases](../../releases) から提供します。リリースのタグは Receiver のバージョンに対応します（`receiver-vX.Y.Z`）。

GrabDuct Receiver 自身のソースコードは含みません。BSD・MIT・Apache などのライセンスの部品を含む、同梱物の一覧とライセンス文は、アプリ内の `licenses` フォルダにあります（Windows: インストール先の `licenses`、macOS: `GrabDuct Receiver.app/Contents/Resources/licenses`）。

**English:** GrabDuct Receiver ships LGPL libraries (GStreamer, GLib, FFmpeg and others) as separate, dynamically linked files. In accordance with the GNU LGPL, the corresponding source code for the libraries bundled with each Receiver version is provided via the [Releases](../../releases) of this repository. Release tags match the Receiver version (`receiver-vX.Y.Z`).

This repository does not contain the source code of GrabDuct Receiver itself. The full list of bundled components and their license texts (including BSD, MIT and Apache licensed ones) is in the `licenses` folder of the application.

## 対応表 / Receiver version ↔ Source

| GrabDuct Receiver | Bundled LGPL libraries | Corresponding source (Release) |
| --- | --- | --- |
| v0.3.10 (Windows / macOS) | GStreamer 1.28.8 official binaries (GStreamer, plug-ins, GLib, libnice, JSON-GLib, proxy-libintl, FFmpeg 7.1 for gst-libav), FFmpeg 8.0.1 built by vcpkg (Windows), FFmpeg 8.1.3 (macOS) | [`receiver-v0.3.10`](../../releases/tag/receiver-v0.3.10) |
| v0.3.9 (Windows / macOS) | GStreamer 1.28.8 official binaries (GStreamer, plug-ins, GLib, libnice, JSON-GLib, proxy-libintl, FFmpeg 7.1 for gst-libav), FFmpeg 8.0.1 built by vcpkg (Windows), FFmpeg 8.1.3 (macOS) | [`receiver-v0.3.9`](../../releases/tag/receiver-v0.3.9) |

各リリースには以下が含まれます / Each release contains:

- `cerbero-<version>.tar.xz` — the GStreamer project's complete source of its binary release, as published at `https://gstreamer.freedesktop.org/data/pkg/src/<version>/` (GStreamer, its plug-ins, GLib and every other library in the official Windows and macOS packages)
- `ffmpeg-macos-src.tar` — the FFmpeg source tarball linked by the macOS application, the exact configure line (`CONFIGURE.txt`) and the build script
- `ffmpeg-windows-src.tar` — the FFmpeg source tarball linked by the Windows application, the vcpkg port used to build it (portfile and patches) and the vcpkg commit / configure line (`BUILD.txt`)
- `SHA256SUMS` — checksums of the above

## ライセンス / License

**日本語:** 本リポジトリで提供するソースコードのライセンスは、それぞれの上流プロジェクトのライセンスに従います（主に LGPL v2.1 以降）。詳細は各アーカイブ内のライセンスファイルを参照してください。

**English:** The source code provided here is licensed under the licenses of the respective upstream projects (mainly LGPL v2.1 or later). See the license files inside each archive.

## 維持について / Retention

**日本語:** 本リポジトリは、対応する GrabDuct Receiver の配布を続けている間、および配布を終えてから少なくとも 3 年間は、削除せず維持します。

**English:** This repository will be kept available for as long as the corresponding GrabDuct Receiver versions are distributed, and for at least three years after their distribution ends.
