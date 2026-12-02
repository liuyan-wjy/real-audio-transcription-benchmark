# Real-Recording AI Audio & Video Transcription Benchmark (Nov 2026)

Public, reproducible real-world benchmark comparing **VoceText**, **TurboScribe (Free, Whale default)**, and **Otter.ai (Basic Free)** on publicly licensed audio and video recordings, alongside a checked November–December 2026 comparison of free online transcription and SRT subtitle tiers.

- **Full benchmark report & methodology:** [vocetext.com/blog/real-audio-transcription-benchmark](https://vocetext.com/blog/real-audio-transcription-benchmark)
- **Free audio transcription tools compared (updated Dec 2026):** [vocetext.com/blog/free-audio-transcription-tools-compared](https://vocetext.com/blog/free-audio-transcription-tools-compared)
- **Free SRT subtitle generators compared (updated Dec 2026):** [vocetext.com/blog/free-subtitle-generators-compared](https://vocetext.com/blog/free-subtitle-generators-compared)
- **Side-by-side comparisons:** [VoceText vs TurboScribe](https://vocetext.com/turboscribe-alternative) · [VoceText vs Otter.ai](https://vocetext.com/otter-alternative)

> **Disclosure:** This benchmark is maintained by the author of [VoceText](https://vocetext.com/). Every test uses publicly licensed recordings and ear-audited ground truth (`2026-11-23/*.ref.json`), and we publish both where VoceText leads (long MP4 upload size and end-to-end speed) and where competitors beat VoceText (heavily accented two-speaker diarization).

---

## Live Benchmark Summary (23 November 2026)

### Test 1: 24-Minute Accented MP4 Video (Single Speaker)
- **Source:** [NASA SpaceX Crew-1 Interviews: Soichi Noguchi](https://images.nasa.gov/details/jsc2020m000250_Crew-1_Interview_Reel_Soichi_Noguchi_MP4_1080) (Public Domain) — 24 min 04 s, 48.0 MB MP4 (480p H.264 + untouched 48 kHz AAC audio).
- **Ground truth:** Three 2-minute ear-audited windows (`00:00–02:00`, `09:30–11:30`, `19:30–21:30`, **768 normalized words**). See [`2026-11-23/sample2-nasa-windows.ref.json`](./2026-11-23/sample2-nasa-windows.ref.json).

| Service & Settings (23 Nov 2026) | End-to-End Time | Effective Speed | Uploaded Data | Coverage | 3-Window Audited WER (768 words) | Free/Tested Exports |
| --- | ---: | ---: | ---: | --- | --- | --- |
| **[VoceText](https://vocetext.com/)** (Whisper `large-v3-turbo`, 3 parallel chunks) | **55.9 s** | **25.8×** | **3.92 MB** (Ogg/Opus, **91.8% smaller**) | Complete (`24:04`) | **4.17%** (32 edits) | TXT, Word (DOCX), SRT, VTT, JSON (no watermark) |
| **TurboScribe** (Free · Whale default) | 151.6 s | 9.5× | 48.0 MB (full MP4) | Complete (`24:04`) | **3.91%** (30 edits) | TXT (banner line), DOCX, PDF, SRT, VTT |
| **Otter.ai** (Basic Free · English US) | 203.2 s | 7.1× | 48.0 MB (full MP4) | **Stopped at 10:40** (>55% missing despite deducting 24 min) | Incomplete (6.42% on Window 1) | TXT only (DOCX/PDF/SRT paid) |

### Test 2: Heavily Accented 2-Speaker Oral-History Interview (3m 33s MP3)
- **Source:** [Phil Baker interviewed by Rachael Pirie](https://wp.lancs.ac.uk/jukebox/stories/interviews/jbp-bl-01/) (Lancaster University Jukebox Project, `GB366/2/BL/1/2`, CC BY 4.0) — excerpt `01:23.0–04:56.0` (3.26 MB MP3).
- **Ground truth:** Full excerpt audited by ear (**556 normalized words**, **13 speaker turns**). See [`2026-11-23/sample1-accented-interview.ref.json`](./2026-11-23/sample1-accented-interview.ref.json).

| Service & Settings (23 Nov 2026) | End-to-End Time | Uploaded Data | WER (556 words) | Speaker Word Error | Turns Detected |
| --- | ---: | ---: | --- | --- | --- |
| **[VoceText Pro](https://vocetext.com/interview-transcription)** (Deepgram Nova-3, auto speaker count) | **~18 s** | **632 KB** (Ogg/Opus) | 18.35% (102 edits) | 5.45% (29 / 532) | 7 / 13 |
| **TurboScribe Free** (Whale default, `2 speakers` set) | ~54 s | 3.26 MB (MP3) | **11.15%** (62 edits) | **0.18%** (1 / 544) | 11 / 13 |
| **Otter.ai Basic** (English US, auto speakers) | 38.9 s | 3.26 MB (MP3) | 14.57% (81 edits) | 0.92% (5 / 542) | 12 / 13 |

*Why we publish Test 2 openly:* On heavily accented, reverberant two-speaker English with rapid 1–2 second interjections, VoceText Pro finished fastest (~3× faster than TurboScribe) but trailed TurboScribe Whale (with an explicit 2-speaker hint) and Otter.ai on both WER and speaker attribution.

---

## Free Online Transcription Tiers Compared (Updated 1 December 2026)

| Tool | How Checked | Sign-Up Needed? | Free Limit | Free Exports | Notes / Catch |
| --- | --- | --- | --- | --- | --- |
| **[VoceText](https://vocetext.com/)** | Live test (23 Nov 2026; pricing updated 1 Dec 2026) | **No** (guest); optional free account | **Guest:** 1 file/day, 10 min<br>**Free acct:** 2 files/day, 30 min/file, 3 hrs/mo | TXT, Word (DOCX), SRT, VTT, JSON (no watermark) | Browser extracts audio locally; 20 languages; no translation; **$5 one-time 7-Day Pass** (10 hrs, up to 1 hr speaker ID, no subscription) or Pro ($10/mo or $96/yr, 100 hrs/mo, up to 10 hrs speaker ID) |
| **TurboScribe Free** | Live test (23 Nov 2026) | Yes | 3 files/day, 30 min/file | DOCX, PDF, SRT, VTT, TXT | Free speaker labels; TXT adds banner line; uploads full video |
| **Otter.ai Basic** | Live test (23 Nov 2026) | Yes | 300 min/mo, 30 min/file, **3 lifetime imports** | TXT only | Built for live meetings; DOCX/SRT locked to Pro; stopped at 10:40 on 24m MP4 test |
| **Riverside Transcriber** | Vendor docs (Nov 2026) | No | No stated cap (standalone tool) | TXT, SRT | No DOCX export; no speaker labels on standalone free tool |
| **Notta Free** | Vendor docs (Nov 2026) | Yes | 120 min/mo, **3-min cap per file** | Limited on Free | 3-minute per-file cap limits full interviews |
| **Local browser WebGPU tools** (OpenSubs, EarScribe, TranscriptBalance) | Vendor docs (Nov 2026) | No | Unlimited (device bound) | Usually TXT, SRT, VTT (DOCX varies) | Requires ~100–800 MB local model download; depends on WebGPU/GPU |
| **OpenAI Whisper / MacWhisper (free)** | Vendor docs (Nov 2026) | No | Unlimited offline | TXT, SRT, VTT | Desktop install required; MacWhisper is macOS-only |

---

## Files in This Repository

```text
2026-11-23/
  README.md                             Scoring methodology, ffmpeg prep command & known limits
  summary.json                          Machine-readable timings, byte counts, WER & speaker metrics
  sample1-accented-interview.ref.json   Ear-audited reference (3m 33s, 556 words, 13 speaker turns)
  sample2-nasa-windows.ref.json         Ear-audited reference (three 2-min windows, 768 words)
```

## Quick Links to VoceText Tools
- [Transcribe Audio to Text Free Online](https://vocetext.com/)
- [Video to SRT Converter](https://vocetext.com/video-to-srt) · [Free Subtitle Generator](https://vocetext.com/subtitle-generator)
- [Audio to Word (DOCX) Converter](https://vocetext.com/audio-to-word) · [MP3 to Text](https://vocetext.com/mp3-to-text)
- [Interview Transcription](https://vocetext.com/interview-transcription) · [Pricing & $5 7-Day Pass](https://vocetext.com/pricing)

## License & Attribution
- Reference transcripts in `2026-11-23/` derive from NASA Public Domain media (Sample 2) and Lancaster University Jukebox Project Archive under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Sample 1).
