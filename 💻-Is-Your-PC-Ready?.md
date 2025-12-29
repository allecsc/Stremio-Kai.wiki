> [!WARNING]
> System Requirements & User Advisory

This project is engineered to deliver the best visual quality possible on modest hardware, but "optimized" does not mean "zero-impact." High-quality, real-time video processing is demanding. Please read the following before you begin.

### **⚙️ Performance & Hardware**
  * **✅ Minimum Specs:** i5/Ryzen 5 (4+ cores), 8GB RAM, and a dedicated GPU (GTX 1050 / RX 560 or better) are recommended for a smooth 1080p experience.
  * **🌡️ Expect Heavy CPU Usage:** The motion smoothing (SVP) feature is extremely CPU-intensive. It is normal for your CPU temperatures to rise and for your cooling fans to spin up significantly (💨). **This is the sound of the system working as intended.** Ensure your PC or laptop has adequate cooling.
  * **🎯 Benchmark:** This build was developed and tested on a laptop with an i5-9300H CPU, GTX 1650 GPU, and 16GB of RAM outputting to a 4K display. This proves the system can run well even on modest hardware, but your mileage may vary.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5c9e252f-43dd-4f19-8906-91be6516cf8d" alt="Resources Usage"/>
</p>
<p align="center">
<small><i>Typical resource consumption during 4K playback with all features active.</i></small>
</p>

### **🖥️ Display & Visuals**
  * **🛑 CRITICAL: HDR Content is for HDR Displays Only.**
    The HDR profiles are configured for true HDR passthrough. If you play an HDR video on a standard (SDR) monitor, the colors will look grey, washed-out, and incorrect. This is by design. **You must choose video sources that match your display's capabilities.** The AIOstreams add-on can help you filter content correctly.
  * **🎨 A Note on Color Calibration:**
    All visual profiles were tuned on a calibrated display. If your monitor is not calibrated, the final image may look different from the intended result. Visuals are subjective and will vary based on your screen.

### **🛡️ Antivirus & False Positives**
  * **You may receive a warning from Windows Defender**, flagging the application with a generic name like `Wacatac`.
  * **This is a FALSE POSITIVE.** The detection is triggered simply because the app's original icon was modified, a change that heuristic-based security software can view as suspicious. The application is completely safe to use.
  * **A submission has been made to Microsoft to have the application whitelisted.** In the meantime, you can safely resolve this by adding an exclusion for the Stremio Kai folder in your antivirus settings.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f855d5b7-a3e3-42a5-bb8a-634e5f1c4a1e" alt="VirusTotal Results"/>
</p>


### (Optional) Use the provided [AIOstreams Template](https://github.com/allecsc/Stremio-Kai/blob/main/aiostreams-config-TEMPLATE.json)
* To help you identify the right video source, this package includes a pre-configured template for the **AIOstreams** addon. This template formats the search results to clearly display critical information like resolution, HDR format (HDR10+, DV), audio type (Atmos), and file size, so you can pick the best source for your display with confidence. It would look like this:

<details>
<summary><strong>How to set up AIOstreams and use the template</strong></summary></br>
  
> *The template file is included in the Stremio Kai package. To use it, you'll need to configure one of the AIOstreams addons. Below are two of the most popular ones.*

#### Setup Instructions:

1. Navigate to one of the AIOstreams configuration pages:  
   * https://aiostreams.elfhosted.com/stremio/configure ⇨ _This one is the most updated but doesn't allow Torrentio._
   * https://aiostreamsfortheweak.nhyira.dev/stremio/configure ⇨ _This one allows Torrentio. You need to manually turn it on the Addons page_
2. Click the **Import** button and select the template file provided with Stremio Kai.  
3. Click **Install to Stremio** if you don't have it installed, or **Save** to apply the template, if you're already using the addon.
</details>

<details> 
<summary><strong>AIOstreams Custom Formatter Settings</strong></summary>

