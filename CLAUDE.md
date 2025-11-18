# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

The OpenAI Apps Directory Kit is a monorepo containing React directory widgets and a companion MCP (Model Context Protocol) server. It enables building specialized directory-style ChatGPT apps without managing separate hosting for front-end assets.

### Architecture

- **Frontend Widgets** (`src/`): Four React widgets that render directory data in different formats
  - `directory-map`: Interactive map view with Mapbox GL integration
  - `directory-list`: List view with filtering capabilities
  - `directory-carousel`: Horizontal scrolling card carousel
  - `directory-albums`: Gallery-style album viewer with fullscreen capabilities

- **MCP Server** (`directory_server_node/`): Node.js server that serves widget assets and provides directory data via MCP protocol
  - Hot-reloads config and data changes
  - Serves static widget assets with hashed filenames
  - Integrates with Supabase for data persistence (optional)

- **Build System**: Custom Vite configuration that builds each widget independently into hashed bundles in `assets/`

## Development Commands

### Main Project
```bash
# Install dependencies (covers both widgets and MCP server)
pnpm install

# Start widget dev server with hot reloading
pnpm run dev
# Serves at http://localhost:4044
# Browse widgets at http://localhost:4044/

# Build widget bundles for ChatGPT production
pnpm run build
# Outputs hashed bundles to assets/
# Restart MCP server after building to pick up new assets

# Type checking
pnpm run tsc
```

### MCP Server
```bash
cd directory_server_node

# Start MCP server
pnpm start
# Listens on port 8000 by default

# Type checking/linting
pnpm run lint
```

### Testing Workflow
The MCP server must be publicly accessible for ChatGPT integration:
```bash
# Expose MCP server with ngrok
ngrok http 8000
# Use the HTTPS URL with /mcp appended for ChatGPT connector
```

## Configuration

### Directory Configuration (`directory_server_node/config/directory.json`)
- Contains app copy, branding, theming, field mappings
- Hot-reloaded by both dev server and MCP server
- Maps data fields to UI components

### Directory Data (`directory_server_node/data/directory-places.json`)
- Fallback dataset used when Supabase is not configured
- Bundled JSON data served by MCP server
- Hot-reloaded during development

### Supabase Integration
Create `.env` in `directory_server_node/`:
```
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE_KEY=your_service_key
```
When missing, server automatically falls back to bundled JSON data.

## Widget Architecture

All widgets share common patterns:
- Use `use-widget-props.ts` to access OpenAI tool output data
- Use `use-widget-state.ts` for internal state management
- Support both inline and standalone display modes
- Responsive design with Tailwind CSS
- Hot reloading during development with live data injection

### Data Flow
1. MCP server receives directory data from ChatGPT
2. Widgets receive data via `window.openai.toolOutput`
3. Dev server injects live data during development via `buildDevStructuredContent()`
4. Widgets render using shared utilities in `directory-utils.ts`

## Build Process Details

The build system (`build-all.mts`) creates independent, self-contained bundles for each widget:
- Each widget gets its own JS, CSS, and HTML file
- Files are hashed for cache busting
- All dependencies are inlined for ChatGPT compatibility
- Final HTML files bundle CSS/JS inline for easy MCP delivery

The Vite dev server provides multi-entry development endpoints, automatically detecting widget entries and serving them at `/<widget>.html` with hot reloading.