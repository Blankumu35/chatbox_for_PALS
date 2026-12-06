

<video src="https://github.com/Blankumu35/chatbox_for_PALS/raw/main/demo/pals-demo.mp4" poster="https://github.com/Blankumu35/chatbox_for_PALS/raw/main/demo/thumbnail.png" controls muted width="100%"></video>

**[Watch the demo (3 min, with voiceover and captions)](demo/pals-demo.mp4)** · [Captions (.srt)](demo/pals_captions.srt) · [Narration script](demo/pals_voiceover_script.txt)





# AI Worksheet Generation & Editing for PALS

## Overview

This feature lets users build and modify worksheets using plain language instead of manually adding pages, sections, and questions one at a time. A "Generate with AI" panel sits alongside the worksheet builder, where a user can either describe an entirely new worksheet they want created, or ask for specific changes to the worksheet they're currently working on — things like adding a page, rewording a question, inserting a few new questions on a topic, renaming a section, or removing content.

The panel includes example prompts to help users get started, and it stays in sync with whatever worksheet is currently open, so requests like "add 3 questions about X" or "delete this section" are understood in the context of the live worksheet, not a blank slate.

## How It Works

When a user submits a request, the AI reads the current state of the worksheet along with the user's instruction and figures out exactly what needs to change. Rather than producing a brand new worksheet from scratch every time, it identifies the minimal set of changes required to satisfy the request — for example, inserting a handful of new questions into an existing page, updating a label, or reordering a section — and applies just those changes on top of what already exists.

Before anything is applied, the requested changes are checked for correctness (for example, making sure a dropdown question has answer choices, or a date question has a valid format). If something is missing or invalid, the user gets a clear, plain-language explanation of what needs to be fixed rather than a technical error. Once changes pass this check, they're merged into the worksheet and the builder view updates immediately, without losing the user's place (e.g., generating new content while working on page 3 keeps them on page 3 instead of jumping back to page 1).

This same approach powers both "generate a new worksheet from a description" and "make a specific edit to what I already have" — the second case simply starts from the existing worksheet instead of an empty one.

## Improvement Over the Previous Implementation

Previously, every AI request — even a small tweak like renaming one section — caused the AI to regenerate and return the entire worksheet from top to bottom. For any worksheet with a meaningful number of pages, sections, and questions, this meant the AI was reading and re-outputting content that hadn't actually changed, on every single request.

The new implementation instead asks the AI to describe only what should change, expressed as a small, targeted set of edits (add this, update that, remove this, move that) rather than the full worksheet contents. Those edits are then applied programmatically to the existing worksheet. The AI no longer needs to reproduce unchanged pages, sections, or questions just to make one small edit.

## Performance Impact

Because requests and responses now carry only the relevant changes instead of the entire worksheet, this has cut token usage by a **minimum of 50%** compared to the previous full-regeneration approach — with the savings scaling up further as worksheets grow larger, since the cost of an edit no longer depends on the size of the whole worksheet. This translates directly into faster response times and lower cost per AI interaction, especially for incremental edits on worksheets that already have substantial content.
