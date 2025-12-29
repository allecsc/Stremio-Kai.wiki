> [!NOTE]
> How Stremio Kai Works (Technical Deep Dive)

Curious how Stremio Kai achieves all this?  
The section below breaks down the internal systems, automation scripts, and playback logic that power the experience.

## I: Intelligent Automation Suite

This is where Stremio Kai truly shines. A suite of custom-built scripts work silently in the background to automate the tedious parts of media playback, letting you focus on watching.


<br>

### 🧠 Profile Manager ([Find out more](https://github.com/allecsc/Stremio-Kai/wiki/%F0%9F%A7%A0-Profile-Manager-%E2%80%90-Technical-Sheet))
  > *Because your 4K HDR movies shouldn't look like 20-year-old anime (and vice-versa)*

This script is the central nervous system of the entire configuration. It completely eliminates the need for manual profile switching by intelligently analyzing every file you play and applying the perfect profile for the content.  


<br>

### ✔️ Smart Subtitle Selector ([Find out more](https://github.com/allecsc/Stremio-Kai/wiki/%E2%9C%94%EF%B8%8F-Smart-Subtitle-Selector-%E2%80%90-Technical-Sheet))
> *An intelligent script to automatically select the correct subtitle track.*

Ends the nightmare of manually cycling through subtitle tracks. This script intelligently scans and selects the best subtitle track based on your preferences, automatically rejecting "Forced" or "Commentary" tracks.  

<br>

### 🖼️ Timestamp & Thumbnails Preview

Instant visual and time-accurate previews while scrubbing through video. Stremio Kai adds hover-based seek bar previews with clear thumbnails ([ThumbFast](https://github.com/po5/thumbfast)) and precise timestamp feedback, making it easy to jump to the exact moment you want without blind seeking.

* Visual thumbnail preview when hovering over the seek bar
* Exact timestamp displayed during hover
* Corrected thumbnail rendering for reliable, consistent previews

<div align="center">

![Image](https://github.com/user-attachments/assets/e56347a2-bd48-4a55-924a-2b252fc23607)

</div>

<br>

### 🔔 Skip Intro w/ Notification ([Find out more](https://github.com/allecsc/Stremio-Kai/wiki/%F0%9F%94%94-Skip-Intro-%E2%80%90-Technical-Sheet))
> *An automated system for skipping intros, outros, and previews.*

Binge-watch like a pro. This script provides a configurable, Netflix-style system for skipping intros, outros, and previews, with a multi-layered detection system that uses chapter titles, positions, and even silence to know when to offer a skip.

<div align="center">
  <img height="450" alt="Skip-Intro" src="https://github.com/user-attachments/assets/c3b65119-dc74-475f-8659-2201a843bff4" />
</div>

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
> _A collection of advanced, real-time shaders designed to upscale, clean, and refine anime for high-resolution displays._

Bring your favorite anime into the 4K era with the powerful [Anime4K](https://github.com/bloc97/Anime4K) shader suite pre-installed and expertly configured. 

* **Pre-Tuned Presets:** No need to mess with individual shader files. Several high-quality shader chains have been curated into easy-to-use presets, accessible via simple hotkeys.  
* **Optional Denoise:** A gentle denoise shader (denoise3.glsl) is enabled by default on anime profiles. It's a subjective touch that softens shadows and adds a subtle sense of depth. If you prefer a sharper image, it can be disabled with a single key press (see the cheatsheet below) or permanently through the mpv.conf file.

> [!NOTE]
> **Only applied when anime is detected.**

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
> [!NOTE]
> **Only applied when anime is detected.**

This system delivers a stable and natural viewing experience through a custom-engineered VapourSynth pipeline. Instead of crudely forcing all content to 60fps, it employs smart frame doubling to enhance motion authentically, transforming 24fps anime into a silky-smooth 48fps and boosting 30fps sources to 60fps. This advanced performance is built on a foundation of rock-solid stability. This custom pipeline has been painstakingly debugged to eliminate memory leaks and crashes, ensuring you can binge-watch an entire series without a single hiccup because high-quality visuals mean nothing if the player is unstable or unresponsive. These utilities ensure the experience is always smooth, stable, and under your control.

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
