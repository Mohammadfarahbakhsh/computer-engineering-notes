# Computer Engineering Notes

A collection of structured and well-organized Persian study notes for Computer Engineering students, written in LaTeX.

The main goal of this project is to provide comprehensive educational materials for university courses and preparation for the Iranian Master's entrance examination (Konkur).

## About

This repository contains study notes for different Computer Engineering subjects.

The notes are written in Persian using LaTeX and XeLaTeX, with a focus on:

- Clear and structured explanations.
- Mathematical formulas and technical concepts.
- Exam-oriented tips and important points.
- Solved examples and exercises.
- Organized chapters and sessions.
- Consistent typography and document formatting.

## Subjects

The repository is organized into separate directories for each subject:

- Artificial Intelligence
- Computer Architecture
- Computer Fundamentals
- Data Structures and Algorithm Design
- Discrete Mathematics
- Engineering Probability and Statistics
- English Language
- Logic Circuits
- Operating Systems
- Theory of Languages and Automata

## Project Structure

Each subject has its own directory.

Inside each subject directory, materials are organized into smaller folders called `sessions`. Each session contains the LaTeX source for a particular chapter or part of the course.

Example:

```text
LogicCircuits/
│
├── sessions/
│   ├── session1.tex
│   ├── session2.tex
│   └── session3.tex
│
├── mux.tex
└── boxenvs.tex
```

- `sessions/`: Contains the individual chapter and session files.
- `mux.tex`: The main document used to combine the session files and generate the subject PDF.
- `boxenvs.tex`: Contains custom educational box environments and formatting components, if used by the subject.

The actual files and folder structure may vary slightly between subjects.

## How to Use

### 1. Install the requirements

You need:

- A LaTeX distribution with XeLaTeX support.
- The `xepersian` package.
- The `subfiles` package.
- The fonts used by this project, including Dastkhat.
- Other LaTeX packages required by the source files.

### 2. Open a subject

Choose the subject you want to study and open its directory.

For example:

```bash
cd LogicCircuits
```

### 3. Add a session or chapter

Go to the `sessions` directory and find the LaTeX file for the chapter you need.

You can create new session files or edit existing ones.

### 4. Include the session in the main file

Open `mux.tex` and include the desired session files using the appropriate `\subfile` commands.

For example:

```latex
\subfile{sessions/session1}
\subfile{sessions/session2}
\subfile{sessions/session3}
```

Make sure the paths match the actual file locations and that each session file has the correct `subfiles` document structure.

### 5. Compile the document

From the subject directory, run:

```bash
xelatex mux.tex
xelatex mux.tex
```

The second compilation helps update references, page numbers, and the table of contents.

After compilation, the generated PDF will be available in the same directory.

## Main Features

- Persian typography using XeLaTeX.
- Organized subject and session structure.
- Clickable table of contents.
- Custom educational boxes.
- Exam tips and important notes.
- Mathematical formulas and technical diagrams.
- Modular LaTeX source files.

## Contributing

Contributions are welcome!

If you find an error, have suggestions, or want to improve the notes, feel free to open an issue or submit a pull request.

You can contribute by:

- Fixing LaTeX errors.
- Improving explanations.
- Adding useful examples and exercises.
- Correcting formulas and diagrams.
- Adding missing topics.
- Improving the document structure.

Please keep the existing formatting and organization consistent when contributing.

## License

This project is intended for educational purposes.

Please check the repository license before redistributing or reusing its contents.
