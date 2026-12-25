# Plan: one settings page

Owners read three files today to find a setting's value.
This plan puts every setting and its source on one page.

## Design

One module reads the settings, the page lists them, and the guide shows the page.
The review asked for a link from each setting to the file it comes from.

```crewmill-tasks
version: 1
epic: SET
tasks:
  - key: read-model
    title: Read the settings through one module
    role: backend
    size: M
    acceptance:
      - Every settings read goes through the module.
  - key: settings-page
    title: Show the settings on one page
    role: frontend
    size: S
    depends: [read-model]
    acceptance:
      - The page lists every setting with its source.
  - key: docs
    title: Document the settings page
    role: backend
    size: S
    depends: [read-model, settings-page]
    acceptance:
      - The guide shows the page.
```
