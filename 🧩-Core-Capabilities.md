
<div align=left>
  <img src="https://img.shields.io/badge/🪟%20Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/%20Stremio-8B57D3?style=for-the-badge&logo=stremio&logoColor=white" alt="Stremio" />
  <img src="https://img.shields.io/badge/🌐%20WebView2-0078D6?style=for-the-badge&logo=microsoftedge&logoColor=white" alt="WebView2" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS" />

  <img src="https://img.shields.io/badge/%20MPV-663399?style=for-the-badge&logo=mpv&logoColor=white" alt="MPV" />
  <img src="https://img.shields.io/badge/🎨%20Anime4K-2D72D8?style=for-the-badge&logo=&logoColor=white" alt="Anime4K" />
  <img src="https://img.shields.io/badge/⏩%20SVP-4A4A4A?style=for-the-badge&logo=&logoColor=white" alt="SVP" />
  <img src="https://img.shields.io/badge/%20Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white" alt="Lua" />
</div>

### 🚀 Foundation
- **[Stremio Community v5.0.21](https://github.com/Zaarrg/stremio-community-v5) Base**: Fast, open-source, and actively maintained
- **Windows Desktop App**: Portable, self-contained, and install-free (installer also available)
- **WebView2 Engine**: Always up-to-date with the latest Stremio Web UI

### 🖥️ Desktop Experience
- **Enhanced Metadata**: Complete details with cast & crew photos, character names, network badges, studio logos, episode descriptions, and multiple rating sources (IMDb, TMDB, Trakt, MAL, AniList, Kitsu)
- **Localized Metadata**: View content information in your preferred language (titles, taglines, overviews, logos)
- **Private API Integration**: Optional TMDB and MDBList API keys for enriched metadata
- **Customizable Hero Banner**: Choose from multiple catalog sources including custom MDBList collections, or disable entirely
- **Anime Daily Schedule**: Track today's episode releases directly through the hero banner
- **Picture-in-Picture Mode**: Multitask while watching
- **App Settings**: Customize behavior like PauseOnMinimize, CloseOnExit, AutoFullscreen, etc.
- **Update Notification**: Get notified every time a new version is released
- **First-Time Setup Wizard**: Guided configuration for new installations

### 🎬 MPV Playback Engine
- **Full MPV Integration**: Native playback with full config access
- **Hardware Decoding**: Supports Vulkan, OpenGL, D3D11, and HDR
- **Improved Stability**: Optimized configuration for all GPU vendors (NVIDIA, AMD, Intel)
- **Bit-Perfect Audio**: Dolby Atmos, DTS-HD, and lossless passthrough with context-aware presets (Cinema/Anime/Night Mode)
- **Visual Profiles**: Cycle between Kai (cinematic), Vivid (high contrast), and Original (neutral) color profiles
- **HDR Support**: Pure HDR passthrough for compatible displays, or automatic HDR-to-SDR tonemapping
- **[Thumbnail Preview](https://github.com/allecsc/Stremio-Kai/tree/main#%EF%B8%8F-timestamp--thumbnails-preview)**: Thumbfast support

### 🧠 Smart Automation
- **[Profile Manager v7.0](https://github.com/allecsc/Stremio-Kai/wiki/%F0%9F%A7%A0-Profile-Manager-%E2%80%90-Technical-Sheet)**: Hybrid architecture with static base profiles and dynamic layers. Detects content type, resolution, HDR, and applies optimal settings automatically
- **[Smart Track Selector](https://github.com/allecsc/Stremio-Kai/wiki/%E2%9C%94%EF%B8%8F-Smart-Track-Selector-(Stremio-Integration)-%E2%80%90-Technical-Sheet)**: Intelligently selects best audio and subtitle tracks with Native Forced Override, full Unicode support, and configurable rejection keywords
- **[Smart Skip](https://github.com/allecsc/Stremio-Kai/wiki/%F0%9F%94%94-Skip-Intro-%E2%80%90-Technical-Sheet)**: Detects and skips intros, outros, and previews with confirmation system for out-of-window skips
- **A/V Sync Watchdog**: Automatic detection and correction of audio/video desynchronization
- **Reactive VF Bypass**: Prevents lag during seeks by temporarily disabling filters
- **SVP Cleanup**: Clears filters between episodes to prevent crashes

### 📁 Local & Torrent Support
- **Drag-and-Drop Playback**: Supports any file MPV can handle
- **Local Subtitles**: Add external subs (.srt, .ass) with drag and drop
- **Subtitle Styling**: Customize fonts, colors, and positioning via MPV
- **Embedded Subtitle Resize**: Fixed resizing issues for embedded subtitles
- **Torrent Support**: Play `.torrent` files and magnet links directly

### 🌐 Addons & Integration
- **One-Click Addon Install**: No copy-pasting URLs
- **AIOstreams Template**: Helps pick the best source for your setup
- **Discord Rich Presence**: Show what you're watching in real-time

### ⚙️ Settings Overhaul
- **UI-First Configuration**: All player settings, track selection, metadata options, and anime enhancements configurable directly in Settings
- **No Config File Editing**: Audio presets, visual profiles, HDR passthrough, shader presets, SVP toggle, and track selection preferences all accessible via UI
- **Instant Changes**: Settings apply immediately to currently playing content
- **Toggleable Features**: Enable or disable any feature (anime enhancements, metadata enrichment, etc.) without separate builds

### 👀 Anime Enhancements _(Optional – toggleable via Settings)_
- **[Anime4K Shader Presets](https://github.com/allecsc/Stremio-Kai/tree/main#-real-time-upscaling-with-anime4k-optional)**: Multiple quality presets (Optimized/Fast/HQ) with automatic denoise removal for legacy/HDR content
- **[SVP Motion Interpolation](https://github.com/allecsc/Stremio-Kai/tree/main#iii-the-smooth-motion-suite-optional)**: Smooth 48/60fps playback with fallback logic and cleanup
- **Improved Detection**: Enhanced anime detection with 200+ release group patterns and anti-tier blocking to avoid false positives
- **Anime Catalog**: See today's episode releases through the hero banner