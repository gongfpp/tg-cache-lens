<p align="center"><img src="assets/icon.svg" width="88" alt="Cache Lens icon" /></p>
<h1 align="center">TG Cache Lens</h1>
<p align="center">Browse Telegram's local video cache on your computer, preview what is playable, and export videos or recovered fragments.</p>
<p align="center"><a href="README.md">简体中文</a> | English</p>

![Cache Lens window: video list, filters, preview and export](assets/windows-inspector.png)

Cache Lens is an open-source desktop tool for the official Telegram Desktop cache on Windows and the native Telegram MediaBox cache on macOS. No Telegram login required; everything runs locally. It reads the cache and writes results to a separate export folder, never modifying the original cache.

The screenshot uses demo videos generated with FFmpeg, not private chats. This project is not affiliated with Telegram.

## What it does

- Browse and search cached videos; sort and filter by duration, cache size, coverage, cache time and status. Desktop scans stream results in as videos are identified.
- Preview in-window; export single or batch as MP4, MKV or the original format. Already-exported items are marked in the list.
- **Partial-video fragment recovery:** videos that never finished downloading are analysed into playable fragments; long cached ranges are split at keyframes, previewable on the right side, and exportable merged.
- Export progress and failures show in the list; failed items can be retried individually, exports can run in parallel, and already-exported videos can be skipped.
- Large Desktop videos are probed head-and-tail first; the full cache loads only when you open or export them.
- Remembers your cache and export folders; supports rescan, stop, and retry.

Data that is not in the cache cannot be recovered, and not every cache format or damaged video can be parsed.

## Windows quick start

1. Download `tg-cache-lens-0.5.10-windows-x64.zip` from [Releases](https://github.com/gongfpp/tg-cache-lens/releases), unzip the whole folder, and run `Cache Lens.exe`.
2. Install [FFmpeg](https://ffmpeg.org/download.html) so `ffmpeg` and `ffprobe` run from PATH (the WinGet Links folder is also checked).
3. Click "Select folder" and point it at your Telegram Desktop portable folder or `tdata`; scanning starts automatically.
4. Choose an export folder, preview, and export. For partial videos, analyse fragments first, then merge-export the ones you want.

The Windows ZIP bundles the app runtime but not FFmpeg. If Telegram has a local passcode, enter it in the app when asked.

## macOS / run from source

Install Git, Python 3.10+, [uv](https://docs.astral.sh/uv/getting-started/installation/) and FFmpeg (e.g. `brew install ffmpeg`), then:

```sh
git clone https://github.com/gongfpp/tg-cache-lens.git
cd tg-cache-lens
uv sync --frozen --extra gui
uv run --extra gui tg-cache-lens gui
```

A CLI is included too (`tg-cache-lens --scan --deep`, `tg-cache-lens export --all-complete --output ./exports`, and more).

## License

MIT. See [LICENSE](LICENSE). MediaBox and Desktop cache reading were independently implemented from Telegram's public source. GUI uses Qt / PySide6; FFmpeg is installed separately.
