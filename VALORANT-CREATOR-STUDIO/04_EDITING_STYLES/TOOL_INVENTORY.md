# Verified Tool Inventory & Capabilities

Environment: **macOS 15.7.5 (Sequoia, x86_64 Intel)** · **12-core i7-9750H** · **16 GB RAM** · **Node.js v22.23.5** · **Python 3.12.3**

---

## 1. Installed & Verified Tools

### HyperFrames (`heygen-com/hyperframes`)
- **Licence**: Apache-2.0
- **Version / Location**: CLI `0.10.14` (`~/.nvm/versions/node/v22.23.5/bin/hyperframes`) + 6 skills in `.agents/skills/` (`hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `style-sampling`) + cached `chrome-headless-shell` (`mac-158.0.8127.88` x64).
- **Capabilities**:
  - Frame-accurate HTML/CSS/GSAP/JS composition rendered deterministically to 1080×1920 H.264 MP4.
  - Reference video analysis & rebuild (`reverse-any-video`, `style-sampling`).
  - Motion graphics, kinetic typography, captions, overlays, and embedding local user gameplay footage (`media-use`).
- **Limitations**:
  - Requires Node.js `>=22.19.0` (installed `v22.23.5` via `nvm`).
  - Local render binds a localhost preview server, so renders must run with port-binding access (or `--docker` if Docker Desktop is running).
  - Optional `whisper-cpp` and `kokoro-onnx` are not installed (OpenAI Whisper Python covers transcription).

### FFmpeg / FFprobe (`ffmpeg/ffmpeg`)
- **Licence**: LGPL / GPL (`--enable-gpl --enable-version3`)
- **Version / Location**: `8.0` (`/usr/local/bin/ffmpeg`, `/usr/local/bin/ffprobe`)
- **Capabilities**:
  - Hardware-accelerated / `libx264` & `libx265` encoding, `libass` subtitle burning, `libfreetype`/`libharfbuzz`, `libvidstab` stabilization, `librubberband` time/pitch stretching, `videotoolbox`, loudness normalization (`loudnorm`), scene detection, frame extraction, and audio/video muxing.
- **Limitations**:
  - CLI filter-graph driven; complex timeline animation is better handled in HyperFrames and combined via FFmpeg.

### OpenAI Whisper (`openai/whisper`)
- **Licence**: MIT
- **Version / Location**: `openai-whisper 20250625` on PyTorch `2.2.2` (`/Library/Frameworks/Python.framework/Versions/3.12/bin/whisper`)
- **Capabilities**:
  - Local speech transcription, dialogue/voice-line detection, and word-level/segment timestamps (`--word_timestamps True`) for SRT/ASS/JSON captions.
- **Limitations**:
  - Runs on CPU on Intel macOS (no CUDA/MPS); `small`/`medium` models are practical for short Reels. Note: `bin/whisper` is in `/Library/Frameworks/Python.framework/Versions/3.12/bin/` (not on default shell `PATH`; invoke by full path or `python3 -m whisper`).

### yt-dlp (`yt-dlp/yt-dlp`)
- **Licence**: Unlicense
- **Version / Location**: `2026.11.23` (`/Library/Frameworks/Python.framework/Versions/3.12/bin/yt-dlp`)
- **Capabilities**:
  - Downloads reference reels, official VALORANT cinematics, and reference audio when supplied by URL.
- **Limitations**:
  - Installed via `pip` (`yt-dlp[default]`) rather than Homebrew because Homebrew Intel Sequoia wanted to compile 27 dependencies (LLVM/Rust) from source. Invoke via `/Library/Frameworks/Python.framework/Versions/3.12/bin/yt-dlp` or `python3 -m yt_dlp`.

### Earshot (`Leonxlnx/earshot`)
- **Licence**: MIT
- **Version / Location**: `1.0.0` (`/Library/Frameworks/Python.framework/Versions/3.12/bin/earshot`) + skills `earshot` and `real-sound` in `.agents/skills/`.
- **Capabilities**:
  - CPU-only local SFX synthesis (922 designs, 252 film SFX bank: sub-bass hits, swells, risers, cut hits, whooshes, foley) plus audio measurement/listening analysis.
- **Limitations**:
  - Base package installed; optional `earshot` CLAP listening extras were not installed yet to keep dependencies lightweight.

### ChatCut Antigravity Plugin (`ChatCut-Inc/agent-plugin`)
- **Licence**: Apache-2.0
- **Status**: Official `antigravity` plugin staged at `.agents/plugins/chatcut/` (**disabled by default** pending your account decision).
- **Capabilities**:
  - Provides remote MCP integration (`https://api.chatcut.io/api/external-mcp/mcp`) and 18 editing skills (timeline edits, talking-head cleanup, viral video remakes, captions).
- **Limitations**:
  - Requires a ChatCut account sign-in via Antigravity Customizations (and paid credits/plan for ChatCut cloud generation). ChatCut Desktop (`antigravity-desktop`) was not installed automatically because it requires running a remote installer (`chatcut.io/install.sh`) and account login.

---

## 2. Inspected & Intentionally Deferred / Incompatible

| Repository | Licence | Decision & Reason |
|---|---|---|
| `samuelgursky/davinci-resolve-mcp` | MIT | **Not configured**: Installed DaVinci Resolve `21.2.1` (`com.blackmagic-design.DaVinciResolve`) is the **Free edition** (`Blackmagic Proxy Generator Lite`, `scriptapp("Resolve")` returns `None`). Per Blackmagic & repo docs, external Python scripting and Python `Workspace > Scripts` (since Resolve 21.1) are gated to **DaVinci Resolve Studio**. Can be enabled immediately (`npx davinci-resolve-mcp setup`) if upgraded to Studio. |
| `remotion-dev/remotion` | Source-Available (Remotion License) | **Not installed**: HyperFrames (`Apache-2.0`) covers HTML/CSS/GSAP frame-accurate rendering, captions, overlays, and video/audio embedding without React overhead or commercial-seat licence restrictions. |
| `LPengYang/MotionClone` | Unspecified | **Not compatible / misaligned**: Diffusion video generation model requiring NVIDIA CUDA GPU; also conflicts with rule against AI-generated replacement gameplay. |
| `agricidaniel/claude-shorts` | MIT | **Not installed**: Talking-head/podcast long-to-short clipper built on Remotion (`faster-whisper`). Redundant with HyperFrames + Whisper + FFmpeg. |
| `kurbaitaev/ghost-editor` | MIT | **Not installed**: Talking-head reel editor built around talking-head scripts rather than VALORANT gameplay/Omen cinematics. |
| `ClipsAI/clipsai` | MIT | **Not installed**: Speaker-tracking podcast/interview clipper (`whisperx`/`pyannote`). Not designed for gameplay/cinematics. |
| `ColinGPT9/clips-studio` | AGPL-3.0 | **Not installed**: Stream-VOD auto-clipper GUI; redundant with local FFmpeg + Whisper + HyperFrames. |
| `openfilm/openfilm` | MIT | **Not installed**: Competing HTML-to-video framework; HyperFrames is more mature and already installed. |
| `openmontageinc/openmontage` | AGPL-3.0 | **Not installed**: Overlapping multi-pipeline agentic studio; AGPL-3.0 and redundant with HyperFrames + Earshot. |
| `cloudai-x/threejs-skills` | MIT | **Deferred**: Useful only if adding custom WebGL/Three.js 3D scenes inside HyperFrames later. |
| `zhuyansen/awesome-claude-video-skills` | NOASSERTION | **Reference catalog only**: Curated directory of video skills, not an executable tool. |
