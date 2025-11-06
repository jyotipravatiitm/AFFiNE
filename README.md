# Barebone Notion Competitor

A super fast, minimal, local-first document editor built on the AFFiNE codebase.

## What's Included

This is a stripped-down version of AFFiNE focused on core functionality:

- **Rich Document Editor** - Powered by BlockSuite
- **Local Storage** - IndexedDB-based persistence
- **Workspace Management** - Organize your documents
- **Modern UI** - Clean, responsive interface with dark/light themes
- **Fast Performance** - Minimal dependencies, optimized build

## What's Removed

To achieve maximum speed and simplicity, we removed:

- ❌ Backend server (no cloud sync)
- ❌ Desktop/Electron app (web-only)
- ❌ Authentication/user accounts
- ❌ Real-time collaboration
- ❌ AI features
- ❌ Analytics and telemetry
- ❌ Internationalization (English only)
- ❌ Templates

## Quick Start

### Prerequisites

- Node.js < 21.0.0
- Yarn 4.1.1

### Installation

```bash
# Install dependencies
yarn install

# Start development server
yarn dev

# Build for production
yarn build
```

### Development

The app will be available at `http://localhost:8080`

## Project Structure

```
packages/
├── frontend/
│   ├── core/         # Main web application
│   └── component/    # Shared UI components
└── common/
    ├── infra/        # Core infrastructure
    ├── env/          # Environment configuration
    ├── debug/        # Debug utilities
    ├── theme/        # Theming system
    ├── y-indexeddb/  # Yjs IndexedDB adapter
    └── y-provider/   # Yjs provider protocol
```

## Architecture

- **Frontend Framework**: React 18.2
- **State Management**: Jotai
- **Document Engine**: BlockSuite (CRDT-based)
- **Storage**: Local IndexedDB via Yjs
- **Build Tool**: Webpack 5
- **Styling**: Vanilla Extract + Emotion

## License

MIT

## Original Project

Based on [AFFiNE](https://github.com/toeverything/AFFiNE) - A privacy-focused, local-first workspace
