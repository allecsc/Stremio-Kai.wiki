> [!NOTE]
> How Stremio Kai Works (Technical Deep Dive)

Curious how Stremio Kai achieves all this?  
The section below breaks down the internal systems, automation scripts, and playback logic that power the experience.

## I: Intelligent Automation Suite

This is where Stremio Kai truly shines. A suite of custom-built scripts work silently in the background to automate the tedious parts of media playback, letting you focus on watching.

### 🔔 Skip Intro w/ Notification

Binge-watch like a pro. This script provides a configurable, Netflix-style system for skipping intros, outros, and previews, with a multi-layered detection system that uses chapter titles, positions, and even silence to know when to offer a skip.  

<details>
<summary><strong>Find out more</strong></summary>

  > *An automated system for skipping intros, outros, and previews.*

#### 😤 The Problem This Solves

During a binge-watching session, the flow between episodes is constantly interrupted by opening credits, ending credits, and previews. This forces you to manually skip forward, which is tedious, imprecise, and breaks immersion.

#### ✨ The Solution

This script elevates your viewing experience by intelligently identifying skippable content and presenting a clean, non-intrusive toast notification, just like on major streaming services. It uses a sophisticated, multi-layered detection system to handle files with or without chapters, ensuring you can seamlessly move between episodes with a single keypress.

#### 🤔 How It Works: A Multi-Layered Approach

The script analyzes each file using a hierarchy of detection methods to ensure the highest possible accuracy.

1.  **Chapter-Based Detection (Primary Method)**
    This is the most accurate mode, used on files with embedded chapters. The script analyzes the chapter list to find skippable segments.
      * **High Confidence:** If a chapter has a descriptive title matching known patterns (e.g., "Intro," "Ending," "Outro"), it's considered a high-confidence match.
      * **Medium Confidence:** If a chapter is untitled (e.g., "Chapter 1") but is in a common position for an intro, it's considered a medium-confidence match.

2.  **Intelligent Fallback (For Chapter-less Files)**
    If a video file has no chapters, the script switches to its intelligent fallback mode.
      * **Time-Gated Scanning:** To avoid interrupting actual content, this mode only scans for breaks during the **first and last few minutes** of the file, where intros and outros are expected.
      * **Silence Detection:** Within these time windows, the script actively listens for periods of silence that typically precede or follow a skippable segment.
      * **Contextual Prompts:** Based on *when* the silence is detected, it will generate a contextual notification (e.g., "Skip Intro" or "Skip Outro").

3.  **Proactive Notifications**
    In all cases, the script's default behavior is to proactively display a skip notification, giving you the choice to act. For those who prefer a fully automated experience, an `auto_skip` option can be enabled for high-confidence (titled) chapters.

#### **😯 Real Example (Anime with Chapters):**

Chapters found:  
✅ "Opening"        → Skippable\! Notification appears.  
❌ "Part A"         → Not skippable.  
❌ "Part B"         → Not skippable.  
✅ "Ending"         → Skippable\! Notification appears.  
✅ "Next Preview"   → Skippable\! Notification appears.

### 🚀 Quick Setup

#### File Placement:

```
📁 portable_config/
├── 📁 scripts/
│   └── 📄 smart_skip.lua
└── 📁 script-opts/
    └── 📄 smart_skip.conf
```

#### ⚙️ Configuration

The script's behavior is controlled via `smart_skip.conf`. These settings are read directly from the script's code:

```ini
opening_patterns=OP|Opening|Intro
ending_patterns=ED|Ending|Outro
preview_patterns=Preview|Coming Up

# Auto-skip detected intro/outro chapters
auto_skip=no

# Maximum duration for skippable chapters (seconds)
# Chapters longer than this will never be marked as skippable
max_skip_duration=200

# Set the time limit for untitled Chapter 1 to 4 minutes (240 seconds)
max_intro_chapter_duration=240

# Time window for manual skip (seconds)
# Allow skip when skippable chapter starts within this time
skip_window=3

# Silence detection settings (for files without chapters)
# Maximum noise level in dB to consider as silence
quietness=-30

# Minimum silence duration in seconds to trigger skip
silence_duration=0.5

# Show OSD notification when skippable content is detected
show_notification=yes

# Duration to show notification in seconds
notification_duration=30
```

