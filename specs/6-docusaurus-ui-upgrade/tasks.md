---
description: "Task list for Docusaurus UI upgrade feature"
---

# Tasks: Docusaurus UI Upgrade

**Input**: Design documents from `/specs/6-docusaurus-ui-upgrade/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, quickstart.md

**Tests**: No explicit testing requirements requested in feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Docusaurus project**: `my-book/` at repository root with `docusaurus.config.ts`, `src/`, `docs/`
- Paths shown below follow the actual project structure from plan.md

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Navigate to my-book directory and verify Docusaurus project structure
- [x] T002 Verify Docusaurus development server can start with `npm run start`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [x] T003 Update site title in docusaurus.config.ts to "Physical AI & Humanoid Robotics"
- [x] T004 Update site tagline in docusaurus.config.ts to "Educational module for AI students" (as placeholder before hero section update)
- [x] T005 Create backup of original docusaurus.config.ts file

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Navigate Documentation Efficiently (Priority: P1) 🎯 MVP

**Goal**: Update navbar to remove Blog label and add two custom navigation links ("Physical AI & Humanoid Robotics" and "Introduction") that both point to intro.md

**Independent Test**: All navbar items are visible, clickable, and lead to the correct documentation pages while maintaining responsive design across device sizes.

### Implementation for User Story 1

- [x] T006 [P] [US1] Remove Blog link from navbar.items in my-book/docusaurus.config.ts (FR-001)
- [x] T007 [P] [US1] Add "Physical AI & Humanoid Robotics" link to navbar.items in my-book/docusaurus.config.ts pointing to docs/intro.md (FR-002)
- [x] T008 [P] [US1] Add "Introduction" link to navbar.items in my-book/docusaurus.config.ts pointing to docs/intro.md (FR-003)
- [x] T009 [US1] Test navbar responsiveness on mobile and desktop after changes
- [x] T010 [US1] Verify both new navbar links navigate to intro.md correctly

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Understand Purpose Through Hero Section (Priority: P1)

**Goal**: Update the hero section on the homepage to display the new title, tagline, and CTA button text

**Independent Test**: The hero section displays the correct title, tagline, and CTA button with proper styling and layout.

### Implementation for User Story 2

- [x] T011 Update siteConfig.title in my-book/docusaurus.config.ts to "Physical AI & Humanoid Robotics" (FR-004)
- [x] T012 Update siteConfig.tagline in my-book/docusaurus.config.ts to "Explore Physical AI & Humanoid Robotics—bridging the digital brain and the physical body. Learn to design, simulate, and control humanoid robots using ROS 2, Gazebo, and NVIDIA Isaac, and bring AI to life in the real world." (FR-005)
- [x] T013 Update CTA button text in my-book/src/pages/index.tsx to "Get Started" (FR-006)
- [x] T014 Test hero section layout, spacing, and typography on different screen sizes (FR-010)
- [x] T015 Verify CTA button navigates to intro.md as expected

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Access Module Documentation Through Footer (Priority: P2)

**Goal**: Update footer to remove default links and add a Modules section with links for Module 1-4

**Independent Test**: All module links in the footer are visible, accessible, and lead to the correct documentation pages.

### Implementation for User Story 3

- [x] T016 Completely remove all default footer links from my-book/docusaurus.config.ts (FR-007)
- [x] T017 Add new Modules section to footer.links in my-book/docusaurus.config.ts (FR-008)
- [x] T018 Add "Module 1" link to footer Modules section pointing to appropriate documentation page (FR-009)
- [x] T019 Add "Module 2" link to footer Modules section pointing to appropriate documentation page (FR-009)
- [x] T020 Add "Module 3" link to footer Modules section pointing to appropriate documentation page (FR-009)
- [x] T021 Add "Module 4" link to footer Modules section pointing to appropriate documentation page (FR-009)
- [x] T022 Test footer responsiveness and accessibility on mobile and desktop (FR-010, FR-011)
- [x] T023 Verify all footer module links navigate to correct documentation pages

**Checkpoint**: All user stories should now be independently functional

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [x] T024 [P] Verify responsive design across all UI elements (navbar, hero, footer) (FR-010)
- [x] T025 [P] Verify accessibility compliance for all UI elements (FR-011)
- [x] T026 [P] Test all changes on multiple browsers and devices
- [x] T027 [P] Run quickstart.md validation to ensure build process works
- [x] T028 [P] Verify no existing functionality was broken by changes
- [x] T029 [P] Review and clean up any unnecessary code or comments

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P1)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all navbar updates together:
Task: "Remove Blog link from navbar.items in my-book/docusaurus.config.ts"
Task: "Add 'Physical AI & Humanoid Robotics' link to navbar.items in my-book/docusaurus.config.ts"
Task: "Add 'Introduction' link to navbar.items in my-book/docusaurus.config.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence