# Research: Docusaurus UI Upgrade

## Decision: Navbar Configuration Changes
**Rationale**: The current navbar contains a "Blog" link that needs to be removed according to requirements (FR-001). Two new links need to be added: "Physical AI & Humanoid Robotics" and "Introduction", both pointing to intro.md (FR-002, FR-003). This can be accomplished by modifying the `themeConfig.navbar.items` array in `docusaurus.config.ts`.

**Alternatives considered**:
- Creating custom React components for navbar items - more complex than needed
- Using Docusaurus swizzling - unnecessary since themeConfig supports the needed changes

## Decision: Hero Section Updates
**Rationale**: The hero section is defined in `src/pages/index.tsx` where the title comes from `siteConfig.title`, the tagline from `siteConfig.tagline`, and there's a CTA button. To update the title and tagline, we'll modify the site config, and update the button text to "Get Started" as required (FR-004, FR-005, FR-006).

**Alternatives considered**:
- Using a custom hero component - would be over-engineering for simple text changes
- Using Docusaurus markdown features - not suitable for homepage hero section

## Decision: Footer Configuration Changes
**Rationale**: The footer contains multiple link sections that need to be simplified to only include a Modules section with links for Module 1-4 (FR-007, FR-008, FR-009). This can be done by modifying the `themeConfig.footer.links` array in `docusaurus.config.ts`.

**Alternatives considered**:
- Creating a custom footer component - unnecessary complexity for configuration changes
- Using CSS to hide unwanted sections - not accessible or maintainable

## Decision: Responsive Design and Accessibility
**Rationale**: Docusaurus has built-in responsive design and accessibility features. We need to ensure our changes maintain these properties by using Docusaurus' native components and following their best practices (FR-010, FR-011).

**Alternatives considered**:
- Custom CSS overrides for all elements - would break Docusaurus' responsive system
- JavaScript-based responsive behavior - unnecessary when Docusaurus handles this natively

## Decision: CSS Customization Approach
**Rationale**: For any additional styling needed beyond Docusaurus' defaults, we'll use the existing `src/css/custom.css` file to add minimal overrides following Docusaurus best practices (FR-015).

**Alternatives considered**:
- Inline styles - not maintainable
- Component-specific CSS modules - unnecessary for global theme changes