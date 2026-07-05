# OS DistroKid Extension — Logic & Schema Reference

> **Author:** Sérgio Peixoto · [kharivox.com](https://kharivox.com)  
> **Part of:** [Kharivox](https://open.spotify.com/artist/2w6ZNxYHO4Km3HQI9HL4CV) autonomous AI music production pipeline  
> **Extension version:** v1.1 · Schema: `distrokid_upload_metadata_v1`

---

## What This Is

This repository documents the **logic architecture and JSON schema** behind the OS DistroKid Chrome Extension — a custom browser extension that automates the [DistroKid](https://distrokid.com) album upload form programmatically.

The extension reads a structured JSON payload + a folder of WAV masters and fills every upload field automatically — zero manual entry for metadata.

This is not the full extension source (which contains proprietary DOM automation against DistroKid's internal selectors), but the **public interface layer**: the schema that drives it, example payloads, and the architectural documentation.

---

## How It Works

The extension runs in **6 sequential steps** on `distrokid.com/new`:

| Step | Action | What it does |
|---|---|---|
| `1` | **Album Info** | Sets track count, artist, date, label, genre, album title — **renders track rows in DOM** |
| `2` | **Track Fields** | Fills title, version, explicit flag, instrumental flag, price per track |
| `3` | **Songwriters** | Fills songwriter name and role for every track |
| `4` | **Attach WAVs** | Matches `wav_filename` from payload to loaded WAV files by exact lowercase filename |
| `5` | **AI Disclosure** | Clicks Yes, checks Music + All Audio boxes, applies to all songs |
| `6` | **Apple Credits** | Fills performer role/name + producer role/name in the Apple Music section |

> ⚠️ **Critical:** Step 1 (Album Info) MUST run before Step 4 (Attach WAVs). Album Info sets the track count, which causes DistroKid to render the `#js-track-upload-{n}` DOM slots. Without those slots, WAV files cannot be attached.

---

## Mandatory Operation Order

```
1. Open distrokid.com/new
2. Load JSON payload file  → input-payload
3. Load WAV folder         → indexes files by lowercase filename
4. [Button] Album Info     ← renders track rows in the DOM
5. [Button] Track Fields
6. [Button] Songwriters
7. [Button] Attach WAVs   ← slots now exist, files attach correctly
8. [Button] AI Disclosure
9. [Button] Apple Credits
10. MANUAL: Upload cover art (3000×3000 PNG)
11. MANUAL: Final review before submit
```

---

## JSON Schema — `distrokid_upload_metadata_v1`

See [`schema_v1.json`](./schema_v1.json) for the full annotated JSON Schema (Draft-07).

### Required Fields

The extension validates the payload on load. If any required field is missing, all step buttons are disabled.

| Field | Type | Notes |
|---|---|---|
| `schema_version` | `string` | Must equal exactly `"distrokid_upload_metadata_v1"` |
| `artist.name` | `string` | Artist display name |
| `release.title` | `string` | Album title |
| `tracks[]` | `array` | At least 1 track required |
| `tracks[].track_number` | `integer` | 1-based. Controls DistroKid row order |
| `tracks[].title` | `string` | Clean title only — **no numeric prefix** (DSP rule) |
| `tracks[].wav_filename` | `string` | Exact lowercase filename on disk (e.g. `01-black-signal.wav`) |

### Track Title Law
Track `title` must be the **clean title only**. DistroKid validation rejects titles like `"01 Track Name"`. Track ordering is controlled by the `track_number` integer field.

### WAV Filename Matching
The extension matches `wav_filename` from the payload to disk files by **exact lowercase string comparison**. The value in the payload must equal the actual filename in the loaded WAV folder exactly.

---

## Example Payload

See [`examples/example_payload.json`](./examples/example_payload.json) for a complete, filled example payload.

Minimal valid structure:

```json
{
  "schema_version": "distrokid_upload_metadata_v1",
  "artist": {
    "name": "Kharivox"
  },
  "release": {
    "title": "Black Signal",
    "release_date": "2026-07-02",
    "record_label": "Kharivox",
    "language": "English",
    "primary_genre": "Electronic",
    "primary_subgenre": "Techno"
  },
  "defaults": {
    "songwriter": {
      "name": "Sergio Alexandre Teves Peixoto",
      "name_parts": { "first": "Sergio", "middle": "Alexandre Teves", "last": "Peixoto" },
      "role": "Music and lyrics"
    },
    "apple_music": {
      "performer": { "role": "Singing & vocals", "name": "Kharivox" },
      "producer":  { "role": "Producer", "name": "Sergio Alexandre Teves Peixoto" }
    },
    "ai": {
      "enabled": true,
      "check_music": true,
      "check_all_audio": true
    }
  },
  "tracks": [
    {
      "track_number": 1,
      "title": "Black Signal",
      "wav_filename": "01-black-signal.wav",
      "explicit": false,
      "instrumental": false
    }
  ]
}
```

---

## Pipeline Context

This extension is one component in the **Kharivox fully automated AI music pipeline**:

```
[Prompt Engineering] → [Suno AI Generation] → [432Hz DSP Mastering] → [Generative Cover Art] → [THIS EXTENSION → DistroKid] → [Global DSPs]
```

Full pipeline documentation: [kharivox.com](https://kharivox.com)

---

## Author

**Sérgio Peixoto** — AI Systems Architect & Multimedia Producer  
📧 sergioatpeixoto@gmail.com · 🌐 [kharivox.com](https://kharivox.com) · 🐙 [github.com/sergioatp](https://github.com/sergioatp)
