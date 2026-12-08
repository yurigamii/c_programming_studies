# C Programming Studies

A structured repository documenting my study of the C programming language. Content is organized by book and chapter, combining theoretical notes, textbook exercises, and a hands-on project at the end of every chapter to consolidate what was learned.

## Repository Structure

```text
c_programming_studies/
├── <book-name>/
│   ├── chapter-01/
│   │   ├── README.md          # Chapter notes, summaries, and key takeaways
│   │   ├── ex01.c             # Chapter exercises
│   │   ├── ex02.c
│   │   └── final-project/     # Capstone project applying the chapter's concepts
│   └── chapter-02/
│       └── ...
└── README.md
```

### Inside Each Chapter
* **`README.md`** — Study notes covering core concepts, mental models, common pitfalls, and reference snippets.
* **Exercises (`*.c`)** — Solutions to all exercises proposed in the chapter.
* **Final Project (`final-project/`)** — A dedicated project that brings together all concepts introduced in the chapter.

## Books

| Book | Author(s) | Status | Folder |
| :--- | :--- | :--- | :--- |
| *Linguagem C Completa e Descomplicada* | Andre Backes | In Progress | [`/andre_backes_linguagem_c`](./andre_backes_linguagem_c) |
| *Book Title 2* | Author Name | Planned | — |

## Compiling and Running

Most files target standard C (C11/C17) and compile cleanly with `gcc` or `clang`.

**Single exercise:**
```bash
gcc -Wall -Wextra -std=c11 ex01.c -o ex01
./ex01
```

**Multi-file chapter project:**
```bash
cd <book-name>/chapter-01/final-project
gcc -Wall -Wextra -std=c11 *.c -o main
./main
```

> Projects that require extra flags (such as `-lm` for math libraries) or a `Makefile` include build instructions inside their own folder.

## Goals
* Build solid fundamentals in memory management, pointers, data structures, and low-level programming.
* Write clean, warning-free, standards-compliant C code.
* Turn theory into practice immediately through end-of-chapter projects.