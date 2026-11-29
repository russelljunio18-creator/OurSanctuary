---
name: playlistai
description: Set up, run, tune or debug PlaylistAI (github.com/DavidHunterJS/playlistai), a pipeline that learns someone's music taste from their Subsonic playlists using YAMNet audio embeddings and a small Keras classifier, then pushes ranked "Discover" playlists back to Subsonic/DSub. Use when the user wants AI music discovery or recommendations from their own music library, asks about any PlaylistAI phase (scan, prep, extract, train, inference, push, sync), or wants to retrain from Subsonic stars.
---

# PlaylistAI

PlaylistAI trains a binary "I like this" classifier on a personal music library and
ranks the songs the owner hasn't listened to yet. It is plain Python scripts plus one
SQLite file. It is not a library or a web service.

Source: `https://github.com/DavidHunterJS/playlistai` (no license file, so clone and
run it; don't copy its code into other projects). Before changing or running it,
read its `CLAUDE.md` and `config.py`: they hold the current details.

## What the user needs

Check these first and say plainly what's missing:

- **A music library on disk** served by a **Subsonic-compatible server**
  (Subsonic, Airsonic, Navidrome…). Training labels come from its playlists.
- **Enough playlists**: positives are every playlisted song. A few hundred is a
  bare minimum; the original setup had about 8,000.
- **A way to tell "heard" from "not heard"**: dated folder names (`YYYY-WW`,
  `YYYY-MM-DD`, `YYYY-MM`, `YYYY`) compared against `PLAYLISTAI_EXPLORED_CUTOFF`,
  and/or top-level folders in `EXPLORED_FOLDER_NAMES` (`config.py`, default `{"mp3"}`).
  Explored but never playlisted = negative. Unexplored = what gets ranked.
  If the library has no such structure, this is the main thing to adapt.
- **A GPU machine for phases 3–5** (the original used a rented RunPod RTX 3090,
  reaching the music through an rclone SFTP mount). CPU works but is very slow on
  a large library.

## Configuration

Everything is in `config.py`, overridable by environment variables
(copy `.env.example` to `.env`, then `export $(grep -v '^#' .env | xargs)`):

| Variable | Meaning |
|---|---|
| `PLAYLISTAI_MUSIC_ROOT` | Root of the music collection (or the rclone mount on the GPU box) |
| `PLAYLISTAI_DB_PATH` | SQLite file; it moves between machines and is the source of truth |
| `PLAYLISTAI_PLAYLIST_DIR` | M3U playlist directory |
| `PLAYLISTAI_EXPLORED_CUTOFF` | Folders dated before this count as explored |
| `SUBSONIC_URL` / `SUBSONIC_USER` / `SUBSONIC_PASS` | Subsonic API access |
| `SUBSONIC_MUSIC_ROOT` | Music root as Subsonic sees it; Subsonic paths are relative to it |

Never write real Subsonic credentials into files that get committed, and never
echo them back in chat.

Tunables in `config.py`: `NEGATIVE_SAMPLE_SIZE` (8000), `RANDOM_SEED` (42),
`TRAIN_VAL_SPLIT` (0.8), `CLIP_SECONDS` (60), `CHECKPOINT_EVERY` (500),
`FOLDER_GENRE_MAP`, `YAMNET_GENRE_MAP`, `YAMNET_CONFIDENCE_THRESHOLD` (0.3),
`SIMILARITY_MIN` (0.7), `SIMILARITY_MARGIN` (0.1).

## Install

```bash
pip install -r requirements.txt          # server box: mutagen, tqdm
pip install tensorflow tensorflow-hub librosa pandas numpy tqdm mutagen   # GPU box
```

## The pipeline (run in order)

| Phase | Where | Command | Notes |
|---|---|---|---|
| 1a | server | `python subsonic_export.py --out-dir <dir>` | Subsonic playlists → M3U |
| 1b | server | `python phase1_scan.py [--music-root R] [--cutoff D] [--limit N]` | Files → `songs`, ID3 + folder genre, folder dates. Use `--limit` for a quick test |
| 1c | server | `python phase1_playlists.py [--playlist-dir P] [--music-root R]` | M3U → positive labels |
| 1d | server | `python phase1_report.py` | Coverage report: check it before moving on |
| 2 | server | `python phase2_prep.py [--neg-size N] [--seed S]` | Positives + genre-stratified negatives, 80/20 split → `training_manifest`. Includes starred feedback as positives |
| 3 | GPU | `python phase3_extract.py [--batch-size N] [--clip-seconds S]` | YAMNet on the middle 60 s at 16 kHz mono, mean-pooled to 1024-d. Resumable |
| 4 | GPU | `python phase4_train.py [--epochs 200] [--batch-size 256] [--model-dir model]` | 1024→256→128→1, dropout 0.5, early stopping 15. Writes `playlistai_model.keras`, `norm_stats.npz`, `model_version.txt`; target >75% val accuracy |
| 5 | GPU | `python phase5_inference.py [--skip-extraction] [--skip-inference] [--playlist-dir playlists]` | Embeds unexplored songs (the longest step, resumable), scores them, writes M3U files |
| 6a | server | `python phase6_push.py --playlist-dir <dir>` | M3U → Subsonic playlists (paths resolved to song IDs) |
| 6b | server | `python phase6_sync.py` | Subsonic stars → `feedback` table; run periodically |

`python db.py` creates the schema without scanning.

Between machines, copy the SQLite file (and the `playlists/` output) with `scp`
or `rsync`. Make sure no process is writing it: the DB uses WAL mode, so copy
after a clean exit or run `PRAGMA wal_checkpoint(TRUNCATE);` first.

Phase 5 output: `Discover Master.m3u` (top 200), `Discover House/Rap/Rock-Metal/Pop/EDM-Electronic.m3u`
(top 50 each), `Discover Mystery.m3u` (top 50 with no genre), `Discover Borderline.m3u`
(top 50 scoring 0.45–0.55).

## Retrain loop

When `phase6_sync.py` reports about 50 or more new stars:

1. `python phase2_prep.py` (pulls in the new positives)
2. `python phase3_extract.py` (only songs still missing an embedding need work)
3. `python phase4_train.py`
4. `python phase5_inference.py --skip-extraction`
5. `python phase6_push.py --playlist-dir <dir>`

Predictions are keyed by `model_version`, so old scores stay comparable.

## Genre is only for display

The model sees embeddings only. Genre just sorts songs into playlists, filled by a
cascade into `songs.genre_tag` / `genre_source`: ID3 tag (`id3`) → folder keywords
(`folder`, longest keyword wins) → YAMNet class ≥ 0.3 confidence (`yamnet`) →
cosine similarity to `genre_centroids` > 0.7 and beating the runner-up by 0.1
(`similarity`) → `unknown`. To add a genre, extend both maps in `config.py` and
the playlist list in `phase5_inference.py`.

## Troubleshooting

- **Few or no positives after 1c**: M3U paths don't match scanned paths. Compare
  `--music-root` with `SUBSONIC_MUSIC_ROOT` and a few lines of an exported M3U.
- **Almost nothing explored / unexplored**: folder dates didn't parse or the cutoff
  is wrong. Look at `phase1_report.py` output and sample `folder_date` values.
- **Val accuracy stuck near 50%**: labels are noisy or too few positives; check the
  class balance in `training_manifest` before tuning the model.
- **Push creates empty playlists**: path → Subsonic ID lookup failed; same path-root
  mismatch as above.
- **GPU box disconnected**: rerun phase 3 or 5; they resume from the last checkpoint.
