# podcast_transcript_splitter

A Claude Code skill that turns raw, messy transcripts into cleanly labeled speaker turns.

## Why it exists

Raw podcast and interview transcripts are walls of text — unlabeled blobs, `>>` chevrons, partial names, timestamps, and `[inaudible]` tags scattered throughout. Cleaning them by hand is tedious. This skill gives Claude the right instructions to do it correctly: ask for speaker count upfront, never reorder content, and stay conservative about splitting speakers.

## What it does

- Identifies who said what using names, role signals, and turn-taking patterns
- Labels each turn with bold speaker names (`**Host:**`, `**Guest:**`, or real names if detectable)
- Strips timestamps, music tags, and transcription artifacts
- Preserves natural speech — this is cleanup, not copy-editing

## How to use

1. Install the skill in Claude Code
2. Paste a transcript into the chat — Claude will recognize it and invoke the skill automatically
3. Claude will ask how many speakers are in the conversation, then return the cleaned output

Works with podcasts, interviews, meeting recordings, and any conversational text.

## Install

Download `SKILL.md` and add it to your Claude Code skills directory, or install via the Claude Code skill marketplace.
