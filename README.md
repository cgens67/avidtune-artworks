# AvidTune Artworks Repository

Community-driven animated artworks (`.mp4`) for albums, singles, and EPs in [AvidTune](https://github.com/cgens67/AvidTune).

When an animated artwork matches the currently viewed album, single, or EP, AvidTune streams it silently in place of the static cover and **loops it continuously in the app**.

---

## Directory Structure

```text
avidtune-artworks/
└── albums/
    ├── artists/
    │   ├── {artist_slug}/
    │   │   ├── {playlistId}.mp4
    │   │   ├── {album_title_slug}.mp4
    │   │   └── {albumId}.mp4
    │   └── ...
    ├── {playlistId}.mp4
    └── {album_title_slug}.mp4
```

> **Note on `{playlistId}`:** On YouTube Music, albums, singles, and EPs use playlist IDs starting with `OLAK5uy_...` (from `music.youtube.com/playlist?list=OLAK5uy_...`). This means the **album's `OLAK5uy_...` ID**, **not** regular user-created playlists (e.g., `PL...`).
>
> **Note on Singles & EPs:** YouTube Music registers singles and EPs under the same album architecture, so place single and EP artworks under `albums/` using either `{playlistId}.mp4` or `{track_name}.mp4`.

---

## Video Specifications

To ensure smooth playback, fast loading, and consistent display across AvidTune, all animated artworks should follow these specifications:

| Property | Spec |
| :--- | :--- |
| **Container** | `.mp4` |
| **Aspect Ratio** | **`1:1` (square)** — e.g., `1080×1080` or `720×720` |
| **Frame Rate** | **`60 fps`** |
| **Duration** | **`10–30 seconds`** (designed to **loop seamlessly in the app**) |
| **Audio Track** | **None** (must be muted / stripped so it never interferes with music playback) |
| **Video Codec** | H.264 (`libx264`), Pixel Format `yuv420p` |
| **Streaming Flag** | `faststart` enabled (`moov` atom at the front for instant playback) |
| **File Size** | **≤ 15 MB** recommended (25 MB max to keep streaming snappy and stay well below GitHub limits) |

> **Looping behavior:** Artworks do not need to be manually duplicated or extended inside the video file—AvidTune automatically loops the `.mp4` continuously during playback/viewing. For the cleanest result, make sure the end frame transitions smoothly back into the first frame.

---

## Slug & Normalization Rules

Filenames and folder names (except YouTube IDs) should follow these formatting rules:
* All lowercase letters (`a-z`) and digits (`0-9`).
* Replace all spaces, punctuation, dashes, slashes, and special characters with single underscores (`_`).
* Collapse consecutive underscores into one (`_`).
* Do not leave leading or trailing underscores.
* **Exception:** YouTube IDs (`OLAK5uy_...`, `MPREb_...`) are **case-sensitive** and must keep their exact original casing.

| Entity | Original Name | Normalization Rule | Folder / File Slug |
| :--- | :--- | :--- | :--- |
| **Artist Folder** | Michael Jackson | Lowercase + underscores | `michael_jackson` |
| **Artist Folder** | AC/DC | Replace special characters | `ac_dc` |
| **Album** | Thriller | Lowercase + underscores | `thriller.mp4` |
| **Album (Deluxe)** | Starboy (Deluxe Edition) | Strip parentheticals | `starboy.mp4` |
| **Single** | Flowers - Single | Strip suffix or keep raw | `flowers.mp4` or `flowers_single.mp4` |
| **YouTube Album Playlist ID** | `OLAK5uy_l1U...` | Exact `OLAK5uy_...` ID, case-preserved (not user playlists) | `OLAK5uy_l1U....mp4` |

---

## File Examples

### Example 1: Album Artwork by Artist and Title
**File path:** `albums/artists/daft_punk/random_access_memories.mp4`
*1:1, 60 fps, 10–30s looping animated album cover for Daft Punk's Random Access Memories.*

### Example 2: Single Artwork by YouTube Album Playlist ID
**File path:** `albums/artists/miley_cyrus/OLAK5uy_mZ34jIe0LwR0m1_abc.mp4`
*Exact animated artwork matched directly to Miley Cyrus's "Flowers" release ID.*

---

## Optimizing Your Video (FFmpeg)

Before submitting a pull request, use [FFmpeg](https://ffmpeg.org/) to crop/scale to `1:1`, convert to `60 fps`, strip audio, and enable instant streaming:

**`1080×1080` at 60 fps:**
```bash
ffmpeg -i input.mp4 -an -vf "scale=1080:1080:force_original_aspect_ratio=increase,crop=1080:1080" -r 60 -c:v libx264 -pix_fmt yuv420p -profile:v high -level 4.2 -crf 26 -movflags +faststart output.mp4
```

**`720×720` at 60 fps (smaller file size, recommended if over 15 MB):**
```bash
ffmpeg -i input.mp4 -an -vf "scale=720:720:force_original_aspect_ratio=increase,crop=720:720" -r 60 -c:v libx264 -pix_fmt yuv420p -profile:v high -level 4.0 -crf 26 -movflags +faststart output.mp4
```

*Tips:*
* Add `-t 30` before `output.mp4` if you need to trim a longer clip down to 30 seconds.
* Increase `-crf` (e.g., `28`–`30`) if you want a smaller file size without dropping resolution.

---

## Contribution Guidelines

1. **Format & Specs:** Files must be `1:1`, `60 fps`, `10–30s` H.264 `.mp4` videos with **no audio track** and `faststart` enabled.
2. **Seamless Loops:** Clips are looped continuously by AvidTune—avoid hard jarring cuts, black frames, or fade-outs at the start/end.
3. **File Size:** Aim for **≤ 15 MB** (25 MB hard limit). GitHub warns on files over 50 MB and rejects files over 100 MB, and oversized videos slow down mobile playback.
4. **Accuracy:** Prefer `playlistId.mp4` (the album's `OLAK5uy_...` ID, not user playlists) to avoid collisions between identically named releases. Always preserve exact ID casing.
5. **Clean Visuals & Rights:** No watermarks, UI overlays, text spam, or explicit/NSFW visuals. Only upload official animated album art, approved loops, or original visualizers you have permission to share.