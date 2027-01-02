# Subtitles to Hebrew — AI translation for SRT and MKV

**English** · [עברית — תרגום כתוביות לעברית](README.he.md)

Translate an SRT file or an embedded MKV subtitle track from any language into natural Hebrew. **`subtitles-to-hebrew`** is an AI agent skill for Claude Code, Codex and other assistants that can read the full skill folder. It produces a separate `.heb.srt` file, keeps the original timing of each retained subtitle and applies right-to-left (RTL) formatting.

<p lang="he" dir="rtl">תרגום כתוביות מאנגלית ומשפות נוספות לעברית, מקובץ SRT או מרצועת כתוביות בתוך סרט MKV. התרגום נשמר בקובץ נפרד עם התזמון המקורי ותמיכה בכתיבה מימין לשמאל. <a href="README.he.md">להוראות התקנה ולדוגמאות בעברית</a></p>

The assistant uses surrounding dialogue to decide who is speaking and who is being addressed. That matters in Hebrew: “Are you ready?” can be <strong lang="he" dir="rtl">את מוכנה?</strong> or <strong lang="he" dir="rtl">אתה מוכן?</strong> It also checks punctuation around Latin abbreviations and numbers, such as `FBI` and `08:30`.

The package contains [SKILL.md](SKILL.md) and five required Markdown references. No scripts are bundled, and no translation API is required. Local tool requirements depend on the [input format](#input-requirements).

[Install](#installation) · [Try it](#quick-start) · [Examples](#usage-examples) · [Quality checks](#quality-checks) · [Verify playback](#playback-and-troubleshooting)

## Installation

**Install the whole folder.** Downloading only `SKILL.md` leaves the workflow incomplete. If you installed the old single-file version, back up any local edits and replace the entry point and the entire `references/` folder together, using the same release. Avoid a second copy in another skills directory.

### Any LLM tool

1. [Download the repository ZIP](https://github.com/bar2133/subtitles-to-hebrew/archive/refs/heads/main.zip) and unpack it. Rename the extracted `subtitles-to-hebrew-main` folder to `subtitles-to-hebrew`.
2. Move that folder into your tool’s skills directory or import it with its skill manager. Check that `SKILL.md` and `references/` are directly inside it, with no extra directory level.
3. Select `subtitles-to-hebrew`. If your tool cannot follow links to local files, attach all six files below together, keeping their names. Start with `SKILL.md`. The two READMEs are documentation only.

| Required file | When it is used |
| --- | --- |
| [SKILL.md](SKILL.md) | Entry point, MKV stop rule, workflow and delivery |
| [source-analysis.md](references/source-analysis.md) | Pass 1: track selection, timing, cast and cue mapping |
| [translation.md](references/translation.md) | Pass 2: Hebrew phrasing, names, identifiers and continuity |
| [editorial-review.md](references/editorial-review.md) | Pass 3: two reviews of every cue |
| [rtl-formatting.md](references/rtl-formatting.md) | Pass 4: Unicode direction, italics and mixed scripts |
| [validation.md](references/validation.md) | Pass 4: file checks, corrections and retesting |

If a required file is missing, the assistant stops and names it. A text-only chat can review wording, but verified output requires local file checks and an independent reviewer. See [Quality checks](#quality-checks).

<details>
<summary>Claude Code</summary>

For a fresh personal install on macOS or Linux with Git:

<div dir="ltr">

```sh
git clone --depth 1 https://github.com/bar2133/subtitles-to-hebrew.git "$HOME/.claude/skills/subtitles-to-hebrew"
```

</div>

For one project, use `.claude/skills/subtitles-to-hebrew` under the project root instead. If you installed with Git, update from inside that folder with `git pull --ff-only`. For a previous manual or single-file install, follow the ZIP upgrade instructions above. Check `/skills`, then try:

```text
/subtitles-to-hebrew Translate "Night Train.en.srt" into Hebrew.
```

See the [Claude Code skills guide](https://code.claude.com/docs/en/skills).

</details>

<details>
<summary>Codex</summary>

Paste this prompt into Codex:

```text
$skill-installer Install https://github.com/bar2133/subtitles-to-hebrew
from the repository root (path ".") with the name subtitles-to-hebrew.
Include SKILL.md and the complete references/ directory.
```

For manual installation, put the complete folder in one of these locations:

| Scope | Skill directory |
| --- | --- |
| All your projects | `~/.agents/skills/subtitles-to-hebrew/` |
| One repository | `.agents/skills/subtitles-to-hebrew/` under the project root |

On Windows, use your user profile folder in place of `~`. Type `$` in Codex to look for `subtitles-to-hebrew`. If it doesn't appear, restart Codex. See the [Codex skills guide](https://learn.chatgpt.com/docs/build-skills).

</details>

## Quick start

### How do I translate an English SRT file into Hebrew?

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

### How do I translate subtitles embedded in an MKV?

Give the assistant the video and specify the source language if it has several subtitle tracks. It skips any MKV that already contains Hebrew subtitles. If the video has no subtitles, you'll need a timed transcript first.

```text
Translate the full Japanese track in "Night Train.mkv".
Use the SDH track for speaker clues. Include any signs that appear only
in the forced track. Save the Hebrew SRT beside the video.
```

### Keep accessible captions

```text
Translate "Episode 03.en.sdh.srt" in accessibility mode.
Keep speaker labels, sound effects and music cues.
```

### Customize name handling

```text
Translate "Interview.es.srt" into Hebrew. For this interview, keep
the guests' names in Spanish to match the on-screen credits.
```

### Translate overlapping speech and signs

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
