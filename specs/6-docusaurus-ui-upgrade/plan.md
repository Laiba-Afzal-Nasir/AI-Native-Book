# Implementation Plan: Docusaurus UI Upgrade

**Branch**: `6-docusaurus-ui-upgrade` | **Date**: 2025-12-17 | **Spec**: [link to spec.md](specs/6-docusaurus-ui-upgrade/spec.md)
**Input**: Feature specification from `/specs/6-docusaurus-ui-upgrade/spec.md`

**Note**: This template is filled in by the `/sp.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Update Docusaurus themeConfig to modify navbar (remove Blog, add two intro links), hero section (title, tagline, CTA), and footer (module links) without touching documentation content or routes. Apply minimal CSS/theme overrides to ensure responsiveness, accessibility, and visual consistency across desktop and mobile.

## Technical Context

**Language/Version**: TypeScript 5.0+, Node.js 18+
**Primary Dependencies**: Docusaurus 3.x, React, Node.js
**Storage**: N/A (static site generation)
**Testing**: Manual testing across browsers and devices
**Target Platform**: Web (GitHub Pages)
**Project Type**: Static site/web documentation
**Performance Goals**: <3s page load times, responsive across all device sizes
**Constraints**: Must maintain existing docs content and routing, follow Docusaurus best practices
**Scale/Scope**: Single documentation site with multiple modules

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- ✅ Spec-driven execution: Implementation plan must trace back to specific requirements in the project specification
- ✅ Technical accuracy: All technical decisions must maintain high precision and verifiable correctness
- ✅ Reproducibility: Build and deployment processes must work consistently across environments
- ✅ AI-native design: Architecture must support AI consumption and processing as first-class citizens
- ✅ No hallucinations: RAG system must only respond based on indexed book content with proper citations
- ✅ Zero-trust AI responses: All AI-generated content must be validated against source materials

### Post-Design Constitution Check

- ✅ Spec-driven execution: All implementation details trace back to specific requirements in spec.md
- ✅ Technical accuracy: Docusaurus configuration changes follow official documentation and best practices
- ✅ Reproducibility: Quickstart guide provides clear steps to reproduce the setup
- ✅ AI-native design: Documentation structure supports AI consumption of content
- ✅ No hallucinations: Implementation based on actual codebase, not assumptions
- ✅ Zero-trust AI responses: All technical decisions validated against Docusaurus documentation

## Project Structure

### Documentation (this feature)

```text
specs/6-docusaurus-ui-upgrade/
├── plan.md              # This file (/sp.plan command output)
├── research.md          # Phase 0 output (/sp.plan command)
├── data-model.md        # Phase 1 output (/sp.plan command)
├── quickstart.md        # Phase 1 output (/sp.plan command)
├── contracts/           # Phase 1 output (/sp.plan command)
└── tasks.md             # Phase 2 output (/sp.tasks command - NOT created by /sp.plan)
```

### Source Code (repository root)

```text
my-book/
├── docusaurus.config.ts     # Main Docusaurus configuration (navbar, footer)
├── src/
│   ├── pages/index.tsx      # Homepage with hero section
│   └── css/custom.css       # Custom CSS overrides
├── docs/
│   └── intro.md             # Documentation page for links
└── sidebars.ts              # Navigation sidebar configuration
```

**Structure Decision**: Single web documentation project using Docusaurus framework with configuration-driven UI changes.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| None | All checks passed | N/A |
