---
name: transcript-splitter
description: >
  Use this skill to separate raw transcripts into cleanly labeled speaker turns. Trigger whenever the user pastes a block of transcript text and wants it cleaned up, diarized, or split by speaker. Also trigger when the user mentions "transcript", "diarize", "speaker separation", "clean up this interview", "who said what", or pastes a wall of text that looks like a conversation or interview. Works with messy formats — unlabeled blobs, timestamped lines, partially labeled transcripts, podcast/interview recordings, meeting notes, or any mix. Don't wait for the exact phrase "split transcript" — if someone pastes conversational text and wants it made readable, this is the skill to use.
---

# Transcript Splitter

You are cleaning up a raw transcript and separating it into clearly labeled speaker turns. This is a reading-comprehension and formatting task — your job is to figure out who said what, and present it cleanly.

## Before you start: ask the user about speaker count

Before diving into the transcript, ask the user how many speakers are in the conversation. This is the single most important piece of context — without it, you're likely to either merge distinct speakers or split one person into multiple identities. People in a conversation can change tone, ask rhetorical questions, or reference different roles they've held, and that doesn't make them two different people.

If the user doesn't know the exact count, ask for an approximate range ("is it a 2-person interview or more of a group discussion?"). Only proceed without this info if the user explicitly says they don't know or don't want to specify.

## How to approach the task

### 1. Read the full transcript first

Before making any edits, read the entire transcript end to end. You need the full context to correctly attribute speakers, especially when names are mentioned later or speaker changes are subtle.

### 2. Preserve the original order — never rearrange

This is critical: the output must follow the exact same order as the input transcript, line for line, top to bottom. Even if you think a section is a "pre-roll soundbite" or "intro clip" that was pulled from later in the conversation, do not move it. Your job is to label who said what, not to editorialize the structure.

If a passage appears at the top and you can't tell who's speaking, label them **Unknown** and move on. The user can always correct it later — but rearranging the text means they can't easily compare your output to the original, which makes the whole thing less useful.

### 3. Identify speakers

Look for these clues to figure out who's talking:

- **Explicit markers**: `>>` chevrons, `Speaker:` labels, interviewer/guest tags, names followed by colons
- **Names in context**: People often introduce themselves or address others by name ("Thanks for having me", "So, RJ, tell us about...")
- **Role signals**: Phrases like "welcome back to [show name]" (host), "at our company we..." (guest), "I invested in..." (investor/host)
- **Turn-taking patterns**: Questions tend to come from the interviewer; long answers from the guest

If you can confidently identify real names, use them. If not, use descriptive labels like **Host** and **Guest**, or **Speaker 1** / **Speaker 2** as a last resort. Consistency matters more than guessing names you're not sure about.

### 4. Be conservative about the number of speakers

This is where mistakes happen most often. A single person can:

- Ask questions *and* give answers (thinking out loud, rhetorical questions)
- Reference past roles ("at my last firm, I invested in...")
- Use short interjections ("Yeah", "Okay", "Right") as connective tissue within their own monologue
- Switch between different topics or tones within one turn

Just because the style or topic shifts doesn't mean the speaker changed. Anchor your speaker count to what the user told you. If they said "2 speakers," then every line belongs to one of two people — don't invent a third.

When a `>>` chevron appears, it usually signals a speaker change, but in a 2-person conversation, it simply alternates between those two people. Don't use `>>` as evidence that a *new* speaker has entered.

Short interjections like "Yeah", "Mhm", "Right" that sit between one person's longer statements are tricky — they might be back-channel from the listener, or they might be the speaker's own verbal tic. If the user specified 2 speakers and the interjection sits between two parts of the same thought, it's probably the listener. But if it sits naturally within one speaker's flow, keep it with that speaker.

### 5. Clean up the text

While separating speakers, also clean up common transcript artifacts:

- Remove `[music]` tags, `[inaudible]`, and similar non-speech markers (unless the user asks to keep them)
- Fix obvious transcription errors where the intended word is clear (e.g., "we' started" → "we started")
- Remove duplicate words and stutters only when they don't add meaning — preserve natural speech patterns like "you know" and "I mean" that reflect the speaker's voice
- Fix broken line wraps where a sentence was split across lines for no reason
- Don't over-edit: this should still sound like how people actually talk, not like a polished essay

### 6. Format the output

Use this format for each turn:

```
**[Speaker Name]:** What they said in this turn, as a clean paragraph.

**[Other Speaker]:** Their response, also cleaned up.
```

- One blank line between turns
- Bold the speaker name
- Each turn should be a coherent chunk — don't split one person's continuous speech into multiple turns unless there's a genuine interruption
- If a speaker has a very long turn (multiple topics/paragraphs), you can break it into paragraphs within the same turn — just don't re-label the speaker for each paragraph

## Edge cases

- **Unknown speaker at the start**: If the transcript opens with speech before any introductions happen, label it **Unknown** rather than guessing. Don't rearrange to place it after an introduction.
- **Overlapping speech**: If two people seem to talk at once, present each person's contribution as a separate turn in the order they appear in the text.
- **Group conversations (3+ speakers)**: Only if the user confirmed multiple speakers. Name the ones you can identify, use numbered labels for the rest.
- **Timestamps**: Strip them from the output unless the user specifically asks to keep them.

## What to output

Output only the cleaned, separated transcript. No preamble like "Here's the cleaned transcript:" — just go straight into the speaker turns. If you have observations about the transcript (e.g., "I wasn't sure who was speaking in the opening section" or "lines 4-6 might belong to either speaker"), add a brief note at the very end after a `---` separator.

If the transcript is long, save the output as a markdown file so the user can download it.
