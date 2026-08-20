# Adding a Tool

Use this checklist when adding another micro-tool.

## 1. Create the Tool Folder

Create one folder under `tools/`:

```text
tools/new-tool-name/
  index.html
```

Use lowercase words separated by hyphens. The folder name becomes part of the Canvas URL.

## 2. Keep the Learning Goal Narrow

Each tool should teach or practice one idea. Good examples:

- Plot a line from two intercepts
- Shape a feasible region from inequalities
- Slide an iso-profit line
- Step through one-dimensional gradient descent

Avoid combining multiple topics in the same tool.

## 3. Update the Registry

Add the tool to `data/tools.json`:

```json
{
  "id": "new-tool-name",
  "title": "New Tool Name",
  "path": "tools/new-tool-name/",
  "status": "draft",
  "topic": "Topic",
  "summary": "One sentence explaining what students practice."
}
```

Use `draft` while building and `ready` when it is safe to share with students.

## 4. Add the Homepage Link

Add a link to the root `index.html` when the tool is ready for students.

## 5. Test Before Sharing

Open the tool locally, use it like a student, and check:

- The tool works without a server backend.
- The graph or visualization fits on laptop and mobile widths.
- The feedback teaches the next step instead of only saying right or wrong.
- The Canvas link opens directly to the intended tool.
