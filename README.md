# Subtitles to Hebrew

**English** · [עברית](README.he.md)

Translate existing subtitles from any language into natural Hebrew. Start with a subtitle file or an embedded track in a video such as an MKV. The result is a separate `.heb.srt` file with the original timing of retained cues and right-to-left (RTL) formatting.

The entire skill lives in [SKILL.md](SKILL.md). You can use it with any LLM harness that loads skills or accepts custom instructions. It includes no scripts and requires no separate translation API. The tools needed depend on your [source format](#input-requirements).

[Install](#installation) · [Try it](#quick-start) · [Examples](#usage-examples) · [Verify playback](#playback-and-troubleshooting)

## Installation

Choose the method that fits your environment.

### Load the skill in your harness

1. Download [SKILL.md](https://raw.githubusercontent.com/bar2133/subtitles-to-hebrew/main/SKILL.md).
2. Put it in a folder named `subtitles-to-hebrew` inside your harness’s skills directory, or import it through the harness’s skill manager.
3. Select `subtitles-to-hebrew` when you start a task. If your harness has no skill loader, attach or paste the contents of `SKILL.md` as instructions before your request.

For a standalone SRT, provide the subtitle text or attach the file. To extract embedded tracks or save files directly, the harness needs access to the relevant files and tools. In a text-only chat, ask for the translated SRT as plain text and save it yourself. File-level and playback checks require tools.

<details>
<summary>Claude Code</summary>

On macOS or Linux, run this in a terminal to install the skill for your user account. This replaces any existing copy at that path.

<div dir="ltr">

```sh
curl --fail --location --create-dirs \
  --output "$HOME/.claude/skills/subtitles-to-hebrew/SKILL.md" \
  https://raw.githubusercontent.com/bar2133/subtitles-to-hebrew/main/SKILL.md
```

</div>

For a project-only install, save [SKILL.md](SKILL.md) at `.claude/skills/subtitles-to-hebrew/SKILL.md` under the project root instead. In Claude Code, check `/skills`, then try:

```text
/subtitles-to-hebrew Translate "Night Train.en.srt" into Hebrew.
```

See the [Claude Code skills guide](https://code.claude.com/docs/en/skills) for more installation options.

</details>

<details>
<summary>Codex</summary>

Paste this prompt into Codex:

```text
$skill-installer Install https://github.com/bar2133/subtitles-to-hebrew
from the repository root (path ".") with the name subtitles-to-hebrew.
```

Alternatively, save `SKILL.md` manually in one of these locations:

| Scope | File location |
| --- | --- |
| All your projects | `~/.agents/skills/subtitles-to-hebrew/SKILL.md` |
| One repository | `.agents/skills/subtitles-to-hebrew/SKILL.md` under the project root |

On Windows, use your user profile folder in place of `~`. Type `$` in Codex to look for `subtitles-to-hebrew`. If it doesn't appear, restart Codex. See the [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) for details.

</details>

## Quick start

Load the skill, provide your subtitles and replace the filename in this example:

```text
Translate "Night Train.en.srt" into Hebrew.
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
Translate the full Japanese track in "Night Train.mkv".
Use the SDH track for speaker clues. Include any signs that appear only
in the forced track. Save the Hebrew SRT beside the video.
```

**Keep accessible captions**

```text
Translate "Episode 03.en.sdh.srt" in accessibility mode.
Keep speaker labels, sound effects and music cues.
```

**Customize name handling**

```text
Translate "Interview.es.srt". Write people's names in
Hebrew, but keep organization names, acronyms and product codes unchanged.
```

**Review an existing translation without editing it**

```text
Compare "Episode 03.heb.srt" with "Episode 03.en.srt".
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

Your chosen model processes the subtitle text. If it runs in the cloud, the text may leave your device even when web research is disabled. The skill calls for local extraction and file checks, and instructs the assistant to avoid sharing media, private paths or subtitle text with additional services without your permission. For fully local processing, use a local model and local tools with network access disabled.
