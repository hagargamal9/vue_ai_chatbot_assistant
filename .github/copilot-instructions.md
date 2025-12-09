# Vue 3 Vite Project Instructions

## Project Overview
This is a Vue 3 project built with Vite, a modern frontend build tool focused on speed and performance.

## Development Setup

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation
```bash
npm install
```

### Development Server
```bash
npm run dev
```
Starts the development server with hot module replacement (HMR) at `http://localhost:5173`

### Build for Production
```bash
npm run build
```
Builds the project for production in the `dist/` directory.

### Preview Production Build
```bash
npm run preview
```
Preview the production build locally before deployment.

## Project Structure
```
src/
├── assets/          # Static assets (images, etc.)
├── components/      # Vue components
├── App.vue         # Root Vue component
├── main.js         # Application entry point
└── style.css       # Global styles

public/            # Public static files
dist/              # Production build output (generated)
index.html         # HTML entry point
vite.config.js     # Vite configuration
```

## Key Files

- **vite.config.js** - Vite configuration with Vue plugin enabled
- **package.json** - Project dependencies and scripts
- **src/main.js** - Creates Vue app instance and mounts it to #app
- **src/App.vue** - Root component with example setup
- **index.html** - HTML template that loads the Vue app

## Dependencies
- **vue**: ^3.5.24 - Vue framework
- **@vitejs/plugin-vue**: ^6.0.1 - Vite Vue plugin for .vue file support
- **vite**: ^5.4.0 - Build tool and development server

## Features
- ✨ Vue 3 with Composition API and `<script setup>` syntax
- ⚡ Vite for ultra-fast builds and development
- 🔥 Hot Module Replacement (HMR) for instant updates
- 📦 Optimized production builds
- 🎯 TypeScript ready (can be added as needed)

## Getting Started
1. Navigate to the project directory
2. Run `npm install` to install dependencies
3. Run `npm run dev` to start the development server
4. Open `http://localhost:5173` in your browser
5. Start editing files in `src/` - changes will reload instantly

## Customization
- Add new components in `src/components/`
- Update styles in `src/style.css` or component `<style>` blocks
- Modify the root component in `src/App.vue`
- Add static assets to `public/` or import them in `src/assets/`

## Build Tips
- The build output is optimized and minified
- Assets are hashed for cache busting
- Bundle size is minimal thanks to Vite's optimization
- Check `dist/` folder size to understand your build footprint
