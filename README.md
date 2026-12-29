# Subtitles to Hebrew

**English** · [עברית](README.he.md)

Translate existing subtitles from any language into natural Hebrew. Start with a subtitle file or an embedded track in a video such as an MKV. The result is a separate `.heb.srt` file with the original timing of retained cues and right-to-left (RTL) formatting.

The entire skill lives in [SKILL.md](SKILL.md). You can use it with any LLM harness that loads skills or accepts custom instructions. It includes no scripts and requires no separate translation API. The tools needed depend on your [source format](#input-requirements).

[Install](#installation) · [Try it](#quick-start) · [Examples](#usage-examples) · [Quality checks](#quality-checks) · [Verify playback](#playback-and-troubleshooting)

## Installation

Choose the method that fits your environment.

### Load the skill in your harness

1. Download [SKILL.md](https://raw.githubusercontent.com/bar2133/subtitles-to-hebrew/main/SKILL.md).
2. Put it in a folder named `subtitles-to-hebrew` inside your harness’s skills directory, or import it through the harness’s skill manager.
3. Select `subtitles-to-hebrew` when you start a task. If your harness has no skill loader, attach or paste the contents of `SKILL.md` as instructions before your request.

For a standalone SRT, paste the subtitle text or attach the file. A text-only chat can help review wording but cannot verify a saved file. A verified result requires access to local file checks and a separate reviewer. See [Quality checks](#quality-checks).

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

The result is **`Night Train.heb.srt`**. The original stays in place. If the output name is already taken by a file, the skill chooses a versioned name unless you request replacement.

### What changes in translation?

Someone asks Noa a question and she replies. The Hebrew uses feminine forms in both lines, writes her name as נועה and keeps `FBI` and `08:30` intact.

| Source | Hebrew |
| --- | --- |
| Are you ready, Noa? | <span dir="rtl">את מוכנה, נועה?</span> |
| Yes, I'm ready. Did the FBI call at 08:30? | <span dir="rtl">כן, אני מוכנה. התקשרו מה־FBI ב־08:30?</span> |

### Names and abbreviations

The skill keeps a glossary so each name is spelled consistently throughout the subtitles.

| Category | Default | Examples |
| --- | --- | --- |
| People | Use the established Hebrew spelling or transliterate by pronunciation. | Noa → נועה, Daniel → דניאל |
| Places | Use conventional Hebrew names. Otherwise transliterate by pronunciation. | New York → ניו יורק, United States → ארצות הברית |
| Organizations and abbreviations | Use a widely accepted Hebrew equivalent when available. Otherwise keep the original spelling. | United Nations → האו״ם, while `FBI`, `CIA` and `BMW` stay unchanged |
| Technical identifiers and model numbers | Preserve every character, including case and punctuation. | `X-42` stays `X-42` |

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
Translate "Interview.es.srt" into Hebrew. For this interview, keep
the guests' names in Spanish to match the on-screen credits.
```

**Translate overlapping speech and signs**

```text
Translate "Station.en.srt" into Hebrew. When a sign appears during
a conversation, keep both the sign and the spoken exchange.
Preserve each cue’s original start and end times.
```

## Features

| Pass | What the skill checks |
| --- | --- |
| 1. Source and characters | Selects the source track, researches characters and maps individual speakers, replies and signs. Checks for offsets, drift and different cuts when matching media or source tracks are available. |
| 2. Translation | Reads across cue boundaries, handles multilingual exchanges and tracks Hebrew name spellings in a glossary. Saves progress for long jobs. |
| 3. Editorial review | Two reviews check every source fragment, exclusion and addition. The second reviewer works independently, without seeing the first verdict. |
| 4. Validation and delivery | Runs local checks on the saved SRT, inspects rendered samples when possible and fixes issues before releasing the file. |

**Dialogue mode** is the default. It includes speech, meaningful on-screen text and subtitled lyrics, and omits sound-only cues. **Accessibility mode** also keeps available speaker labels and sound descriptions. These choices can change the cue count while retaining the source timing for each included cue.

The SRT uses no visible square brackets. Dialogue mode drops annotations while preserving the words spoken alongside them. Accessibility mode uses colons for speakers and parentheses for sound descriptions.

**Each retained cue stays separate**, even if a sentence spans several cues. Only line breaks within a cue may change. When available, the assistant checks matching source-language tracks, audio and frames for missing speech, ambiguous speakers and on-screen signs. It verifies each addition against the scene. A sound-effect label alone does not rule out speech.

## Quality checks

The skill gives instructions to your assistant. It does not run tests by itself. For a verified translation, the assistant must:

1. **Review meaning twice.** Account for every turn, interruption, meaningful repetition and sign. Matching timestamps alone can hide a missing reply. Verify who did what to whom, gender, negation, conditions, quantities, units and terminology. For example, “tried to open” must not become “opened.” The second review requires a separate, authorized reviewer with fresh context.
2. **Run local checks on the saved file.** Generate checks at runtime and test them on good and deliberately damaged samples. Compare the output with the source map for coverage, exact timing and preserved identifiers. Check SRT structure, tags, UTF-8 with a single BOM, and both RTL marks on every displayed line. No extra scripts are installed or distributed.
3. **Check reading speed and direction.** Aim for two lines or fewer, about 40 visible characters per line and at most 15–17 characters per second (CPS). Review any cue over two lines, 40 characters per line or 20 CPS. Where possible, render mixed Hebrew and Latin text in plain and italic lines under both default and automatic bidirectional layout. For italic Hebrew, invisible RTL controls sit inside the italic tags and keep the punctuation and speaker dash with the text.
4. **Fix and retest.** Check corrected passages and their neighbors against the source in both reviews. Repeat all saved-file checks, reading-speed measurements and relevant rendering tests.

**The only translation output is a verified Hebrew SRT per video.** Validation stays internal. If a required check fails or cannot run, the assistant withholds that file and explains what is needed. Other verified files in a batch can still be delivered.

## Input requirements

**MKV check:** If an MKV already contains Hebrew subtitles, even a forced-only or image-based track, the assistant reports the filename and track ID and skips that video without writing an SRT. Other batch items continue. This check does not apply to standalone subtitle files.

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

A successful file check does not guarantee identical display in every player. Structural checks, rendered samples and actual playback on your device are separate tests.

## Privacy and research

For identifiable public titles, the skill can consult public cast and episode information to resolve character relationships and forms of address. To skip web research, include **“Use only the supplied files. Do not browse.”** in your prompt.

Your chosen model processes the subtitle text. If it runs in the cloud, the text may leave your device even when web research is disabled. The skill calls for local extraction and file checks, and instructs the assistant to avoid sharing media, private paths or subtitle text with additional services without your permission. For fully local processing, use a local model and local tools with network access disabled.
