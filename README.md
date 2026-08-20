# COB 291 Web Tools

Standalone browser-based practice tools for COB 291 and related analytics courses.

## Repository Structure

```text
.
├── index.html                 # Public library homepage for students
├── tools/                     # One folder per student-facing micro-tool
│   └── plot-the-line/
│       └── index.html
├── assets/                    # Shared CSS, JS, images, icons, and future design system files
│   ├── css/
│   └── js/
├── data/
│   └── tools.json             # Registry of tools for future navigation/search
├── docs/
│   └── adding-a-tool.md       # Maintainer notes for adding future tools
├── templates/
│   └── tool-template.html     # Starter structure for a new tool
└── README.md
```

## Current Tools

- `tools/plot-the-line/` - Students practice finding intercepts, completing a T-table, and plotting a line from a standard-form equation.

## GitHub Pages

This repository is designed to be hosted from the `main` branch using GitHub Pages.

After Pages is enabled, the library will be available at:

```text
https://USERNAME.github.io/REPOSITORY-NAME/
```

The first tool will be available at:

```text
https://USERNAME.github.io/REPOSITORY-NAME/tools/plot-the-line/
```

## Adding Tools

Each tool should be small, focused, and browser-only. Add new tools under `tools/`, update `data/tools.json`, and add a link on the homepage.
