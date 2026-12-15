# Medical Study Notes Skill — v1.2.0

A portable, platform-neutral instruction file for turning medical, veterinary, biomedical, pharmacy, nursing, and clinical-science learning materials into accurate, exam-focused, bilingual (English–Bengali) study packs.

## Important: automatic use when files are attached

**You do not need to send a separate prompt every time.** In a chat, attach `SKILL.md` (or the ZIP containing it) together with your lecture slides, PDFs, class notes, images, Word files, spreadsheets, practical manuals, drug charts, or other study materials. The model should treat `SKILL.md` as the instructions and the other attachments as the source materials, then start making the notes automatically.

If you attach only `SKILL.md` and no study materials, the model should ask you to attach the materials. If you ask the model to inspect or edit the skill itself, it should do that instead of trying to make lecture notes.

## What v1.2.0 fixes

- **Automatic activation:** attaching this skill and study files together is enough to start the note-making task; no separate command is required.
- **Clear file roles:** `SKILL.md` / its ZIP / `README.md` are instruction files; lecture and course files are source material.
- **Full attachment coverage:** the model must inventory and inspect every accessible attachment, not just the first file or a preview.
- **Capability-aware fallback:** unavailable OCR, file-reading, or PDF tools must be disclosed; the model should still complete the useful parts rather than abandon the task.
- **One file by default:** the complete study pack is consolidated into one PDF. A second editable copy is created only when requested or clearly useful. Never create separate files for lectures, question banks, dose sheets, or the audit.
- **Human-centred teaching:** formal, warm, respectful, direct, and practical; compact but complete; English technical terminology with natural Bengali explanations.
- **Three learning layers:** `EXAM CORE`, `UNDERSTAND`, and `EXTRA DEPTH` to keep the notes clear without losing necessary content.
- **Accuracy safeguards:** original teacher definitions, exact source references, OCR review, dose and species/population checks, calculation checks, and a final audit.

## What the study pack contains

The single consolidated pack may include the integrated crash course, distinct chapters for each lecture, memory aids and Bengali stories, comparisons, dose-and-route tables, formulas and calculations, four progressive bilingual question sets (25 questions each by default when supported by the source), rapid revision pages, and a source/verification audit. All applicable sections stay in the same document.

## Important limitations

- This is an educational study workflow, not a clinical decision-support or prescribing tool.
- Drug doses, routes, reference ranges, and protocols must remain tied to the correct source, species, and population. Missing or unreadable information must never be guessed.
- PDF creation, OCR, document reading, web research, and visual inspection depend on the tools available in the LLM platform. The model must state what it actually processed and must not claim checks it did not perform.
- If PDF export is unavailable, the model should still produce one complete consolidated editable document or provide the content in chat, rather than split it into many files.

## Use across ChatGPT, Claude, Gemini, and other LLMs

1. Attach `SKILL.md` and the relevant study files in the same chat message.
2. The model should automatically follow the skill and begin processing the materials. You do not need to paste the sample prompt below.
3. If the model does not automatically begin, use this fallback instruction:

   > Follow the attached `SKILL.md` as the governing instructions. Treat it as the skill file, not as lecture content. Process every other attached study source and create one complete consolidated study pack. Do not ask me to repeat the request.

4. Review the final source/verification audit for anything marked `UNCLEAR IN SOURCE`, `NOT PROVIDED`, or `VERIFY WITH TEACHER`.
