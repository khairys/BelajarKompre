# BelajarKompre

**A free study website for Informatics students at Universitas Diponegoro preparing for their comprehensive exam.** It organizes summaries and practice questions for all 44 required courses (2020 curriculum) in one searchable page.

🌐 **Open the site:** https://khairys.github.io/BelajarKompre/

> 🇮🇩 Situs belajar gratis untuk mahasiswa S1 Informatika Undip yang menyiapkan ujian komprehensif: rangkuman dan latihan soal 44 mata kuliah wajib (Kurikulum 2020) dalam satu halaman yang bisa dicari.

## What you can do on the site
- **Browse by semester or topic.** All 44 courses are grouped into semesters 1–8 and topics such as *Programming & Algorithms* or *Databases & Software Engineering*.
- **Read a course summary.** Each course has a summary of its main concepts, with diagrams and formulas.
- **Practice.** Each course has practice questions with step-by-step answers.
- **Review a whole semester.** Eight semester overviews (`semester1.md` – `semester8.md`) connect the courses within each semester.
- **Search** across course names and topics.

## Important notes
- This is a **personal, unofficial** study project. It is not published or endorsed by Universitas Diponegoro or its lecturers.
- The summaries and questions are study notes written for review. They may contain mistakes, so always check against your own lecture materials.
- No lecture slides or original exam papers are stored in this repository.

## How it is built
The website is a single static page (`index.html`) hosted on GitHub Pages. A Python script, `generate_portal.py`, reads every Markdown file in `RANGKUMAN_DAN_CONTOH_SOAL/` and the eight semester overviews, then embeds them into `index.html`. In the browser, the page renders Markdown (marked), math (KaTeX), diagrams (Mermaid), and code highlighting (highlight.js).

```
semester1.md … semester8.md          Semester overviews
RANGKUMAN_DAN_CONTOH_SOAL/
  01_Semester_1/<Course>/
    RANGKUMAN_MATERI.md              Course summary
    CONTOH_SOAL_DAN_PEMBAHASAN.md    Practice questions and answers
generate_portal.py                   Builds index.html from the Markdown files
index.html                           The website
```

## Rebuild the site
```bash
python generate_portal.py   # regenerates index.html
```

## Author
Agathan Khairy Bowo Laksono ([@khairys](https://github.com/khairys)), Informatics, Universitas Diponegoro.
