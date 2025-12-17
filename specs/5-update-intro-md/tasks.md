---
description: "Task list for updating intro.md with structured content organization"
---

# Tasks: Update intro.md for Physical AI Course

**Input**: Design documents from `/specs/5-update-intro-md/`
**Prerequisites**: plan.md (required), research.md, data-model.md

**Tests**: Not applicable - documentation task

**Organization**: Tasks are organized to create a structured intro.md with clear sections.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: N/A for this documentation task
- Include exact file paths in descriptions

## Path Conventions

- **Documentation**: `my-book/docs/` for content

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Verify Docusaurus project structure exists in my-book/
- [x] T002 Confirm intro.md file exists for update in my-book/docs/intro.md
- [x] T003 [P] Verify all module links exist (module-1/, module-2/, module-3/, module-4-vla-integration/)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY content updates

**⚠️ CRITICAL**: No content work can begin until this phase is complete

- [x] T004 Backup current intro.md content for reference
- [x] T005 Verify Docusaurus frontmatter format in current intro.md
- [x] T006 Confirm all module index files are accessible for linking

**Checkpoint**: Foundation ready - content updates can now begin

---

## Phase 3: Content Structure Implementation

**Goal**: Restructure intro.md content into organized sections with improved readability

### Implementation for Content Structure

- [x] T007 Update main title to "AI-Native Book with Embedded RAG Chatbot: Physical AI & Humanoid Robotics" in my-book/docs/intro.md
- [x] T008 [P] Add "Course Title & Short Overview" section with comprehensive educational program description in my-book/docs/intro.md
- [x] T009 [P] Add "Focus & Goal" section with AI-native robotic systems content in my-book/docs/intro.md
- [x] T010 Add "Quarter Overview" section with interconnected modules progression in my-book/docs/intro.md
- [x] T011 [P] Add "Modules 1–4" section header in my-book/docs/intro.md
- [x] T012 [P] Add Module 1 section with focus line and key points about ROS 2 in my-book/docs/intro.md
- [x] T013 [P] Add Module 2 section with focus line and key points about Gazebo & Unity in my-book/docs/intro.md
- [x] T014 [P] Add Module 3 section with focus line and key points about NVIDIA Isaac in my-book/docs/intro.md
- [x] T015 [P] Add Module 4 section with focus line and key points about VLA Integration in my-book/docs/intro.md
- [x] T016 Add "Why Physical AI Matters" summary section in my-book/docs/intro.md
- [x] T017 Add proper navigation links to all module pages in my-book/docs/intro.md
- [x] T018 Add call-to-action link to Module 1 in my-book/docs/intro.md

**Checkpoint**: Content structure should now be fully implemented with organized sections

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect the complete document

- [x] T019 [P] Review and standardize formatting across all sections in intro.md
- [x] T020 [P] Add proper Docusaurus frontmatter to intro.md if not present
- [x] T021 [P] Verify all links to module pages are functional in intro.md
- [x] T022 [P] Check readability and flow of content in intro.md
- [x] T023 [P] Ensure technical accuracy of all preserved details in intro.md
- [x] T024 [P] Verify proper heading hierarchy in intro.md
- [x] T025 [P] Add bullet points for key features within each module section in intro.md
- [x] T026 [P] Confirm consistent formatting across all module descriptions in intro.md
- [x] T027 [P] Validate proper markdown formatting throughout intro.md

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS content updates
- **Content Structure (Phase 3)**: Depends on Foundational phase completion
- **Polish (Final Phase)**: Depends on content structure being complete

### Within Content Structure Phase

- Main title update before section additions
- Sections should be added in logical order (Course Title → Focus → Overview → Modules → Why Matters)
- Module sections can be added in parallel [P]
- Links and call-to-action after content structure is in place

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Module sections (T012-T015) can run in parallel [P]
- All polish tasks marked [P] can run in parallel

---

## Parallel Example: Content Structure

```bash
# Launch all module sections together:
Task: "Add Module 1 section with focus line and key points about ROS 2 in my-book/docs/intro.md"
Task: "Add Module 2 section with focus line and key points about Gazebo & Unity in my-book/docs/intro.md"
Task: "Add Module 3 section with focus line and key points about NVIDIA Isaac in my-book/docs/intro.md"
Task: "Add Module 4 section with focus line and key points about VLA Integration in my-book/docs/intro.md"
```

---

## Implementation Strategy

### MVP First (Basic Structure)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all content updates)
3. Complete Phase 3: Content Structure (main sections)
4. **STOP and VALIDATE**: Check content structure is properly organized
5. Complete Phase 4: Polish

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add basic structure → Review organization → Validate
3. Add module content → Review technical accuracy → Validate
4. Polish and finalize → Review readability → Deploy

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: Course title, focus, and overview sections
   - Developer B: Module 1 and 2 sections
   - Developer C: Module 3 and 4 sections
   - Developer D: Why Physical AI Matters and polish
3. Sections integrate into single document

---

## Notes

- [P] tasks = different sections of the same file, can be worked on separately
- Each section should maintain technical accuracy while improving readability
- Commit after each phase or logical group
- Stop at any checkpoint to validate structure independently
- Avoid: vague tasks, conflicting edits to same content areas