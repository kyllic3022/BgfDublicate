# Metadata Duplicate Toolkit (Windows)

This repo contains **non-hash** duplicate tools based on filename timestamps and metadata.

It now includes:
- image/media name+metadata scanner + GUI reviewer
- video metadata-only scanner + GUI reviewer

No paid API is used.

## Included Scripts

### Image/Media Name+Metadata
- `name_meta_duplicates.py`
  - CLI scan/report.
  - Groups duplicates by `timestamp`, `metadata`, or `either`.
- `name_meta_review_gui.py`
  - GUI review for `name_meta_duplicates.py` CSV.
  - Run scan inside GUI, preview, choose KEEP/DELETE, move to quarantine.

### Video Metadata-Only
- `video_meta_duplicates.py`
  - CLI scan/report for video files only.
  - Uses metadata only (no content hashing / no frame fingerprinting).
- `video_meta_review_gui.py`
  - GUI review for `video_meta_duplicates.py` CSV.
  - Run scan inside GUI, choose KEEP/DELETE, thumbnail preview (with ffmpeg), quarantine move.

## Requirements

- Windows + Python 3.11
- Install Python dependencies:

```bash
pip install -r d:\unduplicate\requirements.txt
```

## Optional: FFmpeg (Recommended)

FFmpeg enables:
- richer video metadata extraction (`video_meta_duplicates.py`)
- video preview thumbnails in `video_meta_review_gui.py`

If `winget` is available:

```bash
winget install --id Gyan.FFmpeg -e
```

If `winget` is not available and `choco` is installed (run terminal as Administrator):

```bash
choco install ffmpeg -y
```

Verify:

```bash
ffmpeg -version
ffprobe -version
```

## A) Name/Metadata Scanner (CLI)

Basic scan:

```bash
python d:\unduplicate\name_meta_duplicates.py --paths "D:\StkBackup" --basis either
```

Timestamp only:

```bash
python d:\unduplicate\name_meta_duplicates.py --paths "D:\StkBackup" --basis timestamp
```

Metadata only:

```bash
python d:\unduplicate\name_meta_duplicates.py --paths "D:\StkBackup" --basis metadata
```

With excludes + custom extensions:

```bash
python d:\unduplicate\name_meta_duplicates.py --paths "D:\StkBackup" --basis either --exclude "D:\StkBackup\WhatsApp" "*\thumbnails\*" --extensions .jpg .jpeg .png .webp .mp4
```

Output file pattern:
- `name_meta_duplicates_YYYYmmdd_HHMMSS.csv`

## B) Name/Metadata Review GUI

Open with CSV:

```bash
python d:\unduplicate\name_meta_review_gui.py --csv "D:\unduplicate\name_meta_duplicates_20260302_165623.csv"
```

Open GUI only (scan inside app):

```bash
python d:\unduplicate\name_meta_review_gui.py
```

GUI notes:
- Dark mode enabled.
- `Hide Controls` button to reclaim vertical space.
- Drag the preview splitter up/down to enlarge preview.
- `Mark Selected As KEEP` sets keeper per group.
- `Move Selected Duplicates` moves non-keepers to quarantine.

## C) Video Metadata Scanner (CLI)

Basic scan:

```bash
python d:\unduplicate\video_meta_duplicates.py --paths "D:\StkBackup"
```

With excludes:

```bash
python d:\unduplicate\video_meta_duplicates.py --paths "D:\StkBackup" --exclude "D:\StkBackup\WhatsApp Video" "*\cache\*"
```

Custom video extensions:

```bash
python d:\unduplicate\video_meta_duplicates.py --paths "D:\StkBackup" --extensions .mp4 .mov .mkv .avi
```

Custom report path:

```bash
python d:\unduplicate\video_meta_duplicates.py --paths "D:\StkBackup" --report-csv "D:\unduplicate\video_dupes.csv"
```

Output file pattern:
- `video_meta_duplicates_YYYYmmdd_HHMMSS.csv`

## D) Video Metadata Review GUI

Open with CSV:

```bash
python d:\unduplicate\video_meta_review_gui.py --csv "D:\unduplicate\video_meta_duplicates_20260302_220937.csv"
```

Open GUI only (scan inside app):

```bash
python d:\unduplicate\video_meta_review_gui.py
```

Video GUI notes:
- Dark mode enabled.
- Splitter + Hide Controls available.
- Video thumbnail preview requires ffmpeg.
- If ffmpeg is missing, review still works without thumbnail.

## Quarantine Safety

Default quarantine folder:
- `C:\Dedupe_Quarantine`

Move behavior:
- never hard-deletes
- preserves path structure by drive/folders
- collision-safe file naming (`__1`, `__2`, ...)
- best-effort atomic move with fallback copy+replace+remove

## Keep/Delete Guidance

Recommended KEEP choice per group:
- best quality (higher resolution / larger size when relevant)
- best source path (original capture folder over forwarded/download folders)
- version you actually want to keep

Recommended DELETE candidates:
- other files in the same group after selecting one KEEP

Important:
- metadata/timestamp matching can produce false positives
- always review uncertain groups before moving files
