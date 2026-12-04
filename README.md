# Medical Study Notes Skill

This is a portable Markdown skill for turning medical or veterinary study materials into source-grounded, bilingual (English–Bengali), exam-focused notes and revision files.

## Use with an LLM

1. Give the LLM `SKILL.md` as its instruction/skill file. If the platform does not support reusable skills, upload the file to the conversation or paste its contents into the system/project instructions.
2. Attach all class materials for the relevant subject: lecture slides, PDFs, notes, practical manuals, tables, images, and past questions.
3. Send this instruction:

   > Follow the attached `SKILL.md` as the governing workflow. Process every supplied file, identify the discipline and (where relevant) species, rank the lectures by exam priority, and complete the required notes, individual lecture PDFs, master crash course, bilingual question bank, dose sheet when applicable, and final verification report. Preserve teacher-source wording and do not guess missing facts or doses. Start with the highest-priority lecture and complete as much as the available tools support in this run.

4. Check the final verification report and resolve any items marked `UNCLEAR IN SOURCE`, `NOT PROVIDED`, or `VERIFY WITH TEACHER` against the original notes.

## Important

- The skill is a study and note-making workflow, not a clinical decision-support system.
- Drug doses, routes, reference ranges, and protocols must remain tied to the correct source, species, and population.
- PDF creation depends on the LLM platform's available file-generation tools. The LLM must not claim to have created a PDF unless it actually generated and checked the file.
