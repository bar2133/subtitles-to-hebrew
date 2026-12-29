# Pass 1 — Source analysis

For MKVs, complete the embedded-Hebrew check in the entry point first. Apply this pass separately to each eligible input.

## Check inputs and capabilities

- **Standalone SRT:** read directly. No media tools are required for ordinary text. For VTT, ASS or other formats use a compatible local reader. Retain meaningful styling, placement context and timing where representable. Flag unavoidable SRT conversion losses.
- **Embedded track:** inspect the container and matching source-language subtitle files. Check locally for a probe and extractor such as ffprobe and ffmpeg or an equivalent pair. Use the available tool's own track identifiers. With FFmpeg, map the actual absolute stream index from ffprobe, not its ordinal among subtitle streams. Preserve the playback time base and offsets.
- Use native path handling or separate process arguments. Preserve Unicode, punctuation and whitespace, including spaces immediately before extensions. Avoid shell interpolation, hardcoded directories and platform-specific assumptions. Check that the selected tool supports the actual codec or operation. If a tool is missing, try an available equivalent or matching source-language file. If blocked, identify the missing capability and smallest useful input, such as an exported SRT.
- For image-based subtitles such as PGS or VobSub, use available local OCR configured for the source script and check recognition, timing, names and numbers. If no usable timed source exists, explain the limitation before expanding to transcription, external processing or software installation.

## Verify and map cues

- Inspect the raw source before conversion. Honor a recognized encoding BOM, otherwise try strict UTF-8, then a plausible encoding for the source script. Verify readable samples. Reject lossy decoding, replacement characters and double conversion.
- Work on a copy. Normalize unambiguous defects such as line endings, missing or duplicate sequence numbers and clear decimal separators. Preserve the original position and raw timing. Check malformed blocks, nonpositive durations, implausible end times, gaps, overlaps and drift against media duration when known. Never silently drop dialogue or guess missing times. For ambiguous damage, isolate affected positions, continue verifiable work and label incomplete results clearly.
- Honor explicit track selection. Otherwise choose a complete track in the original spoken language. Check title, language, disposition, codec and actual content at the beginning, middle and end. Distinguish commentary, dubs, forced-only, partial and accessible tracks. If no usable timed source is available, ask for one.
- Map every primary cue by track and original position, retaining ID, time pair, text, line breaks, tags and speaker evidence. Within each cue, list distinct turns and meaningful fragments: statements, replies, interruptions, deliberate repeats, radio or background speech, language switches, signs and captioned lyrics. Include sound descriptions in accessibility mode. Two items at the same time are still two items.
- When available, align matching source-language SDH and forced tracks by time **and meaning**, allowing different segmentation. Check even unflagged source-language tracks for unique content. Compare the same spoken or visible events near the start, middle and end and around discontinuities. Distinguish a constant offset, progressive drift and a different cut. Never import misaligned timings or silently retime. With text alone, verify fidelity to source times, not playback sync.
- Investigate unmatched content, ambiguous speakers and suspicious sound-only labels using local audio and frames when available. A label does not prove silence. Add only unique, supported content at verified times. Record evidence for exclusions, standalone additions and inline supplements. Never invent dialogue or expand into full transcription.

## Establish context

- For identifiable public works, research public title metadata when browsing is available and permitted. Match release year, edition, season and episode. Consult official bios, episode guides and IMDb character or cast pages when available. Retain supporting links privately for any requested review. For private, unidentified or offline material use local context.
- Maintain a working cast list with names, aliases, roles, relationships, pronouns, forms of address and uncertainties. Prefer the actual scene, self-reference, source grammar, speaker labels and available audiovisual evidence. Never infer a character's gender solely from a name, performer or appearance. Respect deliberate ambiguity and the timing of reveals.
- Maintain a glossary for names, call signs, ranks, technical vocabulary, recurring phrases and callbacks. Reuse verified choices across related episodes or sequels when available.
