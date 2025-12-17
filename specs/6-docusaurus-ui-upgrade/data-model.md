# Data Model: Docusaurus UI Upgrade

## Navigation Elements
- **Name**: Navigation Item
- **Fields**:
  - type: string (docSidebar, doc, page, href)
  - label: string (display text)
  - to: string (internal path)
  - href: string (external URL)
  - position: string (left, right)
  - sidebarId: string (for docSidebar type)
- **Relationships**: Part of navbar.items array in themeConfig
- **Validation rules**: Must have either 'to' or 'href' property, label must not be empty

## Footer Link Elements
- **Name**: Footer Link
- **Fields**:
  - title: string (section title like "Modules")
  - items: array of objects with label and to/href properties
- **Relationships**: Part of footer.links array in themeConfig
- **Validation rules**: Each item must have either 'to' or 'href' property, title must not be empty

## Site Configuration Properties
- **Name**: Site Config
- **Fields**:
  - title: string (site title for hero section)
  - tagline: string (site tagline for hero section)
- **Relationships**: Used by HomepageHeader component
- **Validation rules**: Both title and tagline should be non-empty strings