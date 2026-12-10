# Freesound SFX sourcing

New productions and sound replacements get SFX directly from [Freesound](https://freesound.org), and the shared local sound library is no longer used.
Sources specified by the user still take priority. BGM keeps its separate selection flow, see [sound-design.md](sound-design.md) §2.
This module handles sourcing, downloading and provenance records; frame pinning, mixing and output offset compensation continue to follow sound-design.

## 1. Write the picture as a sound requirement

For each cue, record: the corresponding shot / action, the sound source or material, the target duration, attack / tail, timbre and license requirement.
For example, a paper card sliding in: `paper slide`, 0.2–0.8s, dry, single, no long tail, CC0.
Match the sound source first, then compare duration, the recording description and popularity; do not search only for abstract moods or a broad `click`.

- For a single click / slide, do not pick a long recording that mixes several actions, unless the needed action can be clearly cut out.
- Download counts and number of ratings help with ranking but cannot replace the match; a 4.4 with a large number of ratings is usually more informative than a
  4.9 rated by 6 people. Quote the actual data when recommending, keep missing values as unknown, and never invent them.
- The uploader's description gives clues about the sound source, equipment and processing; prefer a clear, matching actual source.
  Branded equipment does not guarantee quality, and mouth sounds or a built-in microphone do not automatically mean unusable; judge by the project's texture.
- Judge Foley for UI actions and synthesized beeps separately, following aesthetic-rules S1/S4.

## 2. Search

The script is an independent implementation, Python 3.9+ standard library, with no Freesound API key needed; downloading / analysis needs ffmpeg and ffprobe.
Run from the skill root; quote paths that contain spaces. When installed elsewhere, use the script's absolute path.

```bash
python3 assets/scripts/sfx-source.py search "paper slide" --max-duration 1 --limit 5 --output /path/to/video/audio-search.json
python3 assets/scripts/sfx-source.py search "short cinematic impact" --license by --max-duration 3 --pages 2
```

The output JSON contains the ID, title, author, asset page, preview URL, description, duration, download count, rating and number of ratings.
Keep the search relevance order, and filter license and duration again locally. `--pages` is at most 3; narrow the keywords first,
and do not substitute fetching more pages for sourcing. The search output is only for comparison and is not a license credential at download time.

The license defaults to `cc0`; `by` allows CC0 and CC BY. A commercial product film does not accept BY-NC, Sampling+ or unknown licenses.
When the user is willing to accept attribution, `--license by` can be used, with no need to ask again for every sound.

## 3. Download into the current video project

Replace the IDs with candidates returned by this search; `get` also supports known IDs and does not depend on a global cache.

```bash
python3 assets/scripts/sfx-source.py get fs:12345 fs:67890 --out-dir /path/to/video/public/audio/sfx
```

When CC BY is needed, pass `--license by` to `get` as well. Before downloading it re-reads each asset's detail page,
checks the actual license URL and version, and then downloads with bounded concurrency. It does not modify network proxies and does not automatically switch to other sound sources.

Outputs:

- `fs-<id>.mp3`: Freesound's high-quality **lossy MP3 preview**, not the uploader's original WAV.
- `audio-manifest.json`: source, author, asset page, license URL / version, preview marker, download time,
  SHA-256, modification record and the actual audio analysis.
- `FREESOUND-CREDITS.md`: a source and attribution list that can ship with the project; CC BY entries must go into the publishing page description
  or the film credits, and cannot stay only in the project files. Edits such as trimming, speed change and normalization require adding `changes`.

Re-downloading checks the file hash and does not overwrite same-name files that were modified by you or whose origin is unknown. Only one `get` may run per output directory at a time.
When a download partly fails, successful items keep their manifest entries and the command exits non-zero; retry only the failed IDs based on the per-item results.
When there is no matching candidate, adjust the query; when the site times out / rate-limits / changes its page structure, stop automatic calls to that source and state the specific problem.
You may give the asset page for a manual download and then record the source with the same fields; an HTML error page must not be passed off as audio.

When there is an explicit requirement for original quality or lossless processing, obtain the original file from the asset page through the login / download flow Freesound supports;
a preview converted to WAV must not be labeled an "original lossless asset". Record the true file type, address and hash, and re-analyze.

## 4. Analysis, audition and hook-in

`get` automatically decodes and validates with ffprobe and ffmpeg, recording the actual format / sample rate / channels, duration, sample peak,
overall RMS, 10ms RMS energy peak and the active interval relative to the peak -40dB. These are not LUFS, true peak or the exact action onset.
A recording with several actions needs the right peak chosen; the file's global maximum peak cannot be used directly for every cue.

Analyze a processed file separately:

```bash
python3 assets/scripts/sfx-source.py analyze /path/to/video/public/audio/sfx/fs-12345.mp3 --output /path/to/video/audio-analysis.json
```

After processing, update the manifest's file name, SHA-256, `analysis` and `changes`; record the peak times of the original file and the processed file separately. Audition in a browser or lay the candidate under a segment to check timbre, noise floor, tail and its relationship with the music.
When the tool has only metadata / measurement ability, state clearly "not auditioned", and do not describe download counts, waveforms or ffmpeg analysis as how it sounds.
Autonomous creation may choose based on the evidence and continue; when the user asks to hear candidates, give the asset page or a supported local audio preview.

Then hook the fixed files into the central SFX table, derive `from` from `SHOTS` / `beatF`, and compensate the source peak and output offset per
sound-design §4.6. Downloaded files must be saved with the project and cannot merely reference a remote URL.
The workbench shows the project audio; after a new download, rerun `node workbench/scripts/open.mjs <project directory>` to update the index.

## 5. Template and delivery

The historical files in `template/public/audio/` are kept for running and verifying as-is, and are not a sourcing pool for new projects.
When using the template for a new product, keep the SFX action semantics and frame-pin structure, pick sounds from Freesound, then re-measure and re-align;
when the user explicitly asks to reproduce the original sounds, keep that requirement and verify the sound source against the template's license records.
The complete record from before the shared SFX directory was removed can be looked up in Git history, and BGM licensing is still in `assets/audio/ATTRIBUTION.md`.

Deliver the audio files, the manifest, the attribution list and the SFX timetable. See [final-review.md](final-review.md) A10 for the final review.

The sourcing method references [vibe-motion/sound](https://github.com/vibe-motion/sound) (version consulted: `01f81d6`);
this repo's CLI is an independent implementation and does not bring in its scripts or personal Clash configuration.
