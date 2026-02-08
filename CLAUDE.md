# Kitsu Development Guide

## Project Overview

**Kitsu** is a production management software UI built with Vue 3. It's the frontend for the CGWire/Zou backend API.

- **Repository**: https://github.com/cgwire/kitsu
- **License**: AGPL-3.0
- **Framework**: Vue 3 + Vite
- **Backend**: CGWire/Zou (Python/Flask API)

## Contributing Guidelines

Kitsu follows the [C4 (Collective Code Construction Contract)](https://rfc.zeromq.org/spec/42/) for contributions. All contributions are welcome as long as they respect the C4 contract.

### Code Contributions

- **Language**: JavaScript (ES6+)
- **Framework**: Vue.js 3 with Vuex state management
- **Style**: Follow existing code patterns. Run `npm run lint` before submitting
- **No debug code**: Remove all `console.log` statements before committing
- **No local config changes**: Don't commit changes to `vite.config.js` proxy targets or other local dev environment settings
- **Tests**: Run `npm run test:unit` to verify nothing is broken
- **Formatting**: Run `npm run format` to auto-format with Prettier

### PR Process

1. Fork the repository
2. Create a feature branch from `main`
3. Make focused, well-scoped changes
4. Run lint + tests before pushing
5. Open a PR against `cgwire/kitsu:main`

### Other Ways to Contribute

- **Bug reports**: Open GitHub Issues
- **Feature requests**: Submit on [Canny](https://cgwire.canny.io)
- **Translations**: Contribute via [POEditor](https://poeditor.com)
- **Documentation**: PRs welcome on Kitsu, Zou, and Gazu docs
- **Community**: Join the [CGWire Discord](https://discord.gg/VbCxtKN)

## Quick Start - Prototyping Environment

### 1. Start the Backend (Docker)

```bash
# Start the CGWire backend container with persistent data
docker run -d -p 80:80 -p 1080:1080 --name cgwire \
  -v cgwire_data:/var/lib/postgresql \
  -v cgwire_previews:/opt/zou/previews \
  cgwire/cgwire:latest

# Or if container already exists but is stopped:
docker start cgwire

# Verify it's running:
docker ps
```

**Important**: The `-v` flags create persistent volumes so your data survives container restarts.

Backend will be available at:

- **API**: http://localhost:80
- **Events**: http://localhost:1080

### 2. Start the Frontend Dev Server

```bash
cd C:\Users\hbxma\kitsu
npm run dev -- --port 8082
```

Frontend will be available at: **http://127.0.0.1:8082**

### 3. Stop Everything

```bash
# Stop dev server: Ctrl+C in terminal

# Stop Docker container:
docker stop cgwire
```

## NPM Scripts

| Command             | Description                        |
| ------------------- | ---------------------------------- |
| `npm run dev`       | Start Vite dev server (hot reload) |
| `npm run build`     | Production build to `dist/`        |
| `npm run lint`      | Run ESLint                         |
| `npm run lint:fix`  | Auto-fix lint errors               |
| `npm run test`      | Run unit tests                     |
| `npm run test:unit` | Run Vitest unit tests              |
| `npm run format`    | Format code with Prettier          |

## Testing

### Unit Tests

```bash
npm run test:unit
```

Tests are located in `tests/unit/` and use Vitest.

Key test files:

- `tests/unit/lib/*.spec.js` - Library/utility function tests
- `tests/unit/fixtures/` - Test fixtures for stores

### Manual Testing Checklist

When making changes to preview/annotation functionality, test:

1. **Video Playback**
   - Play/pause works
   - Frame scrubbing on timeline
   - Annotations appear on correct frames
   - Annotation markers visible on timeline

2. **PDF Viewing**
   - Multi-page PDFs load correctly
   - Page navigation (prev/next buttons)
   - PDF timeline shows all pages
   - Annotations stick to correct pages (not just page 1)
   - Annotation markers visible on PDF timeline
   - Clicking timeline navigates to correct page

3. **Annotations**
   - Draw annotations (pencil tool)
   - Add text annotations
   - Annotations persist after page/frame change
   - Annotations load correctly when returning to page/frame
   - Undo/redo works

4. **Comparison Mode**
   - Side-by-side comparison works
   - Overlay comparison works
   - Comparison annotations display correctly

## Project Structure

```
src/
├── components/
│   ├── cells/          # Table cell components
│   ├── layouts/        # Page layout components
│   ├── lists/          # List view components
│   ├── mixins/         # Vue mixins (annotation.js is key)
│   ├── modals/         # Modal dialogs
│   ├── pages/          # Page components
│   ├── previews/       # Preview player components ← IMPORTANT
│   │   ├── PreviewPlayer.vue   # Main preview container
│   │   ├── PreviewViewer.vue   # Handles video/image/PDF/3D
│   │   ├── PdfViewer.vue       # PDF rendering (PDF.js)
│   │   ├── VideoProgress.vue   # Video timeline/scrubber
│   │   ├── PdfProgress.vue     # PDF page timeline
│   │   └── PdfPageNav.vue      # PDF prev/next buttons
│   ├── sides/          # Sidebar components
│   └── widgets/        # Reusable UI widgets
├── lib/                # Utility functions
├── locales/            # i18n translations
├── store/              # Vuex store modules
└── router/             # Vue Router config
```

## Key Files for Annotation System

| File                                        | Purpose                                                 |
| ------------------------------------------- | ------------------------------------------------------- |
| `src/components/mixins/annotation.js`       | Core annotation logic (draw, save, load)                |
| `src/components/previews/PreviewPlayer.vue` | Main preview container, orchestrates annotation display |
| `src/components/previews/PreviewViewer.vue` | Renders video/image/PDF/3D content                      |
| `src/components/previews/PdfViewer.vue`     | PDF rendering with PDF.js                               |
| `src/components/previews/VideoProgress.vue` | Video timeline with frame markers                       |
| `src/components/previews/PdfProgress.vue`   | PDF timeline with page markers                          |

## Annotation Data Structure

```javascript
// Video annotation (time-based)
{
  time: 0.5,              // Seconds into video
  frame: 12,              // Frame number
  drawing: { objects: [...] }  // Fabric.js objects
}

// PDF annotation (page-based)
{
  time: 3,                // Page number (used as lookup key by backend)
  frame: 3,               // Page number (1-indexed)
  drawing: { objects: [...] }
}
```

**Note**: PDF annotations use the page number as both `time` and `frame`. The backend indexes annotations by `time`, so we store the page number there rather than 0. The `findAnnotation()` function in `annotation.js` also matches on `frame` to disambiguate when multiple entries share the same time value.

## Common Issues & Solutions

### PDF annotations not sticking to correct page

**Symptom**: Annotations appear on wrong page or all show on page 1.

**Cause**: Type coercion issue - `annotation.frame` may be string from backend.

**Fix**: Use `Number(annotation.frame) === this.currentPage` instead of strict equality.

### Line ending errors (CRLF)

**Symptom**: ESLint shows hundreds of `prettier/prettier` errors about `Delete ␍`.

**Fix**: Run `npm run lint:fix` or configure git: `git config core.autocrlf false`

### Docker container ports not accessible

**Symptom**: Can't connect to backend API.

**Fix**: Ensure container started with port mapping:

```bash
docker run -d -p 80:80 -p 1080:1080 --name cgwire cgwire/cgwire:latest
```

## Development Tips

1. **Hot Reload**: Vite provides fast HMR - changes reflect immediately
2. **Vue DevTools**: Install browser extension for debugging
3. **Check Console**: Backend errors often logged to browser console
4. **Fabric.js**: Annotations use Fabric.js canvas library with PSBrush for pressure sensitivity

## Recent Changes (January 2025)

- Fixed PDF annotation page binding (type coercion fix)
- Added PDF timeline component (`PdfProgress.vue`) showing pages and annotation markers
- PDF timeline mirrors video timeline UX for consistency
