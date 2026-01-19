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

### ✔️ Smart Track Selector ([Find out more](https://github.com/allecsc/Stremio-Kai/wiki/%E2%9C%94%EF%B8%8F-Smart-Track-Selector-(Stremio-Integration)-%E2%80%90-Technical-Sheet))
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

## III: The Smooth Motion Suite _(Optional)_ ([Find out more](https://github.com/allecsc/Stremio-Kai/wiki/%E2%8F%A9-SVP-Motion-Interpolation-%E2%80%90-Technical-Sheet))
  > *Because your 4K HDR movies shouldn't look like 20-year-old anime (and vice-versa)*

This script is the central nervous system of the entire configuration. It completely eliminates the need for manual profile switching by intelligently analyzing every file you play and applying the perfect profile for the content.  
> [!NOTE]
> **Only applied when anime is detected.**

This system delivers a stable and natural viewing experience through a custom-engineered VapourSynth pipeline. Instead of crudely forcing all content to 60fps, it employs smart frame doubling to enhance motion authentically, transforming 24fps anime into a silky-smooth 48fps and boosting 30fps sources to 60fps. This advanced performance is built on a foundation of rock-solid stability. This custom pipeline has been painstakingly debugged to eliminate memory leaks and crashes, ensuring you can binge-watch an entire series without a single hiccup because high-quality visuals mean nothing if the player is unstable or unresponsive. These utilities ensure the experience is always smooth, stable, and under your control.


### ▶️ See it in Action

> _A short clip that showcases SVP’s frame interpolation in a fast-paced anime fight. See how motion transforms from choppy to fluid—especially during camera pans and impact frames._
> **Click the thumbnail below to watch the full demo.**

<br>

<p align="center">
<a href="https://streamable.com/ck3853">
<img src="https://github.com/user-attachments/assets/71e2dd57-a2a6-40e3-8353-c9cd569508d8" alt="Watch the demo video">
</a>
</p>
