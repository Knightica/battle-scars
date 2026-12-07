# Video production (OBS, DaVinci Resolve)

**Use for:** Recording a talking head plus screen on a Mac with OBS, and editing in DaVinci Resolve, including Claude-driven editing.
**Status:** Active

## Setup & access

- OBS config lives in `~/Library/Application Support/obs-studio/`: scene collection JSON under `basic/scenes/`, output settings in `basic/profiles/<name>/basic.ini`, recording encoder settings in `basic/profiles/<name>/recordEncoder.json`. Edit only with OBS closed; it rewrites them on exit.
- Bind audio sources by CoreAudio device UID (`device_id`), never "Default".
- Double-system recording: OBS records the camera, the macOS screen recorder records the screen; both carry the same mic so the waveform sync is near certain. A clap at the start locks it.

## Scars & gotchas

- **OBS stores a USB camera's AVCapture unique ID, which encodes the USB location** - Moving the camera to another port (or onto a dock) gives a black preview; the log says `Unable to initialize device with unique ID`. Read the new ID from `system_profiler SPCameraDataType` and write it to the source's `settings.device`.

- **OBS hardware H.264 plus the macOS screen recorder overload an M1 Pro** - 82% of frames skipped due to encoding lag, camera frozen after 2.5 min, file cut at 13 min, and the log also claimed "Recording stopped because of low disk space" with hundreds of GB free. The skipped-frames summary only prints at stop, so check the log after every first take. Fix: OBS Advanced output, `RecEncoder=com.apple.videotoolbox.videoencoder.appleproreshw.422`, `RecFormat2=mov`, `recordEncoder.json` `{"codec_type": 1634755443}` (FourCC `apcs` = ProRes 422 LT; `apco` Proxy, `apcn` 422, `apch` HQ).

- **Detect a frozen or slideshow camera file** - Count unique frames per 10 s window with `ffmpeg -ss T -t 10 -i f.mov -an -vf "scale=320:-1,mpdecimate=hi=200:lo=64:frac=0.1" -f null -`. A live talking head gives about 250 to 290 of 300; a frozen feed gives single digits.

- **Measure camera shake from typing** - Frame-difference a static background region (`crop,format=gray,tblend=all_mode=difference,signalstats`, print `YAVG`) and compare typing vs talking seconds. A camera clipped to a MacBook lid with a keyboard resting on the laptop shook 5x; moving the keyboard to the desk made typing and talking identical.

- **DaVinci Resolve 21.1 (Sep 2026) moved Python scripting to Studio** - Free 21.1 no longer runs `.py` scripts; Lua is sandboxed. Studio 21.1 ships a native MCP server for Claude Desktop and Claude Code (File > Setup AI Assistants). Free still imports FCPXML/OTIO, so a transcript-to-cut-list pipeline works on free. Opening a library in 21.1 is one-way.

- **Seamless background loop with ffmpeg: crossfade the clip's opening onto its end** - A stock clip that was not shot as a loop jumps on every restart. Cut the first N frames off the front, then fade the end of the clip into those frames, so the file ends on the frame just before its new first one: `-filter_complex "[0:v]trim=start_frame=45,setpts=PTS-STARTPTS[a];[0:v]trim=end_frame=45,setpts=PTS-STARTPTS[b];[a][b]xfade=transition=fade:duration=1.5:offset=<length of a minus 1.5>[v]"` (45 frames is 1.5 s at 30 fps). A 26.3 s 1080p clip became a 24.8 s loop with no visible seam. For a muted hero film add `-an`, `scale=1280:720`, `-c:v libx264 -preset slow -crf 25 -movflags +faststart` (1.3 MB), and `hue=s=0` for black and white.

## Conclusions / best practices

- Do a 1-minute test with every recorder running before a real take, then check the OBS log and the unique-frame count.
- Record to peaks (-12 to -6 dBFS), deliver to LUFS (-14) in post.
