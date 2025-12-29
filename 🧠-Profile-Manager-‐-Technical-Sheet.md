#### 😤 The Annoying Problem This Fixes

You've spent hours crafting the perfect mpv profiles: one for crisp, vibrant anime; another for cinematic, tone-mapped HDR movies; and a third with deinterlacing for that old show you downloaded.

But every time you open a file, you have to manually switch between them. Or worse, you try to build a complex `profile-cond` system that constantly breaks, gets into fights with itself, and picks the wrong profile half the time because of weird race conditions. It's a fragile, frustrating mess.

#### ✨ The Smart Solution

This script is the central brain your mpv config has been missing. It completely takes over the job of profile selection, analyzing every file on load using an advanced, multi-step process that thinks like a human. It applies the **one, correct profile** for what you're watching. No conditions, no fighting, no mistakes.

It's the set-it-and-forget-it system that finally makes your carefully tuned profiles work automatically, correctly distinguishing between anime, movies, and live-action dramas.

#### 🤔 How It Thinks (The Decision Tree)

This script's sole purpose is to analyze the video file and apply the appropriate profile from the [**Visually Stunning Predefined Profiles**](#-visually-stunning-predefined-profiles) table. It uses a powerful, two-tiered system to identify content with high accuracy and runs a lightning-fast check on every file, asking a series of questions to determine its exact nature and apply the perfect profile:

1. **Tier 1: High-Confidence "Fingerprint" Check**
  * First, it scans for metadata "fingerprints" that are strong indicators of anime. This includes things like:
      * Styled subtitle formats (`.ass`)
      * "Signs & Songs" subtitle tracks
      * Anime-specific chapter names ("Part A", "Part B")
      * Embedded font files
  * If it finds any of these, it confidently applies an anime profile. This method is smart enough to correctly identify anime **movies, specials, and even dubbed anime** that would fool simpler checks.

2. **Tier 2: General Episodic Check (Fallback)**
  * If the "fingerprints" aren't found, the script falls back to a safer, more general check. It asks two questions:
      1.  Does it have an Asian language audio track (Japanese, Chinese, etc.)?
      2.  Is its duration under 40 minutes (like a typical TV episode)?
  * If the answer to both is yes, it applies an anime profile. This reliably catches standard anime episodes while correctly **excluding live-action Asian dramas**, which are longer.

If a file matches neither tier, it receives the standard `sdr` or `hdr` profile.

### 🚀 Quick Setup

#### **1. Drop The File**

```

📁 portable_config/
└── 📁 scripts/
    └── 📄 profile-manager.lua        ← The Brain

```
#### **2. Prepare Your `mpv.conf`**

This script is smart, but it's not a mind reader. It needs profiles to apply. Make sure your `mpv.conf` contains the profiles it will look for:

* `[anime-sdr]`
* `[anime-hdr]`
* `[anime-old]`
* `[hdr]`
* `[sdr]`

#### **3. Clean Your `mpv.conf`**

This is critical. The script is now in charge. **Delete every `profile-cond=...` line** from your `mpv.conf`. If you don't, the old system will fight with the new script and cause chaos.

#### ⚙️ Configuration Magic

This script has no `.conf` file, but it's still easy to configure. A **configuration table** has been placed at the very top of the `profile-manager.lua` file.

You can easily tweak the script's core logic without digging through the code:
* Add a new language for detection.
* Change the 40-minute duration threshold.
* Add new keywords to look for in chapter or subtitle titles.

Of course, the main way to configure is still by editing your profiles in `mpv.conf`. The script simply acts as the intelligent switch for the settings you've already defined.

Want your `[anime]` profile to be brighter? Edit `[anime]` in `mpv.conf`. Want your `[hdr]` profile to use different tone-mapping? Edit `[hdr]`. The script simply acts as the intelligent switch for the settings you've already defined.

#### 🤔 How It Actually Works

When a video starts loading, the script patiently waits in the background.

1.  **🔍 Waits for Clues**: It observes mpv's properties, waiting for **all** the necessary data (`track-list` and `video-params`) to be fully populated. This crushes the race conditions that plague other methods.
2.  **🧠 Runs Once**: As soon as the data is ready, the script runs its decision tree logic exactly one time.
3.  **⚡ Takes Action**: It applies the single best profile (e.g., `apply-profile anime-hdr`) and then goes to sleep until the next file is loaded.

#### 😯 Real Examples

| If the file is...                                       | The script will apply... | Why?                                                     |
| ------------------------------------------------------- | ------------------------ | -------------------------------------------------------- |
| 1080p Anime, Japanese audio, 24 min                     | `[anime-sdr]`            | Tier 2: Asian audio + short duration.                    |
| 2160p K-Drama, Korean audio, 60 min, HDR                | `[hdr]`                  | Tier 2: Fails duration check. Correctly not anime.       |
| 1080p Anime Movie, Japanese audio, 120 min, ASS subs    | `[anime-sdr]`            | Tier 1: Detects `.ass` subtitles, ignores long duration. |
| 720p Dubbed Anime, English audio, 24 min, "Signs" track | `[anime-sdr]`            | Tier 1: Detects "Signs" track, ignores English audio.    |
| 2160p Hollywood Movie, English audio, HDR               | `[hdr]`                  | Fails both tiers. Correctly not anime.                   |

### 🔧 Troubleshooting

#### 🤔 **"It's not working!"**

* Make sure the `profile-manager.lua` file is in the correct `scripts` folder.
* Check that you **deleted all `profile-cond=` lines** from `mpv.conf`. This is the #1 cause of problems.
* Open the mpv console (`~` key) and look for logs prefixed with `[profile-manager]`. They will tell you exactly what the script is doing.

#### 😡 **"It picked the wrong profile!"**

* Look at the log! The script now logs the **exact reason** for its choice.
* Open the mpv console (`~` key) and look for the `[profile-manager]` logs. You will see a line like:
    * `Reason: Tier 1 (ASS Subtitle Format)`
    * `Reason: Tier 2 (Asian Audio + Short Duration)`
    * `Reason: Default (No Anime Detected)`
* This tells you *why* it made its choice, allowing you to see if the file's metadata is the problem or if a tweak to the script's configuration table is needed.

### 🎉 The Bottom Line
Install it, clean your `mpv.conf`, and enjoy a player that is finally smart enough to use your profiles correctly. This is the robust, centralized logic that ends the profile wars for good.