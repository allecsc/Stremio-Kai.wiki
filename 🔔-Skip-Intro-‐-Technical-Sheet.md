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