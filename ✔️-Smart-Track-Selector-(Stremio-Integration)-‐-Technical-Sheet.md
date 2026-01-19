> This script is a core component of the Stremio Kai ecosystem. It is designed to work in tandem with `mpv-settings.js` and `mpv-bridge.js` for a seamless, UI-driven experience.

---

## 🌟 Overview

The **Smart Track Selector** ends the frustration of manually cycling through audio and subtitle tracks on every new video. It replaces the default "dumb" selection logic of media players with a sophisticated, priority-based scoring engine.

Whether you're watching Anime with original Japanese audio, foreign films that require forced subtitles for native-language viewers, or avoiding "Signs & Songs" tracks—this script handles it all automatically.

## ✨ Key Features

### 1. 🛡️ Intelligent Rejection

Automatically filters out unwanted tracks based on configurable keywords and languages.

- **Audio Examples**: Filter out "Commentary", "Description", or "Visually Impaired" tracks.
- **Subtitle Examples**: Block "Signs", "Songs", "Karaoke", or "OP/ED" tracks that only translate on-screen text.

### 2. ⚡ Native Forced Override (The "Killer Feature")

Solves the "Forced Subtitle" paradox.

- **The Problem**: You usually want to block "Forced" tracks to avoid seeing duplicates or "Signs" when watching foreign movies with full subs. However, when watching a movie in your **native language**, you _need_ those same forced tracks for scenes where characters speak a foreign language.
- **The Solution**: If you are listening to audio in your preferred language, the script **automatically overrides** all rejection rules to select the matching "Forced" subtitle track.
- **Result**: Perfect "forced" subs for native movies, and clean "full" subs for foreign movies. Zero manual switching.

### 3. 🎯 Video Language Matching

Prioritizes audio tracks that match the video file's original metadata. Even if your global default is "English", if you play a file tagged with "Japanese" video, the script will automatically select the "Japanese" audio track first.

### 4. 🔗 Dynamic UI Integration

Settings are no longer buried in text files. Configure everything directly inside the **Stremio settings page** under the "Player" section. Changes are applied **instantly** to the currently playing video via the Webmods Bridge.

---

## 🧠 How It Works (The Scoring Engine)

The script assigns a numerical "Score" to every available track. The track with the **lowest score** (best match) is selected.

### Subtitle Scoring Hierarchy

1.  **Forced Override**: Instant priority if listening to native audio.
2.  **Language Priority**: Matches against your Stremio profile's preferred languages.
3.  **Keyword Priority**: Boosts tracks with specific keywords (e.g., "Full Dialogue", "Retail") over generic ones.
4.  **Rejection**: Immediate disqualification if keywords match (e.g., "Signs").
5.  **Tiebreaker**: File order (original track order).

### Audio Scoring Hierarchy

1.  **Original Match**: Top priority if the audio language matches the video metadata.
2.  **Language Priority**: Matches your preferred language list.
3.  **Rejection**: Disqualifies unwanted languages or titles (e.g., "Commentary").

---

## ⚙️ Configuration (UI-First)

**Location**: `Stremio Settings` ➔ `Player` ➔ `Audio / Subtitles`

| Option                               | Description                                                           |
| :----------------------------------- | :-------------------------------------------------------------------- |
| **Match Audio to Video Language**    | Prioritizes original audio tracks matching the video's language tag.  |
| **Use Forced Subs for Native Audio** | Ensures forced subs are shown for your native language content.       |
| **Audio Reject Keywords**            | Multi-select list to block common audio types (Commentary, etc.).     |
| **Subtitle Reject Keywords**         | Multi-select list to block "Signs", "Songs", "Karaoke", "OP/ED", etc. |
| **Rejected Languages**               | Define specific languages to ignore for Audio or Subtitles.           |

---

## 🌏 International Support & Case Sensitivity

### ASCII vs. Non-ASCII

The script is fully compatible with any language (Cyrillic, Japanese, etc.), but follows specific matching rules:

| Type                           | Logic               | Example                                 |
| :----------------------------- | :------------------ | :-------------------------------------- |
| **ASCII** (A-Z)                | ✅ Case-Insensitive | `sign` matches "Sign", "SIGNS", "signs" |
| **Non-ASCII** (Cyrillic, etc.) | ❌ Case-Sensitive   | `надписи` does **NOT** match "Надписи"  |

> [!TIP]
> When adding non-ASCII keywords (like Russian or Japanese), include both lowercase and capitalized versions in the rejection list (e.g., `надписи,Надписи`) to ensure full coverage.

---

## 🏗️ Technical Architecture

```mermaid
graph LR
    UI[Stremio UI / Settings] -->|Save| LS[(localStorage)]
    Bridge[mpv-bridge.js] -->|Poll/Event| LS
    Bridge -->|JSON Payload| Lua[smart_track_selector.lua]
    Lua -->|Set Properties| MPV[mpv Player]
```

- **Defense Mechanism**: Once the script makes a selection, it "defends" the `sid` and `aid` properties for **5 seconds**. This prevents mpv or other conflicting scripts from overriding the selection during the initial file-load phase.
- **Payload expander**: The bridge automatically expands short language codes (e.g. `eng`) into full searchable strings (e.g. `eng,en,english`) before sending them to the Lua script.

---

## 🔧 Troubleshooting

1.  **Selection not updating?**: Verify that the settings are correctly saved in Stremio's UI.
2.  **Wrong track selected?**: Check the `Subtitle Reject Keywords`. If a track you want is being rejected, it likely contains one of those words in its title.
3.  **Developer Logs**:
    - Open the mpv console (press `` ` ``) to see live scoring logs if `debug_logging` is enabled.
    - Check `LOGS.log` in the `webmods` folder for bridge-related communication issues.

---

## 🎉 Performance

The script uses O(1) cached lookup logic and optimized track list fetching to ensure zero performance impact, even on low-end systems or with files containing hundreds of tracks.

## 🎉 The Bottom Line

Configure once to your taste, then never think about track selection again. The script quietly does the right thing while you focus on actually watching your content.