### 🔧 Troubleshooting

  * **If it's not skipping anything:**
      * Ensure the `.lua` and `.conf` files are in the correct folders. 
      * Check the MPV console (`~` key) for any error messages.
      * The video file may not contain any chapters or silent periods for the script to detect.
  * **If it tries to skip the whole episode:**
      * This is prevented by the `max_skip_duration=200` safety feature in the script, which stops it from ever skipping more than approximately 3 minutes.

#### 🙏 Credits & Origins

This script merges and modernizes concepts from two foundational scripts. Full credit goes to the original authors:

  * [po5/chapterskip](https://github.com/po5/chapterskip)
  * [rui-ddc/skip-intro](https://github.com/rui-ddc/skip-intro)

### **🎉 The Bottom Line**
Go right to your favorite part! This script provides a polished, pop-up notification that gives you precise, one-press control to skip content exactly when you want. It’s a quality-of-life upgrade that makes your player feel less like a tool and more like a premium service.
</details>

<div align="center">
  <img height="450" alt="Skip-Intro" src="https://github.com/user-attachments/assets/c3b65119-dc74-475f-8659-2201a843bff4" />
</div>

### 🖼️ Timestamp & Thumbnails Preview

Instant visual and time-accurate previews while scrubbing through video. Stremio Kai adds hover-based seek bar previews with clear thumbnails ([ThumbFast](https://github.com/po5/thumbfast)) and precise timestamp feedback, making it easy to jump to the exact moment you want without blind seeking.

* Visual thumbnail preview when hovering over the seek bar
* Exact timestamp displayed during hover
* Corrected thumbnail rendering for reliable, consistent previews

<div align="center">

![Image](https://github.com/user-attachments/assets/e56347a2-bd48-4a55-924a-2b252fc23607)

</div>

### ✔️ Smart Subtitle Selector

Ends the nightmare of manually cycling through subtitle tracks. This script intelligently scans and selects the best subtitle track based on your preferences, automatically rejecting "Forced" or "Commentary" tracks.  

<details>
<summary><strong>Find out more</strong></summary>

  > *An intelligent script to automatically select the correct subtitle track.*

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
</details>

### 🧠 Profile Manager

This script is the central nervous system of the entire configuration. It completely eliminates the need for manual profile switching by intelligently analyzing every file you play and applying the perfect profile for the content.  

<details>
<summary><strong>Find out more</strong></summary>

  > *Because your 4K HDR movies shouldn't look like 20-year-old anime (and vice-versa)*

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
</details>
<br>

## II: The Visual Enhancement Suite

This is the heart of the project's visual philosophy. It's a curated collection of advanced shaders and carefully tuned profiles that work together to upscale, sharpen, and denoise content in real-time. Forget blurry, low-resolution anime; this suite ensures every frame is clean, sharp, and perfectly optimized for your display, from vintage 480p classics to modern 1080p releases.

<br>

### 🤩 Visually Stunning Predefined Profiles

| Profile&nbsp;Name | Content&nbsp;Type | Core&nbsp;Function |
| :----: | :----: | :----: |
| **[sdr]** | SDR Movies & TV Shows | The default for all non-anime, non-HDR content. Uses high-quality scaling algorithms and a cinematic audio mix. |
| **[hdr]** | HDR Movies & TV Shows | A minimalist profile designed for cinematic HDR content. It disables anime-specific shaders and enables pure HDR passthrough for a true-to-source experience. |
| **[anime-sdr]** | Standard Definition (SD) & High Definition (HD) Anime | Enables the  full suite of enhancements: SVP motion smoothing, Anime4K upscaling, and the custom anime audio mix. |
| **[anime-hdr]** | High Dynamic Range (HDR) Anime | Builds on the anime profile but adds true HDR passthrough for vibrant colors an brightness on compatible displays. |
| **[anime-old]** | Legacy & Interlaced Anime (480i, 576i) | A special profile for older shows. It enables a high-quality deinterlacer (bwdif) to fix visual combing artifacts before sending it to the SVP engine. |

> *You never need to touch these, but it helps to know how Stremio Kai selects and defines its view. Advanced users can fine-tune the specific settings for each of these profiles directly in the mpv.conf file.*

<br>

### 🪄 Real-time Upscaling with Anime4K _(Optional)_
> _A collection of advanced, real-time shaders designed to upscale, clean, and refine anime for high-resolution displays. **Only applied when anime is detected.**_

Bring your favorite anime into the 4K era with the powerful [Anime4K](https://github.com/bloc97/Anime4K) shader suite pre-installed and expertly configured. 

* **Pre-Tuned Presets:** No need to mess with individual shader files. Several high-quality shader chains have been curated into easy-to-use presets, accessible via simple hotkeys.  
* **Optional Denoise:** A gentle denoise shader (denoise3.glsl) is enabled by default on anime profiles. It's a subjective touch that softens shadows and adds a subtle sense of depth. If you prefer a sharper image, it can be disabled with a single key press (see the cheatsheet below) or permanently through the mpv.conf file.

#### 😤 The Annoying Problem This Fixes

- Much of the anime we love wasn't created for modern 4K screens. When stretched to fit these displays, older or lower-resolution content can look soft, blurry, or washed out. You also see distracting artifacts like color banding in gradients and compression noise (mosquito noise) in dark areas, which pull you out of the experience.

### 🎭 Comparison
> _A quick look at how Anime4K transforms the source frame using one of Stremio Kai’s custom presets._

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3fe98a39-a125-4556-991d-88bdca8d6f69" alt="Original Frame" width="400"/>
  <img src="https://github.com/user-attachments/assets/9bb0875d-6352-4f4b-aee2-8d0e7e0e84da" alt="Eye Candy HQ + Denoise" width="400"/>
</p>
<p align="center">
  <small><i>No Filters vs Anime4K Eye Candy (HQ) + Denoise</i></small>
</p>
<p align="center">
  <strong>🔍 Want to see all presets side-by-side? Check out the <a href="https://imgsli.com/NDE0Mjgx/1/4">interactive comparison slider</a>.</strong>
</p>
<br>

## III: The Smooth Motion Suite _(Optional)_
>  _**Only applied when anime is detected.**_

This system delivers a stable and natural viewing experience through a custom-engineered VapourSynth pipeline. Instead of crudely forcing all content to 60fps, it employs smart frame doubling to enhance motion authentically, transforming 24fps anime into a silky-smooth 48fps and boosting 30fps sources to 60fps. This advanced performance is built on a foundation of rock-solid stability. This custom pipeline has been painstakingly debugged to eliminate memory leaks and crashes, ensuring you can binge-watch an entire series without a single hiccup because high-quality visuals mean nothing if the player is unstable or unresponsive. These utilities ensure the experience is always smooth, stable, and under your control.

<br>

### ⏩ SVP Motion Interpolation Frame Rate Converter

Forget choppy 24fps pans. This build integrates a heavily customized SVP (SmoothVideo Project) setup that provides an intelligent and stable frame interpolation experience. **Designed for anime.** _Should work for other forms of content as well, but results can vary._

<details>
<summary><strong>Find out more</strong></summary>

> *The core script that transforms standard video into a high-framerate, ultra-smooth visual experience.*

#### 😤 The Annoying Problem This Solves

Standard animation and film are shot at 24 frames per second (fps). While cinematic, this can cause noticeable judder and motion blur, especially in high-action scenes or smooth panning shots. The motion isn't as fluid as the eye can perceive, breaking immersion.

#### ✨ The Smart Solution

This script integrates the powerful **SVP (SmoothVideo Project)** engine directly into the player's video pipeline. It uses advanced algorithms to generate new, intermediate frames in real-time, targeting a fluid 48fps.

The result is exceptionally smooth, clear motion that removes distracting judder and allows you to see every detail, even during the most intense sequences.

#### Why 48fps? The "Integer Scaling" Advantage

Pushing video to an arbitrary 60fps from a 24fps source is a common mistake that can introduce motion artifacts. The ideal approach is to use an integer multiple of the original framerate.

By doubling 24fps to exactly 48fps (a 2x multiple), each original frame is given one perfectly timed, computer-generated frame in between. This maintains the original cadence and timing of the source material, resulting in a cleaner, more natural-looking smoothness. It's the technically correct choice for preserving motion integrity.

#### Key Capabilities:

  - **🧠 Intelligent Interpolation:** Converts 24fps video to a pristine 48fps for superior motion clarity.
  - **🎯 Anime-Tuned:** The processing algorithm is specifically optimized for the visual characteristics of animation.
  - **🤖 Smart Fallback Logic:** Automatically detects if a video is already high-framerate (e.g., 60fps) and intelligently bypasses processing to prevent artifacts.
  - **⚡ Performance Optimized:** Tuned to deliver maximum smoothness without overburdening system resources on typical hardware.

### 🚀 Quick Setup

#### Required Dependencies:

  - **VapourSynth R72**: The video processing framework used to apply the SVP filters.

#### File Placement:

```
📁 portable_config/
├── 📁 script-opts/
│   └── 📄 svp.conf          ← For custom settings
└── 📄 svp_main.vpy          ← The core motion engine script
```

### 🎛️ Advanced Configuration (For Power Users)

This script is tuned for a "set it and forget it" experience. However, for those who wish to fine-tune performance, the optional `svp.conf` file can be adjusted. **Do not modify these settings unless you understand their purpose.**

#### 🔧 **Power Settings (`svp.conf`)**

```ini
num_threads = auto      # Recommended. Allows the script to detect your CPU's capabilities.
```

**Translation**: More threads can increase processing speed, but performance gains diminish significantly after 6 threads. The `auto` setting is almost always optimal.

#### 🧠 **Memory Allocation (`svp.conf`)**

```ini
max_cache_size = 2048   # Optimal for systems with 16GB of RAM or more.
```

**Translation**: A larger cache can lead to smoother seeking in video files, but it consumes more system RAM.

#### 🐛 **Debug Mode (`svp.conf`)**

```ini
DEBUG_OVERLAY = false   # Keep this disabled for normal viewing.
```

**Translation**: When enabled, this displays a real-time overlay with processing statistics. It is only useful for troubleshooting performance issues.

### ⚠️ A Note on Performance

#### Heavy Resource Consumption

Be advised: real-time frame interpolation is one of the most demanding tasks you can ask of a CPU. While this script is highly optimized, it is still resource-intensive.

  - **Laptops**: It is normal for your cooling fans to spin up significantly. This indicates the script is working as intended.
  - **Temperatures**: Expect your CPU temperatures to rise. Ensure your system has adequate cooling.

#### "Worst-Case" Benchmark

This configuration was successfully tested on a modest laptop (i5-9300H CPU, GTX 1650 GPU, 16GB RAM) outputting to a 4K HDR display. This is a demanding scenario, and the script performed well. On standard 1080p displays, performance is excellent.

### 🎉 The Bottom Line
Drop these files in MPV, watch anime, enjoy buttery smooth animation that'll make you question why you ever watched anime any other way.
</details>

### 🧹 SVP Cleanup Utility

The perfect companion for binge-watching. This tiny, zero-configuration script prevents hangs and crashes between episodes by ensuring SVP is completely shut down and cleaned up before the next file loads.

<details>
<summary><strong>Find out more</strong></summary>

  > *Because playlists shouldn't crash between episodes.*

#### 😤 The Annoying Problem This Fixes

You're binge-watching a series. An episode finishes, the screen goes black, and the next file is supposed to load. Instead... nothing. MPV hangs, becomes unresponsive, or flat-out crashes. You have to kill the process and restart, completely breaking your flow.

This often happens because SVP doesn't shut down cleanly, leaving leftover processes that interfere with loading the next video.

#### ✨ The Smart Solution

This is a tiny, zero-configuration "cleanup crew" script. Its only job is to run between files and make sure SVP has been completely torn down before the next video loads.

It's a fire-and-forget utility that dramatically improves the stability of watching sequential files (like in a playlist) with SVP active.

### 🚀 Quick Setup

#### Drop The File:
```

📁 portable_config/
└── 📁 scripts/
    └── 📄 svp_cleanup.lua        ← The Janitor

```
That's it. There is no configuration. It just works.

#### 🤔 How It Actually Works

The script is brutally simple and effective:

1.  **Detects End-of-File**: It patiently waits for a video to finish playing.
2.  **Checks for SVP**: The moment the file ends, it checks if an SVP or VapourSynth filter was active.
3.  **Takes Out the Trash**: If SVP was running, the script forcibly clears the entire video filter chain.
4.  **Waits a Beat**: It imposes a 1-second delay, giving all the SVP processes enough time to fully terminate before mpv proceeds to load the next file.

This ensures that every new video starts with a perfectly clean slate, eliminating a major cause of instability.

### 🎉 The Bottom Line
If you ever watch multiple videos in a row with SVP enabled, drop this script into your folder. It's a tiny insurance policy against hangs and crashes.
</details>

### ⚡ Instant Seeker - Reactive Filter Bypass

Heavy filters like SVP can cause debilitating lag when seeking. This script acts like a performance clutch, instantly and temporarily disengaging the filter chain the moment you seek, allowing for instantaneous rewinds and fast-forwards.  

<details>
<summary><strong>Find out more</strong></summary>

  > *Because seeking shouldn't require a coffee break.*

#### 😤 The Annoying Problem This Fixes

You're watching a buttery-smooth, 60fps interpolated video thanks to SVP and other heavy filters. You miss a line of dialogue and tap the left arrow key to jump back 5 seconds.

**...and the video freezes.**

The audio skips back instantly, but the video stutters and hangs for what feels like an eternity as the CPU screams, trying to re-process everything. That "quick rewind" just shattered your immersion. Seeking is supposed to be instant, not a punishment for using high-quality filters.

#### ✨ The Smart Solution

This script is like a performance clutch for your video player. It's smart enough to know that seeking doesn't require complex video processing. The moment you seek, it temporarily disengages the heavy filters, letting you zip around the timeline instantly. Once you stop seeking, it seamlessly re-engages them.

The result? You get instant, lag-free seeking *and* the full quality of your video filters during normal playback. It’s the best of both worlds.

#### Why It's Better Than Other Scripts:
- **🧠 Reactive, Not Dumb**: It doesn't just turn filters off and on. It validates its own actions against yours, so it never fights you if you manually toggle SVP.
- **💪 Rock Solid**: Handles rapid-fire seeks (like holding down the arrow key) and seeking while paused without breaking a sweat.
- **🎯 Surgical Precision**: It only targets the heavy filters you specify (like SVP) and leaves everything else alone.

### 🚀 Quick Setup

#### Drop These Files:
```

📁 portable_config/
├── 📁 scripts/
│   └── 📄 reactive_vf_bypass.lua    ← The Clutch
└── 📁 script-opts/
    └── 📄 vf_bypass.conf            ← The Target List

```

#### ⚙️ Configuration Magic

Edit `vf_bypass.conf` to tell the script which filters are "heavy" enough to be disabled during seeks.

```ini
# Keywords that identify your heavy filters (comma-separated)
# If a video filter contains any of these words, the script will manage it.
svp_keywords=SVP,vapoursynth
```

Most users will never need to change this. The default `SVP,vapoursynth` covers 99% of motion interpolation setups.

*Note: The 1.5-second restore delay is hardcoded in the script for maximum stability and to prevent race conditions. It's the sweet spot between responsiveness and reliability.*

#### 🤔 How It Actually Works (The Clutch Analogy)

Think of playing a video with SVP like driving a car in first gear—lots of power, but not nimble.

1.  **Pressure Detected**: The moment you press a seek key, the script detects it.
2.  **Clutch In**: It instantly disengages the heavy video filters. The player is now in "neutral"—lightweight and incredibly responsive.
3.  **Shift Gears**: You can now seek backwards and forwards instantly, with zero lag or stuttering. If you keep seeking, the "clutch" stays in.
4.  **Clutch Out**: A moment after your *last* seek, the script smoothly re-engages the exact same filter chain. You're back in gear, enjoying buttery-smooth playback as if nothing happened.

The entire process is so fast, it's almost imperceptible. All you notice is that seeking finally works the way it's supposed to.

### 🔧 Troubleshooting

#### 😵‍💫 **"It's not doing anything\!"**

  - Make sure your active video filter actually contains one of the keywords from `vf_bypass.conf` (e.g., "SVP"). If it doesn't, the script will correctly ignore it.
  - Check the mpv console (`~` key) for logs. The script is very talkative and will tell you if it's loading and what it's doing.

#### 😡 **"The filters aren't coming back\!"**

  - This is extremely unlikely due to the script's validation logic. However, if it happens, it means another script or manual command is interfering. The logs will reveal the culprit. The script is designed to be defensive and will reset itself if it detects external changes.

### 🎉 The Bottom Line
This is a fire-and-forget script that fixes one of the most significant performance bottlenecks when using heavy video filters. Install it and enjoy a snappy, responsive player without sacrificing visual quality.
</details>
</br>

### ▶️ See it in Action

> _A short clip that showcases SVP’s frame interpolation in a fast-paced anime fight. See how motion transforms from choppy to fluid—especially during camera pans and impact frames._
> **Click the thumbnail below to watch the full demo.**

<br>

<p align="center">
<a href="https://streamable.com/ck3853">
<img src="https://github.com/user-attachments/assets/71e2dd57-a2a6-40e3-8353-c9cd569508d8" alt="Watch the demo video">
</a>
</p>