<h4>Name Template</h4>
<pre>
{stream.type::replace('debrid','  ')::replace('p2p','⁽ᵖ²ᵖ⁾')::replace('live','⁽ˡᶦᵛᵉ⁾')::replace('http','⁽ʷᵉᵇ⁾')::replace('usenet','⁽ⁿᶻᵇ⁾')::replace('statistic','⁽ˢᵗᵃᵗˢ⁾')::replace('external','⁽ᵉˣᵗ⁾')::replace('error','⁽ᵉʳʳᵒʳ⁾')::replace('youtube','⁽ʸᵗ⁾')} {stream.quality::exists["{stream.quality::replace('REMUX',' ')::replace('BluRay','ᵇ ˡ ᵘ ʳ ᵃ ʸ')::replace('WEB-DL','ʷ ᵉ ᵇ ⁻ ᵈ ˡ')::replace('WEBRip','ʷ ᵉ ᵇ  ʳ ⁱ ᵖ')::replace('HDRip','ʰ ᵈ  ʳ ⁱ ᵖ')::replace('HC HD-Rip','ʰ ᶜ  ʰ ᵈ')::replace('DVDRip','ᵈ ᵛ ᵈ ʳ ⁱ ᵖ')::replace('HDTV','ʰ ᵈ ᵗ ᵛ')}"||" "]}{stream.quality::~REMUX::isfalse[" "||""]}\n
{service.cached::istrue["▶  "||""]}{service.cached::isfalse["▷  "||""]}{stream.resolution::exists["{stream.resolution::replace('2160p','𝟰𝗞')::replace('1440p','𝗤𝗛𝗗')::replace('1080p','𝗙𝗛𝗗')::replace('720p','𝗛𝗗')::replace('576p','𝗦𝗗')::replace('540p','540P')::replace('480p','480P')::replace('360p','360P')::replace('240p','240P')::replace('144p','144P')}"||"ⁿ/ₐ "]}{stream.visualTags::exists["  ♛"||""]}   \n{stream.regexMatched::~T1::istrue::and::stream.quality::~REMUX::isfalse["ᴛ ɪ               "||""]}{stream.regexMatched::~T1::isfalse::and::stream.regexMatched::~T2::isfalse::and::stream.regexMatched::~T3::isfalse::and::stream.regexMatched::~bad::isfalse::stream.quality::~REMUX::istrue["ʀᴇᴍᴜx"||""]}{stream.regexMatched::~T1::and::stream.quality::~REMUX["ᴛ ɪ  ʀᴇᴍᴜx"||""]}{stream.regexMatched::~T2::istrue::and::stream.quality::~REMUX::isfalse["ᴛ ɪɪ            "||""]}{stream.regexMatched::~T2::and::stream.quality::~REMUX["ᴛ ɪɪ  ʀᴇᴍᴜx"||""]}{stream.regexMatched::~T3::istrue::and::stream.quality::~REMUX::isfalse["ᴛ ɪɪɪ           "||""]}{stream.regexMatched::~T3::and::stream.quality::~REMUX["ᴛ ɪɪɪ  ʀᴇᴍᴜx"||""]}{stream.regexMatched::~bad::istrue::and::stream.quality::~REMUX::isfalse["ʙᴀᴅ           "||""]}{stream.regexMatched::~bad::and::stream.quality::~REMUX["ʙᴀᴅ ʀᴇᴍᴜx"||""]}\n

{stream.message::~Download["{tools.removeLine}\n‎ "||""]}
</pre>

