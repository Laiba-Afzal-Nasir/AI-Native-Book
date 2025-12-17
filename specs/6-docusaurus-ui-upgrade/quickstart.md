# Quickstart: Docusaurus UI Upgrade

## Setup Environment

1. Navigate to the my-book directory:
   ```bash
   cd my-book
   ```

2. Install dependencies (if not already installed):
   ```bash
   npm install
   ```

## Development Server

1. Start the development server:
   ```bash
   npm run start
   ```

2. Open your browser to http://localhost:3000

## Key Files to Modify

1. **docusaurus.config.ts**: Main configuration file for navbar and footer
2. **src/pages/index.tsx**: Homepage with hero section
3. **src/css/custom.css**: Custom CSS overrides if needed

## Build and Deploy

1. Build the static files:
   ```bash
   npm run build
   ```

2. Serve the build locally for testing:
   ```bash
   npm run serve
   ```

## Testing Changes

- Test navbar functionality on desktop and mobile
- Verify all links point to correct destinations
- Check responsive design on different screen sizes
- Ensure accessibility features work properly