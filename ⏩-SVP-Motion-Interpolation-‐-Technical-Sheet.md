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