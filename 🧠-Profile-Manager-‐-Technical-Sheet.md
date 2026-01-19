## 😤 The Annoying Problem This Fixes

You've spent hours crafting the perfect mpv profiles: one for crisp, vibrant anime; another for cinematic, tone-mapped HDR movies; and a third with deinterlacing for that old show you downloaded.

But every time you open a file, you have to manually switch between them. Or worse, you try to build a complex `profile-cond` system that constantly breaks, gets into fights with itself, and picks the wrong profile half the time because of weird race conditions. It's a fragile, frustrating mess.

## ✨ The Smart Solution

This script is the central brain your mpv config has been missing. It completely takes over the job of profile selection, analyzing every file on load using an advanced, multi-step process that thinks like a human. It applies the **one, correct profile** for what you're watching. No conditions, no fighting, no mistakes.

It's the set-it-and-forget-it system that finally makes your carefully tuned profiles work automatically, correctly distinguishing between anime, movies, and live-action dramas.

---

## 🏗️ Architecture Revolution: v7.0 Hybrid System

**Version 7.0 represents a complete architectural overhaul** that eliminates the profile inheritance bleeding issues that plagued earlier versions.

### The Problem with Old Approach

Previous versions relied entirely on mpv's profile inheritance system. When you had profiles like `[anime-hdr]` that inherited from `[anime-sdr]`, mpv would sometimes apply settings in unpredictable orders, causing:

- Shaders from HDR profiles leaking into SDR playback
- VF (video filter) chains stacking incorrectly
- Settings refusing to reset between files
- Race conditions where dynamic settings would be overwritten

### The New Hybrid Solution

v7.0 splits your configuration into two layers:

**1. Static Base Profiles** (in `mpv.conf`)

- Only contain settings that never change: scaling algorithms, cache settings, hardware decoder preferences
- Two profiles: `[sdr]` and `[anime-sdr]`
- Clean, predictable, no inheritance

**2. Dynamic Layers** (applied via script)

- HDR handling (tonemapping OR passthrough, mutually exclusive)
- Anime shaders (Anime4K chains)
- Video filters (deinterlacing, noise reduction, SVP)
- Audio filters (Cinema/Anime/Night Mode presets)
- Visual identity (color adjustments, ICC profiles)

The script applies these layers using `mp.set_property()` and `mp.commandv()`, giving you complete control over the order and preventing conflicts.

---

## 🎨 Predefined Profiles & Dynamic Layers

### Base Profiles (in your `mpv.conf`)

| Profile Name  | Purpose & Static Settings                                                                                                                                                          |
| :------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[anime-sdr]` | **The Daily Driver.** Optimized scaling for anime (typically `ewa_lanczos` or `ewa_lanczossharp`). The script adds Anime4K shaders, noise reduction, and optional SVP dynamically. |
| `[sdr]`       | **The Standard.** Precision scaling for live-action (typically `spline36` or `bicubic`). The script may add HDR tonemapping if needed.                                             |

### Dynamic Layers (applied automatically)

| Layer Type          | Options                                                                                             | When Applied                                                         |
| :------------------ | :-------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------- |
| **HDR Processing**  | • HDR Passthrough (native)<br>• HDR→SDR Tonemapping                                                 | Detected via video metadata (primaries, gamma, colormatrix)          |
| **Anime Shaders**   | • Optimized (balanced)<br>• Fast (performance)<br>• HQ (quality)<br>• None                          | For anime content only. Denoise shaders removed for legacy/HDR.      |
| **Video Filters**   | • hqdn3d (noise reduction)<br>• BWDIF (deinterlacing)<br>• SVP (frame interpolation)                | Composable chain. BWDIF for legacy, hqdn3d for modern, SVP optional. |
| **Audio Filters**   | • Cinema (wide dynamic range)<br>• Anime (moderate compression)<br>• Night Mode (heavy compression) | Context-aware defaults. Cycle with hotkey.                           |
| **Visual Identity** | • Kai (cinematic, default)<br>• Vivid (high contrast)<br>• Original (neutral)                       | Color adjustments + ICC profile toggle. Cycle with hotkey.           |

---

## 🤔 How It Thinks (The Decision Tree)

This script's sole purpose is to analyze the video file and apply the appropriate base profile plus dynamic layers. It uses a powerful, two-tiered detection system:

### **Tier 0: The "Truth" Check (Webmods Bridge)**

Before guessing, it checks with Stremio. If the file was metadata-enriched by the Stremio Kai system (which uses databases like MAL/Kitsu), it knows **100%** if it's Anime or not.

### **Tier 1: The "Fingerprint" Check**

If metadata isn't available (e.g., local files), it scans for tell-tale signs:

- **Release Groups**: Recognizes over 200 specific anime release groups (e.g., `[SubsPlease]`, SeaDex groups like `Vanilla`, `Legion`, `Erai-raws`)
- **Rejection**: Explicitly _ignores_ known generalist groups (e.g., `RARBG`, `AMZN`, `NTb`) to avoid false positives

### **The Fallback**

If no anime traits are found, it defaults to the robust `[sdr]` profile for live-action content, with HDR handling applied dynamically if detected.

### **HDR Detection**

The script performs comprehensive HDR detection by checking:

- Primaries: `bt.2020`, `rec2020`
- Gamma/Transfer: `smpte2084`, `pq`, `st2084` (HDR10), `arib-std-b67`, `hlg` (HLG)
- Colormatrix: `dolbyvision`, `bt.2020-ncl`, `bt.2020-cl`

---

## 🚀 Quick Setup

### **1. Drop The File**

```
📁 portable_config/
└── 📁 scripts/
    └── 📄 profile-manager.lua        ← The Brain
