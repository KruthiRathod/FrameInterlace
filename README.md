# FrameInterlace v0.1.0

**Read-only field evidence, with separately and explicitly requested verified progressive conversion.** FrameInterlace is a functional CLI mini-tool for the planned PreserveFrame ecosystem. It does not guess field order or automatically modify an input. Detection combines the stream's declared field order, decoded frame flags, and the heuristic FFmpeg IDet image-pattern counts. The optional conversion is conservative: explicit parity + mode, full source/output decoded frame timing/flag checks, original file SHA-256 unchanged, and exact decoded audio checks after stream copy.

## Quick start

Requires Python 3.10+, FFmpeg/ffprobe on PATH with showinfo, idet, bwdif, FFV1 and standard PCM decoders/encoders. No other Python dependencies. Extract the source ZIP and open a terminal in it.

```sh
python -m frameinterlace --version
python -m frameinterlace inspect "/local/media/clip.mxf"
python -m frameinterlace detect "/local/media/clip.mxf" --video-stream 0 --max-frames 500 --json "/local/reports/evidence.json"
```

Select the **actual global video stream index** from inspect. Do not assume 0. Detect defaults to the first 500 decoded/emitted video frames, with configurable 1–10,000; filter/decode lookahead may observe additional frames and actual observed IDet and showinfo counts are exported. The original SHA-256 is measured before and after analysis, so even bounded detection reads the whole source byte stream for integrity. Report JSON is optional, exclusively created without overwrite. No output video in inspect/detect.

If the source is suitable, you choose **explicit** parity `tff` (top-field-first) or `bff` (bottom-field-first), and the mode:

```sh
python -m frameinterlace deinterlace "/local/media/clip.mxf" --video-stream 0 --parity tff --mode single --output "/local/review/clip-progressive.mkv"
python -m frameinterlace deinterlace "/local/media/clip.mxf" --video-stream 0 --parity tff --mode bob --output "/local/review/clip-bob.mkv"
```

Windows replace `python` with `py -3` if needed and use actual drive-letter paths. Output directories must exist; new output must have .mkv extension. Each verified conversion has a `OUTPUT.mkv.frameinterlace.json` verification sidecar. Exit 0 means inspection/detection completed or output passed the defined technical checks; exit 2 = HOLD/invalid input/unsupported/mismatch/unsafe publication; exit 130 = interrupted (if publication already began, a held partial publication is reported instead).

## Interpreting evidence

Keep declared `field_order`, decoded per-picture top/bottom/progressive flags and IDet estimates separate. The report exposes raw single-frame and multi-frame TFF/BFF/progressive/undetermined counts and repeated-field counts. The simple **sample indication** is given only when at least ten multi-frame classifications were observed and at least 80% of all classifications (including undetermined) agree. Otherwise it is insufficient or mixed/undetermined. This heuristic is **not a proof** of field order or telecine, and is never used to auto-select parity. Static areas, animation, repetitive or compressed patterns, edits, PsF, soft/hard telecine, hybrid and mixed-cadence footage can mislead IDet. The sampled beginning may differ from later shots.

This conservative first release will only convert when every decoded source frame is interlaced, has a consistent field flag matching the explicitly selected parity, has repeat_pict = 0, constant resolution/pixel format, and strictly increasing PTS matching constant declared cadence within the source timebase tick. Progressive flags despite apparent combing, mixed/intermittent parity, VFR, telecine/repeated pictures, conflicting/unknown flags, or unverifiable timing are held. Visual review of the source is still necessary; flags may be wrong. A differently flagged source is not fixed by override in v0.1.0.

## Modes and output verification

