# Hero weekday video rotation roadmap

**Project:** Noor Media Solution  
**Status:** Proposed  
**Scope:** Small hero-section enhancement. Existing page remains visually familiar.

## Product idea

Replace the current four-image hero rotation with seven short background videos. Each video represents one weekday. On page load, the visitor's local weekday determines the first video in the rotation. The remaining six videos follow in weekday order. Rotation continues from Monday through Sunday and repeats forever.

Example: a visitor arriving on Thursday starts with Thursday's video, then sees Friday, Saturday, Sunday, Monday, Tuesday, and Wednesday before the cycle repeats.

The change should feel like a small daily variation. Hero text, navigation, buttons, overlay, and page structure stay unchanged.

## Weekday-to-video map

| Day | Key | Suggested file | Meaning |
|---|---|---|---|
| Monday | `monday` | `hero-monday.mp4` | Fresh week / preparation |
| Tuesday | `tuesday` | `hero-tuesday.mp4` | Craft / detail |
| Wednesday | `wednesday` | `hero-wednesday.mp4` | Team / collaboration |
| Thursday | `thursday` | `hero-thursday.mp4` | Event energy |
| Friday | `friday` | `hero-friday.mp4` | Celebration |
| Saturday | `saturday` | `hero-saturday.mp4` | Weddings / live moments |
| Sunday | `sunday` | `hero-sunday.mp4` | Memories / calm closing |

Final video themes and filenames can change after the media team selects footage. Keep one stable key per weekday so content can be replaced without changing rotation logic.

## Technical plan

### Phase 1 — Media preparation

1. Select seven licensed Noor Media clips.
2. Trim each clip to a short hero loop with a strong opening and no visible hard cut.
3. Export web-ready MP4 files using H.264, muted audio, and a consistent aspect ratio.
4. Add a lightweight poster image for every video.
5. Keep a compressed mobile version if desktop files are too large.

Recommended starting target: 8–15 seconds per clip, 1920×1080 desktop video, and a smaller mobile variant after performance testing.

### Phase 2 — Hero markup

1. Replace CSS `background-image` hero slides with seven `<video>` elements.
2. Give every video `muted`, `playsinline`, `preload="metadata"`, and `aria-hidden="true"`.
3. Use poster images so the hero remains attractive before video data is ready.
4. Keep the existing dark overlay above videos and below hero content.
5. Keep the current text content and navigation unchanged.

### Phase 3 — Weekday rotation logic

1. Read the visitor's local day with `new Date().getDay()`.
2. Store videos in Sunday-first JavaScript order because browser day index uses Sunday as `0`.
3. Rotate the array so the visitor's current day becomes index `0`.
4. Activate that video on first load.
5. Play each video in order. When one ends, pause and reset it, then play the next video.
6. Loop from the last video back to the first.
7. Use one active video at a time to reduce CPU, memory, and network use.
8. Handle autoplay rejection without breaking the page. Show the poster frame and preserve the normal hero experience.

The rotation should be event-driven with the video's `ended` event. Do not use a fixed five-second timer because clip lengths may differ.

### Phase 4 — Accessibility and fallback

1. Respect `prefers-reduced-motion` by showing the current day's poster image without automatic video rotation.
2. Keep all important text outside video elements.
3. Ensure contrast remains readable over every clip.
4. Provide a static image fallback for browsers that cannot play the video format.
5. Do not depend on audio; hero videos remain muted.

### Phase 5 — Performance and deployment

1. Load the current day's video first.
2. Preload only the next video after the first video starts.
3. Lazy-load later videos as rotation approaches them.
4. Confirm total initial page weight stays acceptable on mobile networks.
5. Use cache-friendly filenames and verify cPanel serves correct MIME types.
6. Deploy through the connected GitHub-to-cPanel workflow after testing.

## Acceptance criteria

- Seven weekday videos exist and map to stable weekday keys.
- A visitor in each local weekday starts on that weekday's video.
- Rotation order follows the week and repeats continuously.
- Each clip starts automatically when allowed, stays muted, and plays inline.
- Only one video plays at a time.
- Existing hero text, overlay, buttons, and navigation remain unchanged.
- Poster fallback works before video load and when autoplay is blocked.
- Reduced-motion visitors receive a static hero experience.
- Hero remains usable on mobile, slow connections, and browsers without video support.
- No console errors occur during initial load or during multiple rotation cycles.

## Test matrix

- Test all seven simulated local weekdays.
- Test first visit with empty cache and repeat visit with warm cache.
- Test Chrome, Safari, Firefox, and mobile browsers.
- Test desktop, narrow mobile, and slow network throttling.
- Test autoplay blocked, video load failure, and unsupported format.
- Test `prefers-reduced-motion: reduce`.
- Test rotation through at least two complete weekly cycles.

## Open decisions before implementation

- Final seven video files and poster images.
- Whether videos live in `asset/hero/` or a CDN.
- Maximum clip duration and file-size budget.
- Whether weekday rotation should use the visitor's local timezone or Pakistan Standard Time.
- Whether a small day label should appear in the hero. Default: no label, to keep the change subtle.

## Suggested implementation order

1. Approve media list and file budget.
2. Add seven videos and posters.
3. Refactor hero markup while preserving existing content.
4. Add weekday ordering and `ended`-event rotation.
5. Add fallback and reduced-motion behavior.
6. Test across the matrix above.
7. Deploy to cPanel through the connected GitHub repository.
8. Monitor load time, playback failures, and mobile behavior.
