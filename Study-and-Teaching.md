# Study and teaching

Two modules, each switched on in Settings, Modules. University is for a student, Teaching for a teacher. They stand apart, each with its own year, and both build on the calendar, tasks, notes and the Library.

## University

University follows a semester at a time.

- A semester has its dates and its disciplines, and a discipline is a tag. Teachers are contacts carrying the discipline's tag.
- The course sheet is the one place to edit a discipline's timetable, teachers, allowed absences, summary and ways of evaluating.
- Weekly classes become calendar events, one per occurrence. A class that odd and even weeks share is drawn as one cell split along its diagonal.
- Each class can be marked attended, missed, excused or cancelled, with a note. A discipline shows attendance against what is required.
- Ways of evaluating, such as an exam, a paper or a seminar grade, carry their pass rules. Eliminatory ones count as failed until passed.
- Homework becomes tasks, and readings link to the Library.

The overview shows one card with what is coming within two weeks and what lies ahead, beside the timetable. A change that touches many classes is previewed first and applied in one go.

Lecture notes are ordinary notes in `C:/Notes`, tagged with their discipline. The semester book binds a course's notes into one PDF from the course sheet, with the Texign module on.

## Teaching

Teaching keeps a teacher's classes, lessons and materials. It keeps no attendance and no grades, because the school's own tools do that.

- A course is one class: its syllabus, timetable, examinations, bibliography and students. Timetabled hours become weekly calendar events.
- Students are small contacts with notes of their own.
- Lesson plans are notes made from a template, with their keywords on a row of their own.

Worksheets are written as blocks: headings, instructions, coloured callouts with an icon, text passages and questions. A question is short or long answer with adjustable answer lines, multiple choice with the right answers ticked, or true or false. A Blank map block takes a map from [Atlas](Integrated-Apps#atlas) and numbers random places on it for each exam.

The questions and texts of every worksheet form the question bank. A worksheet design picks from the bank by keyword, and Curodav makes as many variants as you need, all in the same format and with the same scoresheet. Worksheets and answer sheets export to PDF, and a course pack gathers a course's syllabus, timetable, bibliography, examinations and calendar into one PDF, leaving the students out.

## With an AI assistant

The AI connector can read University and change it, with the `read:university` and `write:university` access. Teaching can only be read, with `read:teaching`: an assistant sees classes, lesson plans, the question bank and students, but never changes them. See [API and AI connector](API).
