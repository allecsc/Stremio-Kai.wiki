#### 😤 The Problem This Solves

When playing media with multiple subtitle tracks, MPV's default behavior often selects an undesirable track, such as "Signs & Songs" or "Forced," leading to a frustrating user experience. The user must then manually cycle through all available tracks on every single file to find the main dialogue track.

#### ✨ The Solution

This script replaces MPV's default logic with an intelligent, priority-based system. It analyzes the titles of all available subtitle tracks and automatically selects the one that best matches the user's configured preferences, ignoring commentary or utility tracks.

This provides a "set it and forget it" solution that ensures the correct dialogue track is selected automatically, every time.

#### 🤔 How It Works:

The script ranks subtitle tracks based on a tiered priority system:

1.  **Priority Tier:** First, it searches for tracks containing keywords that indicate a primary dialogue track (e.g., "dialogue," "full").
2.  **Normal Tier:** If no priority tracks are found, it falls back to any standard subtitle track that isn't explicitly rejected.
3.  **Rejected Tier:** It actively ignores any track containing keywords that mark it as a utility track (e.g., "signs," "songs," "commentary").

#### 😯 Real Example:
```
Available tracks:
❌ English [Forced] 
❌ English [Signs/Songs]
✅ English [Full Dialogue] ← This one gets picked!
❌ Commentary Track
```

### 🚀 Quick Setup

#### 1\. File Placement

```
📁 portable_config/
├── 📁 scripts/
│   └── 📄 smart_subs.lua
└── 📁 script-opts/
    └── 📄 smart_subs.conf
```

#### 2\. MPV Configuration

For the script to take control, you must disable MPV's default subtitle selection logic. In your `mpv.conf` file, comment out or delete the following line:

```ini
# sid=auto
```

#### ⚙️ Configuration

The script's behavior is controlled via `smart_subs.conf`.

```ini
# Languages to select, in order of preference.
preferred_langs = en,eng

# Keywords that identify a high-priority dialogue track.
priority_keywords = dialogue,full,complete

# Keywords that identify tracks to be ignored.
reject_keywords = signs,songs,commentary
```

#### Example Configurations:

  * **For Multi-Language Users:** `preferred_langs = en,eng,jp,jpn`
  * **For Anime Fans:** `reject_keywords = signs,songs,commentary,forced,karaoke`
  * **For Movie Fans (with accessibility):** `priority_keywords = dialogue,full,complete,sdh`

### 🔧 Troubleshooting

  * **If the script isn't working:**
    1.  Ensure the `.lua` and `.conf` files are in the correct folders.
    2.  Confirm that `sid=auto` has been removed from `mpv.conf`.
  * **If the wrong track is selected:**
    1.  Check the track titles in your media file.
    2.  Add any unwanted keywords (e.g., "Forced") to `reject_keywords`.
    3.  Add any desired keywords to `priority_keywords`.
  * **To see the script's decision-making process:**
    1.  Enable the MPV console (press `~`). The script will log its actions, such as `Subtitle Selector: Found a PRIORITY track. Activating subtitle track #2`.

### 🎉 The Bottom Line
Install once, configure to your taste, then never think about subtitles again. The script just quietly does the right thing while you focus on actually watching your content.