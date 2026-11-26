# Real-recording transcription benchmark (23 November 2026)

Published data behind https://vocetext.com/blog/real-audio-transcription-benchmark.

```
/benchmarks/2026-11-23/
  summary.json                          timings, settings, uploaded bytes and scores
  sample1-accented-interview.ref.json   ear-audited reference: full 3m33s excerpt, 13 speaker turns
  sample2-nasa-windows.ref.json         ear-audited reference: three 2-minute windows (768 words)
```

## How the scores were produced

Each service's TXT export was scored against the reference files above with
word-level Levenshtein WER after normalization (case-insensitive, punctuation
and fillers stripped, contractions and spellings normalized; the full rule set
is listed under `normalization` in `summary.json`). Speaker word error is the
share of matched words attributed to the wrong speaker turn.

The scorer and the raw service exports live in the VoceText source repository
and are not published here. Every WER, edit count, speaker score and window
score in `summary.json` was re-checked by that scorer before publication.
Timings and upload sizes are single manual measurements and cannot be
re-derived from these files.

To check a transcript yourself, download a reference file, normalize your
hypothesis the same way, and compute WER with any standard tool (for example
`jiwer` in Python).

## Source media

The audio and video files are not committed.

- **sample1** — Lancaster University Jukebox Project, Phil Baker interviewed by
  Rachael Pirie (CC BY 4.0). Excerpt `00:01:23.0–00:04:56.0` of
  `JBP-02-BL-01-02-20240611X.mp3`, delivered as a 24 kHz stereo 128 kbps MP3
  (3,413,932 bytes). The exact command used to cut the excerpt was not
  recorded, so a re-cut file may differ by a few bytes.
- **sample2** — NASA Crew-1 interview reel, Soichi Noguchi (public domain).
  The `~medium.mp4` (427,592,706 bytes) was re-encoded to 480p with the audio
  stream copied untouched:
  `ffmpeg -i orig.mp4 -vf "scale=480:-2" -c:v libx264 -b:v 110k -c:a copy`
  (result: 50,316,328 bytes).

URLs for both are in `summary.json`.

## Known limits

- Sample 2 audits about 25% of the transcript (768 of ~3,040 words). The
  audited windows contain VoceText's first chunk seam (~09:43) but not the
  second (~19:21, about 8 s before window 3 starts).
- The normalizer contains rules specific to these recordings (listed under
  `normalization.sampleSpecificRules` in `summary.json`). Removing them changes no ranking; the largest
  shift is VoceText on sample 1 (18.35% → 19.06%).
- One run per service; timings are not averages.