- **Single-rate**: BWDIF `send_frame`, one progressive reconstructed picture per interlaced input frame, nominal original frame rate; e.g. 25→25 fps.
- **Bob / double-rate**: BWDIF `send_field`, two progressive reconstructed pictures per interlaced input frame, nominal twice original frame rate; e.g. 25→50 fps or 30000/1001→60000/1001.
- BWDIF reconstructs missing lines and changes the video by design. FFV1 losslessly stores those reconstructed pictures in a new Matroska file; this is not a bit-identical version of the original fields and not generic conversion to a delivery codec.
- No frame-rate resampling by an FPS filter; timestamps use passthrough and an explicitly chosen encoder timebase. Every decoded output picture must be progressive with correct dimensions/pixel format and expected count. Every output presentation timestamp is checked against the exact nominal cadence beginning with the source's first decoded timestamp, with an explicitly documented tolerance of one source plus one output timebase tick (Matroska generally exposes 1 ms ticks). The output frame duration and source/output presentation end are checked; missing last-frame duration is held rather than guessed. Missing intermediate per-frame duration metadata is counted; decoded timestamps must still meet cadence.
- Due to integer-nanosecond default-duration representation in Matroska, declared rate metadata may be an extremely close but different rational (e.g. 19001/317 versus 60000/1001). The report separates exact nominal expected rate from actual declared rational, allowing at most **1 ppm** nominal-rate relative difference while still verifying all actual PTS. This is not bit-identical timestamp certification.
- Known source sample-aspect ratio, color tags and chroma location are checked for retention when present. Unsupported output codec/pixel format/muxer behavior is held. Technical checks do not prove subjective visual reconstruction quality, absence of combing, or mastering quality.

## Audio verification

All source audio streams are copied separately in source order (no mix, gain, resample, invented audio or re-encoding). Audio codec/rate/channel count/layout and decoded sample format must match. Each stream is independently decoded to canonical packed little-endian native PCM for SHA-256 and exact byte/sample-count comparison; supported underlying formats unsigned 8-bit, signed 16/32-bit and float32/64. Signed 24-bit decoder samples compare in the signed-32 representation. Dynamic/unknown unsupported formats hold. Verify **every decoded audio frame's** sample count, absolute PTS within one source+output tick, and total decoded frames; if packet remux changes boundaries or timestamps beyond tolerance it is held conservatively even if the sequence decodes identically. This compares decoded samples/timing, not compressed packet byte identity or all codec side data. Silent input stays silent. FrameInterlace never adds audio.

The source must contain precisely one video stream and optional audio streams only. A secondary video, subtitle, data stream, attachment, or attached picture is held rather than silently discarded. Arbitrary container/global metadata and chapters are deliberately omitted from the derived MKV; originals remain unchanged.

## Safety and limitations

- Explicit regular local file only; symlink/reparse-point ancestors, network URLs, playlist/concat manifests and unlisted demuxers refused. No automatic scan. Source stat is checked across phases, and SHA-256 verified before and after full analysis/conversion.
- Private isolated staging in destination directory; output and verification sidecar must be absent. Windows uses no-clobber rename; POSIX uses atomic hard-link creation. Unsupported no-clobber destination volume (some FAT/exFAT/network volumes on POSIX) holds safely. Full output SHA-256 is checked after publication. If a late sidecar collision interrupts pair publication after verified MKV appears, no final file is deleted or overwritten; staging is retained for manual recovery. Directory power-loss durability depends on filesystem.
- Not a malicious-filesystem sandbox or guarantee during concurrent edits. Source OS access timestamps may update through reads. No source edits, proprietary assets, visual generation, or destructive operations. Full frame inventories require memory proportional to decoded frame count, full decoding and source hashing can be slow for long clips, and lossless FFV1 can substantially increase storage.
- Initial functional CLI only, no GUI/installer, native Windows/macOS execution or hosted CI success asserted. Linux Python 3.12 + FFmpeg 7.1.6 tested. Windows/Linux CI configured for 3.10/3.12.

## Tests

```sh
python -m unittest discover -s tests -v
```

Actual short synthetic moving field patterns and silent/test-tone containers are created at test time. They exercise sampled TFF/BFF/progressive flags and heuristic IDet counts, explicit single-rate and bob including fractional-rate verification, every progressive flag/frame count/PTS, multiple copied audio streams and canonical hashes, timeline/audio mismatch holds, VFR/progressive/conflicting parity holds, output/sidecar collision handling and source unchanged SHA-256. No copyrighted music, user footage or private project files are included.

## Rights

Public availability alone does not grant an open-source license. No third-party software or private media/assets bundled. License and distribution terms remain with the project's owner.
