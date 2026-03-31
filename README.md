# Enenlhet Audio and Video Processing Utilities

This repository contains two command-line Python utilities:

- `asr2eaf.py` — transcribes WAV audio with a Wav2Vec2 model, writes segment-level CSV output, and can create or augment ELAN `.eaf` files. 
- `merge-video-files.py` — merges sequential VOB/MP4/MOV chunks for a given disk into a single MP4 using `ffmpeg`. 

These scripts are intended for language documentation and media-processing workflows, especially where audio transcription needs to be aligned with ELAN annotations and where video distributed across multiple files must be recombined into a more usable deliverable.

## Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Script 1: `asr2eaf.py`](#script-1-asr2eafpy)
- [Script 2: `merge-video-files.py`](#script-2-merge-video-filespy)
- [Typical workflows](#typical-workflows)
- [Notes and caveats](#notes-and-caveats)

## Overview

### `asr2eaf.py`

`asr2eaf.py` supports several transcription workflows from the command line:

- transcribe a single WAV file in fixed-length chunks
- transcribe all WAV files in a directory, optionally recursively
- segment audio by pauses instead of fixed durations
- use the time spans from an existing ELAN `.eaf` file as transcription windows
- write results to CSV
- create a new ELAN file containing ASR output
- merge a new ASR tier into an existing ELAN file

The script is built around a Wav2Vec2 CTC model, defaults to `sjhuskey/enenlhet-wav2vec2-model`, and normalizes audio to mono, 16 kHz before inference. 

### `merge-video-files.py`

`merge-video-files.py` scans the current directory for files named according to this pattern:

```text
CLA-00171_01_Disk1.VOB
CLA-00171_02_Disk1.MP4
CLA-00171_03_Disk1.MOV
```

It groups files by base identifier and disk number, sorts them by sequence, and uses `ffmpeg` to concatenate them into a single H.264/AAC MP4 in a `merged_mp4/` directory. The script also applies `yadif` deinterlacing, which is helpful for DVD-derived VOB sources. 

## Requirements

### General

- Python 3.10+
- A Unix-like shell environment is recommended

### For `asr2eaf.py`

Python packages imported by the script include: 

- `torch`
- `torchaudio`
- `pydub`
- `tqdm`
- `transformers`
- `pympi-ling`

You will also typically want:

- `ffmpeg` installed on the system, because `pydub` commonly relies on it for audio handling

### For `merge-video-files.py`

- `ffmpeg` must be installed and available on your `PATH`, since the script invokes it via `subprocess`. 

## Installation

Create and activate a virtual environment, then install the Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install torch torchaudio pydub tqdm transformers pympi-ling
```

Install `ffmpeg` separately using your package manager.

Examples:

```bash
# Debian/Ubuntu
sudo apt-get install ffmpeg

# macOS with Homebrew
brew install ffmpeg
```

## Script 1: `asr2eaf.py`

### What it does

The script transcribes WAV audio and outputs structured segment-level data containing: 

- source audio filename
- segment index
- start and end times in milliseconds
- start and end times in seconds
- segment path when temporary chunk files are used
- predicted text

It can then use those rows to:

- write a CSV file
- build a new ELAN `.eaf`
- merge ASR output as a new tier into an existing `.eaf`

### Main modes

#### 1. Single-file transcription with fixed-length chunks

```bash
python asr2eaf.py \
  --wav path/to/audio.wav \
  --out-csv out/audio.csv \
  --segment-ms 20000 \
  --model sjhuskey/enenlhet-wav2vec2-model \
  --segment-dir work/segments \
  --to-eaf \
  --new-eaf out/audio.eaf \
  --tier-name ASR
```

This mode splits the WAV into fixed-duration segments, transcribes each segment, writes a CSV, and optionally creates a new ELAN file. 

#### 2. Batch transcription of a directory of WAV files

```bash
python asr2eaf.py \
  --batch-dir path/to/wavs \
  --recursive \
  --out-csv-template out/csv/{stem}.csv \
  --segment-dir-template work/segments/{stem} \
  --to-eaf \
  --new-eaf-template out/eaf/{stem}.eaf \
  --tier-name ASR
```

This mode finds WAV files in a directory, transcribes them one by one, and expands `{stem}` in output templates using the input filename stem. 

#### 3. Pause-based segmentation

```bash
python asr2eaf.py \
  --wav path/to/audio.wav \
  --out-csv out/audio.csv \
  --pause-based \
  --min-pause-ms 150 \
  --rel-thresh-db 16
```

Instead of cutting the audio into fixed-size windows, this mode uses silence detection to find speech regions and transcribe those spans. The script exposes options for silence threshold, pause length, retained silence padding, and maximum chunk length. 

#### 4. Align transcription to an existing EAF

```bash
python asr2eaf.py \
  --wav path/to/audio.wav \
  --align-to-eaf path/to/existing.eaf \
  --align-tiers Tier1,Tier2 \
  --out-csv out/aligned.csv
```

In this mode, the script reads annotation time spans from an existing ELAN file and uses those spans as the transcription windows. If `--wav` is not provided, it attempts to resolve media from the EAF media descriptors. 

#### 5. Build a new EAF

```bash
python asr2eaf.py \
  --wav path/to/audio.wav \
  --out-csv out/audio.csv \
  --to-eaf \
  --new-eaf out/audio.eaf \
  --tier-name ASR
```

The script creates a new ELAN file, links the media, creates a time-alignable linguistic type if needed, adds a tier, and writes each transcription segment as an annotation. It can also generate or assign a URN property. 

#### 6. Merge ASR output into an existing EAF

```bash
python asr2eaf.py \
  --wav path/to/audio.wav \
  --out-csv out/audio.csv \
  --to-eaf \
  --merge-eaf path/to/existing.eaf \
  --out-eaf out/existing_with_asr.eaf \
  --tier-name ASR
```

This adds a new tier to an existing ELAN file. The script exits if the requested tier name already exists. 

### Important options

Some of the most useful CLI options are: 

- `--wav` — input WAV for single-file processing
- `--batch-dir` — process all WAV files in a directory
- `--from-csv` — skip transcription and reuse an existing CSV
- `--segment-ms` — fixed segment length in milliseconds
- `--pause-based` — segment audio by pauses
- `--align-to-eaf` — derive windows from an existing ELAN file
- `--align-tiers` — comma-separated tier names to read from the EAF
- `--to-eaf` — write ELAN output
- `--new-eaf` — create a new ELAN file
- `--merge-eaf` — merge into an existing ELAN file
- `--tier-name` — name of the ASR tier
- `--participant` — optional ELAN participant value
- `--urn`, `--no-generate-urn`, `--ensure-urn-on-merge` — control URN handling

### Output

Typical outputs include: 

- CSV files with segment-level transcription results
- temporary segmented WAV files when fixed-length chunking is used
- newly created ELAN `.eaf` files
- modified copies of existing ELAN `.eaf` files with an added ASR tier

## Script 2: `merge-video-files.py`

### What it does

This script merges video chunks for each disk into a single MP4 file. It:

1. scans the current directory for `.VOB`, `.MP4`, and `.MOV` files
2. matches names against a specific regular expression
3. groups files by collection identifier and disk number
4. sorts each group by sequence number
5. runs `ffmpeg` to concatenate the decoded streams
6. writes output to `merged_mp4/<BASE>_Disk<N>.mp4` 

### Expected filename format

```text
CLA-xxxxx_nn_DiskN.ext
```

Where:

- `CLA-xxxxx` is the base identifier
- `nn` is a two-digit sequence number
- `DiskN` is the disk number
- `ext` is `vob`, `mp4`, or `mov` in any case variation 

### Usage

Run the script in the directory containing the video chunks:

```bash
python merge-video-files.py
```

The script creates:

```text
merged_mp4/CLA-00171_Disk1.mp4
```

for each detected disk group. 

### ffmpeg behavior

The script builds a `filter_complex` graph that concatenates decoded video and audio streams, then re-encodes the result as:

- video: H.264 via `libx264`
- audio: AAC at `192k`
- pixel format: `yuv420p`
- MP4 with `+faststart` enabled for improved playback behavior

If `ffmpeg` encounters an audio-track issue, the script retries as video-only output. It also applies `yadif` deinterlacing. 

## Typical workflows

### Transcribe WAV files and create ELAN files

```bash
python asr2eaf.py \
  --batch-dir recordings \
  --recursive \
  --out-csv-template out/csv/{stem}.csv \
  --new-eaf-template out/eaf/{stem}.eaf \
  --segment-dir-template work/segments/{stem} \
  --to-eaf
```

### Add ASR tiers to a set of existing ELAN files

```bash
python asr2eaf.py \
  --batch-dir recordings \
  --align-to-eaf-template existing_eaf/{stem}.eaf \
  --out-csv-template out/csv/{stem}.csv \
  --merge-eaf-template existing_eaf/{stem}.eaf \
  --out-eaf-template out/eaf/{stem}_with_asr.eaf \
  --to-eaf
```

### Recombine DVD or camera chunks into a single MP4

```bash
python merge-video-files.py
```

## Notes and caveats

- `asr2eaf.py` expects WAV input for transcription workflows. 
- `merge-video-files.py` only processes files in the current directory and does not recurse into subdirectories. 
- The video-merging script depends on a strict filename convention. Files that do not match the regular expression are ignored. 
- The default ASR model is specific to Enenlhet. If you use a different model, verify that preprocessing and decoding assumptions still fit your data. 
- Temporary audio segments created by `asr2eaf.py` are not automatically cleaned up by the script. 
- Review the scripts before production use. In particular, repository maintainers may wish to standardize script naming and perform a quick validation pass on CLI argument definitions and function calls. This README describes the intended repository purpose and the workflows reflected in the uploaded files.  

## License

The tools in this repository are licensed under the [MIT](./LICENSE) license.

## AI Attribution Statement

This work was primarily AI-generated. AI was used to make stylistic edits, such as changes to structure, wording, and clarity. AI was used to make content edits, such as changes to scope, information, and ideas. AI was used to make new content, such as text, images, analysis, and ideas. AI was prompted for its contributions, or AI assistance was enabled. AI-generated content was reviewed and approved. The following model(s) or application(s) were used: ChatGPT 5.2.

[![](abbreviated_statement.svg)](https://aiattribution.github.io/statements/AIA-PAI-SeCeNc-Hin-R-?model=ChatGPT%205.2-v1.0)
