**ORemove - AI Powered Vocal Isolator**: clean acapellas and instrumentals from YouTube links and your own audio files. Free, and everything runs on your computer.

## What's new in 1.5.9
**New: drums.** Choose **Vocals + Drums** (next to Quality) to also split the instrumental into **Drums** and **Melody** (the instrumental without drums). You get four stems: **Play** hears one, **Solo** adds stems together (Drums + Melody always add up to the instrumental), and on Windows **Drag all to DAW** drags every stem into your DAW at once. It uses the BS-Roformer SW model (a one-time 700 MB download on first use) and takes about twice as long as vocals only.

**New: SoundCloud links.** Paste a SoundCloud track link (or a share link from the SoundCloud app) just like a YouTube link. Tracks that SoundCloud only offers as a 30-second preview (Go+) or copy-protects (many major-label releases) can't be downloaded; ORemove tells you why.

**New: Full song.** Choose **Full song** under Stems to save the whole song as it is, with no separation (WAV or MP3, with BPM and key). It's quick, and **Separate this song** on the results splits it later without downloading it again.

**Faster separation.** The stems come out the same (the new engine was checked sample by sample against the old one).
- **Batches finish sooner.** While one song separates, the next one downloads and the previous one is saved and gets its BPM and key, so the GPU never waits. The model also loads while your first song downloads.
- **Each song is read once.** Audio goes straight into memory instead of through a temporary WAV file, and stems are written straight into your output folder.
- **Macs:** on some Macs, PyTorch can't do part of the Roformer models' maths on the Apple GPU, so those steps ran on the CPU, copying audio back and forth for every chunk. ORemove can now do them on the GPU. Run the **speed test** (**Settings → Performance**) once so it picks the fastest option for your Mac; the log file shows which way your Mac uses.
- **Faster on bigger NVIDIA cards:** cards with 10 GB or more separate two chunks at a time (the speed test also tries four on 12 GB cards), and drop back automatically if memory runs short.
- **No more pauses between chunks:** the GPU keeps working while the previous chunk's result is added up, instead of stopping to copy it back to the CPU.
- **Faster CPU edition:** one thread per physical core, and faster handling of very small numbers. The speed test can now tune the CPU edition too.
- **Models load about 40% faster** the first time after opening ORemove.
- **Opens quietly:** ORemove no longer loads the AI model onto your GPU as soon as it opens (which spun up GPU fans and slowed opening). It loads once you click the link box, Browse or drag a file in.
- **More accurate BPM:** the tempo is now measured over the whole song, so a missed or extra beat no longer throws it off, and readings above 200 BPM are halved (with the full value shown as the alternative).

<details>
<summary><b>Earlier updates (1.5.6 to 1.5.8)</b></summary>

**1.5.8**
- **BPM and key detection** from the instrumental, with Camelot codes, on the results and in History (**Settings → Output** to turn off).
- **Stop works straight away**, and progress shows each chunk.
- **Fixed:** releasing *Drag to DAW* over ORemove's own window started separating the stem again.
- Steadier on long songs and smaller GPUs, GPU memory returned after every song, faster YouTube downloads and instant playback.

**1.5.7**
- **Speed test** (**Settings → Performance**) finds the fastest way to run the Roformer models on your GPU. Recommended on Macs.
- More accurate time remaining, a log file for problem reports (**Settings → Activity**), better GPU memory handling on Macs, and every library locked to a tested version.

**1.5.6**
- A cleaner, darker design; the model menu shows which models are installed.
- One-file NVIDIA install, update notices, and a welcome guide on first launch.
- More reliable YouTube links (Deno is set up automatically alongside yt-dlp updates).
- Drag stems into your DAW from the results (Windows).
- Faster WAV output that keeps your file's bit depth, and no more console windows flashing up.
</details>

## Download

| Edition | Download |
|---|---|
| **Windows · NVIDIA GPU** (GeForce GTX 900-series or newer) | `ORemove-NVIDIA-GPU-Setup.exe` only |
| **Windows · CPU** (any PC, including AMD and Intel graphics) | `ORemove-Windows-CPU.zip` |
| **macOS · Apple Silicon** (M1 or newer, macOS 13+) | `ORemove-macOS-AppleSilicon.dmg` |

- **NVIDIA:** run the Setup. It downloads the rest of ORemove (about 1.9 GB), checks every part and deletes the downloaded parts afterwards; the `.bin` and `parts.txt` files below are what it fetches, so you don't need them. No admin rights needed. **GPU acceleration on Windows works with NVIDIA cards only**; use the CPU edition on other PCs (it's much slower).
- **CPU:** extract the zip and run `ORemove.exe`.
- **Mac:** open the dmg and drag ORemove into Applications. macOS blocks it the first time because it isn't notarized; the installation guide has the one-time fix.
- **Windows SmartScreen** may warn because the app isn't code-signed: click **More info**, then **Run anyway**.

FFmpeg and the MDX-Net model are included; Roformer models download once, on first use. Step-by-step help: [installation guide](https://github.com/crawfordj0611-lang/ORemove-Vocal-Isolator-/blob/main/INSTALL.md).

---

**ORemove is free.** It's licensed under [PolyForm Shield 1.0.0](https://github.com/crawfordj0611-lang/ORemove-Vocal-Isolator-/blob/main/LICENSE) with permission to share it for free, but never charge for it. If anyone charged you for ORemove, you've been scammed.

**Use ORemove responsibly:** only separate audio you own, have permission to use, or are otherwise legally allowed to use. Releasing or selling stems from someone else's music usually needs the rights holder's permission, and downloading from YouTube or SoundCloud may break their Terms of Service.