```

### **2. Prepare Your `mpv.conf`**

**CRITICAL:** v7.0 uses minimal base profiles. Your `mpv.conf` should look like this:

```ini
# ═══════════════════════════════════════════════════════════════════════
# RESET BEHAVIOR (Critical for v7.0 Hybrid System)
# ═══════════════════════════════════════════════════════════════════════
reset-on-next-file=all  # Clears scalar properties between files (profile-manager.lua handles lists)

# ═══════════════════════════════════════════════════════════════════════
# BASE PROFILES (Static Settings Only - No Shaders/Filters)
# ═══════════════════════════════════════════════════════════════════════

[sdr]
profile-desc="Live-action content (SDR/HDR with tonemapping)"
scale=spline36
cscale=spline36
dscale=mitchell
# Add your preferred static settings: vo, hwdec, cache, etc.

[anime-sdr]
profile-desc="Anime content (modern 720p+ releases)"
scale=ewa_lanczossharp
cscale=ewa_lanczossharp
dscale=mitchell
# Add your preferred static settings
```

**Important Notes:**

- Do **NOT** add `glsl-shaders`, `vf`, or `af` to these profiles - the script manages these dynamically
- You do **NOT** need `[anime-hdr]` or `[anime-old]` sections anymore - v7.0 handles these via dynamic layers
- Keep base profiles minimal and focused on scaling/static settings

### **3. Clean Your `mpv.conf`**

This is critical. The script is now in charge of all dynamic settings. **Delete every `profile-cond=...` line** from your `mpv.conf`. If you don't, the old system will fight with the new script and cause chaos.

Also remove any manual `glsl-shaders`, `vf`, or `af` settings from your main config - these are now managed dynamically.

---

## ⚙️ Configuration & Customization

### **"Wait, where is the config file?"**

You don't need one! The script is **Hybrid**.

1. **Base Settings**: Configure scaling, volume, and cache in your `mpv.conf` base profiles (`[sdr]`, `[anime-sdr]`)
2. **Dynamic Settings**: The script handles complex logic (Shaders, HDR Passthrough, SVP integration, Visual Identity) via the **Stremio Player Settings** menu

### **Interactive Controls**

v7.0 introduces hotkey-based settings that persist during playback:

- **Visual Profile Cycling**: Bind `script-message cycle-visual-profile` to cycle between:
  - Kai (cinematic, default): Balanced contrast/saturation with subtle warmth
  - Vivid: High contrast and saturation for vibrant SDR content
  - Original: Neutral, no color adjustments (auto-selected for HDR passthrough)

- **Audio Preset Cycling**: Bind `script-message cycle-audio-preset` to cycle between:
  - Standard: Cinema preset (wide dynamic range) or Anime preset (moderate compression), context-aware
  - Night Mode: Heavy compression and normalization for late-night viewing
  - Off: No audio processing

Example `input.conf` bindings:

```
v script-message cycle-visual-profile
a script-message cycle-audio-preset
```

### **Advanced Users**

You can edit the `profile-manager.lua` file directly to:

- **Add Release Groups**: Update the `anime_release_groups` or `general_release_groups` tables
- **Customize Shader Presets**: Modify the `SHADER_PRESETS` table (optimized/fast/hq)
- **Adjust VF/AF Filters**: Edit the `VF_FILTERS` or `AUDIO_FILTERS` tables
- **Tune A/V Sync Watchdog**: Modify `Watchdog.THRESHOLD` or `Watchdog.MAX_ERRORS`

---

## 🛡️ A/V Sync Watchdog

v7.0 includes an active monitoring system to detect and correct audio/video desynchronization:

- **Automatic Detection**: Monitors `avsync` every second during playback
- **Threshold**: Triggers when video lags behind audio by >0.4 seconds
- **Grace Period**: 5-second initial grace period to allow filters to stabilize
- **Auto-Correction**: Performs hard resync after 2 consecutive violations
- **Anime-Only**: Watchdog only activates for anime profiles (heavy shader/VF loads on D3D11)

The watchdog logs all drift events to the console for debugging.

---

## 🔧 Troubleshooting

### 🤔 **"It's not working!"**

1. Make sure `profile-manager.lua` is in the correct `scripts` folder
2. Check that you **deleted all `profile-cond=` lines** from `mpv.conf` (#1 cause of problems)
3. Ensure `reset-on-next-file=all` is set in your `mpv.conf`
4. Open the mpv console (`~` key) and look for logs prefixed with `[profile-manager]`

### 🎯 **"It picked the wrong profile!"**

Look at the console log! The script now logs the **exact decision path**:

```
[profile-manager] --- Starting Profile Evaluation ---
[profile-manager] Video params - Primaries: bt.709, Gamma: bt.1886, Colormatrix: bt.709
[profile-manager] TIER 1 MATCH: Release Group: SubsPlease
[profile-manager] --- FINAL DECISION ---
[profile-manager] Reason: Release Group: SubsPlease
[profile-manager] HDR Status: false, Passthrough: false
[profile-manager] Resolution: 1080p
[profile-manager] Legacy Anime: false
[profile-manager] Applying base profile: anime-sdr
[profile-manager] Applying shader preset: optimized
[profile-manager] Applying VF chain: hqdn3d + SVP
```

If a file is missed:

1. Check the filename format - does it match one of the group detection patterns?
2. Add the release group to the `anime_release_groups` table
3. If it's a general group being misdetected, add it to `general_release_groups`

### 🎬 **"HDR content looks wrong!"**

Check the log for HDR detection:

```
[profile-manager] HDR detected via primaries: bt.2020
[profile-manager] Applying HDR passthrough layer
```

If HDR isn't detected but should be:

- Verify your file actually has HDR metadata (use MediaInfo)
- Check if your Stremio settings have HDR passthrough enabled for HDR displays
- For SDR displays, the script automatically applies tonemapping instead

### 🎨 **"Shaders aren't loading!"**

1. Ensure shader files exist in `~~/shaders/` directory
2. Check if preset is set to "none" in Stremio settings
3. For HDR passthrough + anime, denoise shaders are intentionally removed (logged in console)
4. Verify no conflicting `glsl-shaders` setting in your `mpv.conf`

### 🔊 **"Audio processing sounds weird!"**

- Check current preset: Console shows `[Audio] Cycled to: Cinema/Anime/Night Mode/Off`
- Night Mode applies heavy compression - this is intentional for low-volume listening
- Anime vs Cinema presets are context-aware (different dynamic range handling)
- Use `a` key (or your binding) to cycle through presets and find your preference

### ⚡ **"Video stutters or desyncs!"**

The A/V Sync Watchdog should handle this automatically for anime. Check the console:

```
[Watchdog] Started active monitoring
[Watchdog] Drift detected: 0.523fs (Count: 1/2)
[Watchdog] CRITICAL DESYNC DETECTED - Forcing Hard Resync
```

If desyncs persist:

- Try disabling SVP in Stremio settings
- Reduce shader preset quality (hq → optimized → fast)
- Check if your hardware supports the current settings

---

## 📊 Technical Details

### **Detection Pattern Matching**

The script uses three patterns for release group detection:

1. **Bracket Format**: `[GroupName]` - Common for anime fansubs
2. **Scene Format**: `-GroupName.` or `-GroupName` at end
3. **Codec Format**: `x264-GroupName` or `x265-GroupName`

All patterns use proper word boundaries to avoid false matches (e.g., "Vanilla" won't match "VanillaExtract").

### **Layer Application Order**

1. **Base Profile** → `[sdr]` or `[anime-sdr]` (static settings)
2. **HDR Layer** → Passthrough OR Tonemapping (mutually exclusive)
3. **Visual Identity** → Color adjustments + ICC profile
4. **Anime Shaders** → Anime4K chain (if anime + not "none" preset)
5. **Video Filters** → Composable VF chain (base filter + optional SVP)
6. **Audio Filters** → Context-aware default (Cinema/Anime/Night/Off)
7. **OSD Message** → Dynamic message reflecting active configuration

### **State Management**

- **Property Observers**: Used only during initial file load, self-unregistering after profile application
- **Script Messages**: Handle user interactions (visual/audio cycling)
- **Stremio Bridge**: Receives cached metadata via JSON messages
- **Per-File Reset**: All lists cleared on `start-file` event (glsl-shaders, vf, af)

---

## 🎉 The Bottom Line

Install it, clean your `mpv.conf` to use minimal base profiles, and enjoy a player that is finally smart enough to use your settings correctly. This is the robust, centralized logic that ends the profile wars for good.

**v7.0 is a complete rewrite** that eliminates inheritance conflicts, adds interactive controls, and provides full transparency through detailed logging. It's the profile manager you wished mpv had built-in.
