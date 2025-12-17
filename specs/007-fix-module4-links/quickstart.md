# Quickstart: Fix Broken Module-4 Markdown Link

## Setup Environment

1. Navigate to the project directory:
   ```bash
   cd my-book
   ```

2. Verify the broken link exists:
   ```bash
   grep -n "../module-4/index.md" docs/module-3/nav2-path-planning.md
   ```

## Fix the Broken Link

1. Locate the broken link in `docs/module-3/nav2-path-planning.md` at line 618
2. Change the link from `../module-4/index.md` to `../module-4-vla-integration/index.md`
3. Keep the link text unchanged

## Verify the Fix

1. Run the build to confirm no broken link warnings:
   ```bash
   npm run build
   ```

2. Check that the build completes successfully without errors related to the module-4 link

## Test Navigation

1. Start the development server:
   ```bash
   npm run start
   ```

2. Navigate to the affected page and verify the link works correctly