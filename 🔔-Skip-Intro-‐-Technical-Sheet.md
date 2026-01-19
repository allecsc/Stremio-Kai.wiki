#### 😤 The Problem This Solves

During a binge-watching session, the flow between episodes is constantly interrupted by opening credits, ending credits, and previews. This forces you to manually skip forward, which is tedious, imprecise, and breaks immersion.

#### ✨ The Solution

This script elevates your viewing experience by intelligently identifying skippable content and presenting a clean, non-intrusive toast notification, just like on major streaming services. It uses a sophisticated, multi-layered detection system to handle files with or without chapters, ensuring you can seamlessly move between episodes with a single keypress.

#### 🤔 How It Works: A Multi-Layered Approach

The script analyzes each file using a hierarchy of detection methods to ensure the highest possible accuracy.

1.  **Chapter-Based Detection (Primary Method)**
    This is the most accurate mode, used on files with embedded chapters. The script analyzes the chapter list to find skippable segments.
    - **Pattern Matching:** If a chapter title matches known patterns (e.g., "Intro," "Opening," "Ending," "Outro", "Preview"), it is instantly marked as skippable with **High Confidence**.
    - **Smart Intro Selection (The "Prologue" Fix):** For untitled chapters, the script uses a sophisticated heuristic. It scans the first 20% of the file for "Intro Candidates" (30s–130s). Instead of naively picking the first one (which often flags short prologues incorrectly), it scores them against the industry-standard 90s duration and selects the **best candidate**. In tie-breaking scenarios (e.g., Prologue and Intro are both equal length), it intelligently favors the later chapter, matching standard TV structure.

2.  **Intelligent Fallback (Hybrid Mode)**
    If a video file has no chapters, or chapters are too vague (e.g., single massive chapters), the script switches to **Hybrid Mode**.
    - **Filter-Based Listeners:** The script initializes FFmpeg `blackdetect` and `silencedetect` filters to "listen" for visual black scenes or audio silence.
    - **Single Source of Truth:** Crucially, this system consults the pre-computed chapter evaluation before triggering. It will NOT trigger random mid-movie notifications. A black screen is only flagged as a "Skip Intro" event if it aligns with a verified Intro/Outro zone, preventing false positives.

3.  **Proactive Notifications**
    In all cases, the script's default behavior is to proactively display a skip notification (toast), giving you the choice to act. For those who prefer a fully automated experience, an `auto_skip` option can be enabled for high-confidence (titled) chapters.

#### **😯 Real Example (Anime with Chapters):**

Chapters found:<br>
✅ "Opening" → Skippable! Notification appears. <br>
❌ "Prologue" (60s) → Ignored (Smart Selection picked the true Intro).<br>
❌ "Part A" → Not skippable.<br>
✅ "Ending" → Skippable! Notification appears.<br>
✅ "Next Preview" → Skippable! Notification appears.<br>

### 🚀 Quick Setup

#### File Placement:

```
📁 portable_config/
└── 📁 scripts/
    └── 📁 notify_skip/
        ├── 📄 main.lua (Core Logic)
        ├── 📁 modules/
        │   ├── 📄 chapter-detection.lua
        │   ├── 📄 filter-engine.lua
        │   └── ... (other modules)
        └── 📁 docs/
            └── 📄 notify_skip_README.md
```

### ⚙️ Configuration & UI Integration

You don't need to edit text files anymore! This script is fully integrated into the Stremio UI via the `mpv-settings.js` webmod.

#### **Accessing Settings:**

1.  Open Stremio Settings.
2.  Navigate to the **Player** section.
3.  Scroll down to the **Advanced** category.

#### **Available Toggles:**

- **Auto Skip Intro/Outro**:
  - _Default: Off_.
  - If enabled, the script will automatically skip "High Confidence" (titled) intros without asking. Untitled/Heuristic matches will still show a prompt to avoid accidental skips.
- **Show Skip Notifications**:
  - _Default: On_.
  - Controls whether the visual "Skip Intro" toast appears.

#### **Advanced Config (`config.lua`):**

For power users, detailed behavior is controlled via `notify_skip/modules/config.lua`.

```lua
M.opts = {
    -- Patterns to match in chapter titles
    skip_categories = "opening;ending;preview;recap;logo",

    -- Heuristic Tuning
    intro_length_check = 200,   -- Max length for a chapter to be considered content
    common_intro_length = 110,  -- Ideal max length for an intro
    file_start_threshold = 5,   -- (Deprecated/Legacy) Old guard for start detections

    -- FFmpeg Filter Arguments (Hybrid Mode)
    blackdetect_args = "d=0.3:pix_th=0.01:pic_th=0.98",
    silencedetect_args = "n=-45dB:d=0.4",
}
```

### 🔧 Troubleshooting

- **"Skip Intro" appears in the middle of the episode:**
  - This has been patched with the **Single Source of Truth** update. Ensure you are running the latest version of `filter-engine.lua`. The script now checks if the current chapter was actually evaluated as an Intro candidate before allowing the filter to trigger.

- **Notifications don't appear for Untitled Chapters:**
  - The chapter might be too long (>130s) or too short (<30s).
  - The "Smart Selection" might have determined another chapter was a better candidate.

- **SVP / Hardware Decoding Issues:**
  - If you use SVP (Smooth Video Project) or `d3d11va` hardware decoding, FFmpeg filters can sometimes fail to initialize. This script includes a **2.5s Initialization Delay** and forces `format=yuv420p` to ensure maximum compatibility with complex video chains.

### **🎉 The Bottom Line**

Go right to your favorite part! This script provides a polished, pop-up notification that gives you precise, one-press control to skip content exactly when you want. It’s a quality-of-life upgrade that makes your player feel less like a tool and more like a premium service.