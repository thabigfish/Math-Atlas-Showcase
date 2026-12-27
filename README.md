# Math Atlas — Explore mathematics as a connected world

**An interactive map of mathematical ideas, prerequisites, learning paths and real-world applications.**

[Creator's GitHub profile](https://github.com/thabigfish)

## Why Math Atlas?

Mathematical knowledge is interconnected, yet textbooks often present it as a linear sequence. Math Atlas lets learners explore how a topic relates to neighbouring ideas, discover the foundations needed to study it and understand where it is applied.

## Learning experience

- Explore a visual network of 36 topics, 92 connections and 18 applications in the initial curriculum.
- Select a topic to centre it on the atlas. Solid links describe a study sequence; dashed links show related concepts.
- Switch between an interactive map and a full-text view with explanations, direct relationships, applications and a practice question.
- Discover suggested prerequisite-aware learning paths and explore application-driven routes, including valuing uncertain benefits.
- Bookmark topics, track learning progress and share topic-specific links. Progress stays in the learner's browser.

## Engineering approach

| Technology | Role |
| --- | --- |
| Python | Curriculum validation, reverse indexes and reproducible static build |
| C++ | Graph algorithms, cycle detection, ordering learning paths and finding topic neighbourhoods |
| TypeScript | Responsive graph layout and selection of visible relationships |
| JavaScript | Interactive controls, diagrams, learning-path navigation and browser storage |
| HTML/CSS | Responsive interface and accessible reading views |

The application uses a directed prerequisite graph alongside related-topic connections. The graph is checked for cycles, and paths are ordered to respect prerequisite relationships. Its responsive layout limits visible links for readability while preserving a full text list. Automated checks cover graph links, generated routes and map positions at seven viewport sizes. Learning sequences are suggested introductory routes, not formal proof of a universal curriculum order.

## Development journal

| Date | Public update |
| --- | --- |
| 27 Dec 2026 | Initial multi-language build includes interactive atlas, textual explanations, application routes, progress tracking and viewport checks. |
| 27 Dec 2026 | Public portfolio launched; implementation remains private. |

## Demo and repository scope

The hosted preview currently has restricted access. This public repository documents the project without releasing its implementation, private curriculum files or account information. Future changes will be reflected in the public development journal.
