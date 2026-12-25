# Plan: export the settings

Owners copy settings by hand today.

```crewmill-tasks
version: 1
epic: EXP
tasks:
  - key: export-model
    title: Export the settings model as one file
    role: backend
    size: S
    acceptance:
      - One command writes every setting to one file.
  - key: export-button
    title: Add an export button to the page
    role: frontend
    size: S
    depends: [export-model]
    acceptance:
      - The page offers the export.
```
