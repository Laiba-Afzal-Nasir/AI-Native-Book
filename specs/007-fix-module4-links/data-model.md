# Data Model: Fix Broken Module-4 Markdown Link

## Markdown Link Entity
- **Name**: Markdown Link
- **Fields**:
  - text: string (the visible link text like "Next: Module 4 →")
  - url: string (the destination path like "../module-4/index.md")
  - format: string (relative path, absolute path, doc ID)
- **Validation rules**: URL must point to an existing file in the documentation structure
- **Relationships**: Links connect documentation pages within the Docusaurus site

## Docusaurus Documentation File
- **Name**: Documentation File
- **Fields**:
  - path: string (file location like "my-book/docs/module-3/nav2-path-planning.md")
  - content: string (the markdown content)
  - links: array of Markdown Link entities
- **Validation rules**: All links within the file must point to valid destinations
- **Relationships**: Contains multiple Markdown Link entities