<h4>Description Template</h4>
<pre>
{stream.edition::exists::and::stream.visualTags::~IMAX::isfalse::or::stream.network::exists::or::stream.message::exists::or::stream.upscaled::istrue::or::stream.repack::istrue::or::stream.uncensored::istrue::or::stream.unrated::istrue["★ "||""]}{stream.network::exists["▸{stream.network}◂"||""]}{stream.upscaled::istrue["▸Upscaled◂"||""]}{stream.remastered::istrue::and::stream.edition::~Remastered::isfalse["▸Remastered◂"||""]}{stream.uncensored::istrue["▸Uncensored◂"||""]}{stream.repack::istrue["▸Repacked◂"||""]}{stream.unrated::istrue["▸Unrated◂"||""]}{stream.edition::exists::and::stream.visualTags::~IMAX::isfalse["▸{stream.edition::replace('Theatrical','Theatrical Cut')}◂ "||""]}
{stream.title::exists::and::stream.library::isfalse["▤  {stream.title}"||""]}{stream.title::exists::and::stream.library::istrue["☁︎  {stream.title} "||""]}{stream.year::exists[" ({stream.year}) "||""]}{stream.seasonEpisode::exists[" {stream.seasonEpisode::join(' · ')}"||""]}
{stream.message::~Download["\n{stream.message::replace('Download the stream above via your browser','⭳ Click to DL stream')} "||""]}
{stream.encode::exists["▣  {stream.encode}  "||""]}{stream.visualTags::exists["✧  {stream.visualTags::join(' · ')::replace('DV','🅳🆅')}  "||""]}
{stream.audioTags::exists["♬  {stream.audioTags::join(' · ')}  "||""]}{stream.audioChannels::exists["☊  {stream.audioChannels::join(' · ')}  "||""]}{stream.uLanguages::exists["⚐  {stream.uSmallLanguageCodes::join(' · ')::replace('ᴅᴜᴀʟ ᴀᴜᴅɪᴏ','ᴅᴜᴏ')::replace('ᴅᴜʙʙᴇᴅ','ᴅᴜʙ')}"||""]}
{stream.seasonPack::istrue::and::stream.size::>0["⧉  "||""]}{stream.seasonPack::isfalse::and::stream.size::>0["◧  "||""]}[ {stream.size::>0["{stream.size::bytes}"||""]}{stream.folderSize::>0[" / {stream.folderSize::rbytes}"||""]} ]{stream.releaseGroup::exists[" · {stream.releaseGroup}"||""]}
{stream.proxied::istrue["⛊  "||"⛉  "]}{addon.name}{service.cached::isfalse::or::stream.type::=p2p::and::stream.seeders::>0[" ⇋ {stream.seeders}𖧧"||""]}{stream.age::exists[" · ⟳ {stream.age} "||""]}{stream.indexer::exists::and::stream.type::=usenet[" · {stream.indexer}"||""]}{stream.message::~Download["{tools.removeLine}\n"||""]}
{stream.message::exists["✎ "||""]}{stream.message::exists["▸{stream.message}. "||""]}{stream.message::~Download["{tools.removeLine}"||""]}
</pre>

</details>  

<p align="center">
  <img src="https://github.com/user-attachments/assets/8dd10c07-62e1-49ae-a137-d057af2ac2c5" alt="AIOstreams Format" width="300"/>
</p>

</br>

### **⌨️ Power-User Control: The Cheatsheet**

> _Stremio Kai is designed to work perfectly out of the box, but power users have full control. Use these hotkeys to adjust the visuals on the fly._

<div align="center">

| Key | Action | Description |
| :---: | :---: | :---: |
| Tab | **Smart Skip** | Skips the current intro/outro when prompted. |
| F12 | Toggle **SVP Motion Smoothing** | Manually enables or disables frame interpolation. |
| Ctrl+F1 | **Anime4K: Optimized** | A balanced preset for great quality and performance. |
| Ctrl+F2 | **Anime4K: Eye Candy (Fast)** | A higher-quality preset with a minor performance cost. |
| Ctrl+F3 | **Anime4K: Eye Candy (HQ)** | The highest-quality preset for powerful machines. |
| Ctrl+F4 | **Clear All Shaders** | Instantly removes all active GLSL shaders. |
| F8 | Toggle **ICC Profile** | Toggles automatic ICC color profile correction. |
| F9 | Toggle **Denoise Filter** | Toggles Temporal + Spatial Denoising Filter. |
| Ctrl+F10 | Toggle **High Denoise Shader** | Toggles the default subjective denoise filter. |

> *For a full list of all custom shortcuts, please consult the `input.conf` file. For even more, check the [mpv manual](https://mpv.io/manual/master/).*

</div>