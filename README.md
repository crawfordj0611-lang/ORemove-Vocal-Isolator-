<h1 align="center">ORemove</h1>
<h3 align="center">AI Powered Vocal Isolator</h3>

<p align="center">
  Clean acapellas and instrumentals from any YouTube or SoundCloud link or audio file, powered by state-of-the-art Roformer models.
</p>

<p align="center">
  <a href="https://github.com/crawfordj0611-lang/ORemove-Vocal-Isolator-/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/crawfordj0611-lang/ORemove-Vocal-Isolator-?color=22C55E"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <img alt="macOS Apple Silicon" src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000">
  <img alt="License: PolyForm Shield 1.0.0" src="https://img.shields.io/badge/License-PolyForm%20Shield-22C55E">
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="ORemove - AI Powered Vocal Isolator" width="720">
</p>

## Features

- **Drag, drop, done.** Audio or video files (MP3, WAV, FLAC, M4A and more), or a YouTube or SoundCloud link; one song or a whole batch.
- **Top-rated models.** BS-Roformer and MelBand Roformer for the cleanest results, plus a fast MDX-Net option.
- **Drums too.** Choose Vocals + Drums to also get Drums and Melody (the instrumental without drums) stems.
- **Full song.** Or save the whole song with no separation, with its BPM and key, and separate it later if you want.
- **GPU accelerated.** NVIDIA GPUs on Windows and Apple Silicon on Mac, with a built-in speed test to find the fastest settings.
- **BPM and key.** Tempo from an AI beat tracker and key with its Camelot code, read from the instrumental for accuracy.
- **Listen instantly.** Waveforms, in-app playback, A/B switching between vocals and instrumental, and drag stems straight into your DAW (Windows).
- **Lossless and private.** WAV or 320 kbps MP3; everything runs on your computer.

## Responsible use

**Only separate audio you own, have permission to use, or are otherwise legally allowed to use**, such as your own recordings or properly licensed tracks. Releasing or selling stems from someone else's music usually needs the rights holder's permission, and downloading from YouTube or SoundCloud may break their Terms of Service. You're responsible for how you use ORemove.

## Download

**[Get the latest release](https://github.com/crawfordj0611-lang/ORemove-Vocal-Isolator-/releases/latest)**, then follow the **[installation guide](INSTALL.md)**.

| Edition | For | Download |
|---|---|---|
| **Windows · NVIDIA GPU** | PCs with an NVIDIA GeForce GTX 900-series or newer | `ORemove-NVIDIA-GPU-Setup.exe` |
| **Windows · CPU** | Any 64-bit Windows PC, including AMD and Intel graphics | `ORemove-Windows-CPU.zip` |
| **macOS** | Apple Silicon (M1 or newer), macOS 13+ | `ORemove-macOS-AppleSilicon.dmg` |

> [!NOTE]
> On Windows, GPU acceleration works with **NVIDIA graphics cards only**; on other PCs, use the CPU edition (it works everywhere, but is much slower). For the NVIDIA edition, **download just `ORemove-NVIDIA-GPU-Setup.exe` and run it**: it downloads the rest (about 1.9 GB) itself, so you can ignore the `.bin` and `parts.txt` files on the release page.

> [!CAUTION]
> **ORemove is free.** If anyone charged you for it, you've been scammed. Only download it from the [official releases page](https://github.com/crawfordj0611-lang/ORemove-Vocal-Isolator-/releases).

## Models

| Model | Best for | Size |
|---|---|---|
| **BS-Roformer 1297** (default) | Instrumentals: highest-rated in audio-separator's benchmark | 610 MB |
| **BS-Roformer 1296** | Acapellas: highest-rated in the same benchmark | 610 MB |
| **MelBand Roformer Inst** (becruily) | The fullest instrumentals | 871 MB |
| **MelBand Roformer Vocals** (becruily) | The fullest acapellas | 871 MB |
| **BS-Roformer SW** (jarredou) | Drums, with Stems set to Vocals + Drums | 700 MB |
| **MDX-Net Inst HQ 3** | Speed | Included |

Roformer models download once, on first use. **Quality: Faster** roughly halves their processing time for a small quality trade-off.

## Requirements

| | Windows · NVIDIA GPU | Windows · CPU | macOS |
|---|---|---|---|
| **Hardware** | NVIDIA GPU, 8 GB VRAM recommended (4 GB minimum) | 6–8 core CPU recommended | Apple M1 or newer |
| **Memory** | 16 GB | 8 GB minimum, 16 GB recommended | 8 GB minimum, 16 GB recommended |
| **Disk** | ~6 GB + up to 3 GB of models | ~2 GB + up to 3 GB of models | ~2 GB + up to 3 GB of models |

Stems are saved to **Music/ORemove**, and ORemove tells you when a new version is out. Having trouble installing? See [installation problems](INSTALL.md#9-installation-problems).

## YouTube and SoundCloud links

YouTube and SoundCloud downloads use [yt-dlp](https://github.com/yt-dlp/yt-dlp), which needs updating whenever those sites change. ORemove installs yt-dlp updates automatically (**Settings → YouTube and SoundCloud**) and sets up [Deno](https://deno.com), which YouTube now requires, the first time you paste a YouTube link (a one-time 40 MB download). SoundCloud links can be track pages or the app's share links; tracks SoundCloud only offers as a 30-second preview (Go+) or copy-protects (many major-label releases) can't be downloaded. Your own audio files are never affected.

## Running from source

Requires Python 3.10+ and FFmpeg. For an NVIDIA GPU, first install the CUDA build of PyTorch (`pip install torch torchvision --index-url https://download.pytorch.org/whl/cu126`).

```bash
pip install -r requirements.txt
```

```bash
python app.py
```

ORemove is a Python engine ([`app.py`](app.py)) built on [audio-separator](https://github.com/nomadkaraoke/python-audio-separator) and [yt-dlp](https://github.com/yt-dlp/yt-dlp), with a web interface ([`ui/`](ui)) in a native window via [pywebview](https://pywebview.flowrl.com). The [build workflow](.github/workflows/build.yml) packages and tests all three editions on GitHub Actions.

## Feedback and crash reports

- **Ideas or feedback?** Message me on Instagram: **[@newmoney_uk](https://www.instagram.com/newmoney_uk/)**.
- **Crashed or something not working?** Open **Settings → Activity → Open log folder** and email `oremove.log` to **[newmoneymadeit@gmail.com](mailto:newmoneymadeit@gmail.com)**, with a short note of what you were doing.

## License

ORemove is licensed under [PolyForm Shield 1.0.0](LICENSE), with an added permission to share it for free:

- **You can** use it for anything, including paid music work, change it, and give it away for free (on its own or bundled with other free software).
- **You can't** sell it (or a changed version), charge for access to it, or bundle it with anything paid.

Separation is powered by [audio-separator](https://github.com/nomadkaraoke/python-audio-separator) and the models of the [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) community; these and the other bundled components (yt-dlp, PyTorch, FFmpeg, pywebview) keep their own licenses. See [third-party notices](THIRD-PARTY-NOTICES.md).

ORemove is not affiliated with YouTube, Google, SoundCloud, Apple or the Ultimate Vocal Remover project.
