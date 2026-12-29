# Subtitles to Hebrew

Translate an existing subtitle file or an embedded video track into a Hebrew `.heb.srt` with [Codex](https://developers.openai.com/codex/). The skill preserves the timing of retained cues, checks who is speaking to whom, and formats Hebrew for right-to-left playback.

**Already have an SRT?** You only need Codex and [SKILL.md](SKILL.md). For video files such as MKV, Codex can extract an existing subtitle track with local media tools. No separate translation API or bundled scripts are required.

[Install](#installation) · [Try it](#quick-start) · [Examples](#usage-examples) · [Verify playback](#playback-and-troubleshooting)

## Installation

Choose one method.

### Ask Codex

Paste this prompt into Codex:

```text
$skill-installer Install https://github.com/bar2133/subtitles-to-hebrew
from the repository root (path ".") with the name subtitles-to-hebrew.
```

### Install manually

Download [SKILL.md](https://raw.githubusercontent.com/bar2133/subtitles-to-hebrew/main/SKILL.md) and save it in one of these locations:

| Scope | File location |
| --- | --- |
| All your projects | `~/.agents/skills/subtitles-to-hebrew/SKILL.md` |
| One repository | `.agents/skills/subtitles-to-hebrew/SKILL.md` under the project root |

On Windows, use your user profile folder in place of `~`. Keep the folder name and filename as shown. To verify installation, type `$` in Codex and look for `subtitles-to-hebrew`. If it doesn't appear, restart Codex. See the [official skills guide](https://learn.chatgpt.com/docs/build-skills) for discovery and configuration.

## Quick start

Open a folder containing your subtitles in Codex. Replace the example filename with yours and send this prompt:

```text
$subtitles-to-hebrew Translate "Night Train.en.srt" into Hebrew.
Save the result next to the source.
```

The result is **`Night Train.heb.srt`**. The original stays in place. If the output name is already taken by a different file, the skill chooses a versioned name unless you request replacement.

### What changes in translation?

Consider two lines in which someone asks Noa a question and she replies. The Hebrew uses feminine forms for both the person addressed and the speaker. The name, acronym and time keep their original spelling and order.

| Source | Hebrew |
| --- | --- |
| Are you ready, Noa? | <span dir="rtl">את מוכנה, Noa?</span> |
| Yes, I'm ready. Did the FBI call at 08:30? | <span dir="rtl">כן, אני מוכנה. התקשרו מה־FBI ב־08:30?</span> |

## Usage examples

**Extract from an MKV**

```text
$subtitles-to-hebrew Translate the full Japanese track in "Night Train.mkv".
Use the SDH track for speaker clues. Include any signs that appear only
in the forced track. Save the Hebrew SRT beside the video.
```

**Keep accessible captions**

```text
$subtitles-to-hebrew Translate "Episode 03.en.sdh.srt" in accessibility mode.
Keep speaker labels, sound effects and music cues.
```

**Customize name handling**

```text
$subtitles-to-hebrew Translate "Interview.es.srt". Write people's names in
Hebrew, but keep organization names, acronyms and product codes unchanged.
```

**Review an existing translation without editing it**

```text
$subtitles-to-hebrew Compare "Episode 03.heb.srt" with "Episode 03.en.srt".
Report gender errors, missing dialogue, timing differences and RTL issues
by cue number. Do not modify either file.
```

## Features

| Pass | What the skill checks |
| --- | --- |
| 1. Source and characters | Selects the requested track or looks for a complete original-language track. Aligns alternate captions by time and dialogue, accounting for split cues. |
| 2. Translation | Reads across cue boundaries, handles multilingual exchanges and maintains a glossary. Preserves names, acronyms and identifiers by default. Saves progress for long jobs. |
| 3. Editorial review | Compares each cue with the source, checks gender and number, resolves idioms and flags accidental omissions or repetitions. Reviews cues above 20 visible characters per second. |
| 4. Playback checks | Reopens the saved file and checks timing, numbering, italics, line breaks, UTF-8 encoding and right-to-left marks. Reports unresolved issues and any checks that could not run. |

**Dialogue mode** is the default. It includes speech, meaningful on-screen text and subtitled lyrics, and omits sound-only cues. **Accessibility mode** also keeps available speaker labels and sound descriptions. These choices can change the cue count while retaining the source timing for each included cue.

## Input requirements

| Source | What you need |
| --- | --- |
| Standalone SRT | A readable subtitle file. No media tools are required for text translation. |
| Embedded text track | [FFmpeg and ffprobe](https://ffmpeg.org/download.html) or equivalent local tools that support the container and codec. |
| WebVTT, ASS or other text formats | A compatible reader. Some positioning and styling cannot be represented in SRT. |
| Image subtitles such as PGS or VobSub | Local OCR with support for the source script. Check recognized names, numbers and timing. |

This workflow starts with timed subtitles. If the video contains only audio and video streams, provide a matching subtitle file or arrange transcription first.

## Playback and troubleshooting

Place the Hebrew file beside the video. For example:

```text
Night Train.mkv
Night Train.heb.srt
```

If your player doesn't load it automatically, select the SRT from the player's subtitle menu.

- **Misplaced punctuation or reversed names:** Choose UTF-8, automatic bidirectional text layout and a font covering Hebrew and the other scripts in the file. The skill writes a UTF-8 BOM and an invisible right-to-left mark (`U+200F`) at both ends of each displayed line.
- **Missing dialogue:** Check that the selected track contains the full conversation. A forced track may include only signs or selected foreign-language lines.
- **Timing drifts:** Confirm the subtitles match the same cut of the film or episode. The skill preserves source timing unless you request retiming.

A successful file check does not guarantee identical display in every player. The completion report distinguishes structural checks from visual playback tests.

## Privacy and research

For identifiable public titles, the skill can consult public cast and episode information to resolve character relationships and forms of address. To skip web research, include **“Use only the supplied files. Do not browse.”** in your prompt.

Extraction and file checks use local tools. Codex processes the subtitle text for translation. The skill instructs Codex to keep media, private paths and subtitle text out of external lookup and translation services unless you authorize sharing them.
