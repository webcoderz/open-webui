# Open WebUI Branding & Custom Styling

This guide explains how to customize Open WebUI with your organization's logos, favicons, and styles when running in Docker Compose.

## Quick Start: Docker Compose Mount

1. Create a folder with your custom assets (e.g. `./branding/`)
2. Add the volume mount to your `docker-compose.yaml`
3. Restart the container

### File Structure

Place your files in a `custom-static` directory. These files **override** the defaults:

```
./branding/
├── favicon.png          # Browser tab icon (32x32 or 48x48 recommended)
├── favicon.svg          # Vector favicon
├── favicon.ico          # Legacy favicon
├── favicon-96x96.png    # Larger favicon variant
├── apple-touch-icon.png # iOS home screen (180x180)
├── splash.png           # Loading screen logo (light theme)
├── splash-dark.png      # Loading screen logo (dark theme)
├── logo.png             # App logo (sidebar, etc.)
├── custom.css           # Your custom styles (loaded on every page)
└── web-app-manifest-*.png  # PWA icons (192x192, 512x512)
```

### docker-compose.yaml Example

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    volumes:
      - open-webui:/app/backend/data
      # Mount your branding assets - they override defaults at startup
      - ./branding:/app/backend/data/custom-static
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
      - WEBUI_NAME=My Company AI    # App name in UI
    ports:
      - "3000:8080"
    restart: unless-stopped
```

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `WEBUI_NAME` | Application name shown in UI, login screens, etc. | `My Org AI` |
| `CUSTOM_STATIC_DIR` | Override the default path for branding assets | `/app/backend/data/custom-static` |

## Key Files to Customize

| File | Purpose |
|------|---------|
| `favicon.png` | Browser tab icon, default profile image |
| `favicon.svg` | Scalable favicon |
| `splash.png` | Logo shown during app load (light mode) |
| `splash-dark.png` | Logo shown during app load (dark mode) |
| `logo.png` | Logo in sidebar, metadata, Swagger |
| `custom.css` | Global CSS overrides – colors, fonts, layout |

## Custom CSS

The app loads `/static/custom.css` on every page. Use it to override styles:

```css
/* Example: Change primary accent color */
:root {
  --color-primary-500: #2563eb;
  --color-primary-600: #1d4ed8;
}

/* Override logo size in sidebar */
img[src*="logo.png"] {
  max-height: 2.5rem;
}
```

Use browser DevTools to inspect elements and find the CSS variables/selectors to override.

## Alternative: Custom Dockerfile

If you prefer to bake branding into the image (no runtime mount):

```dockerfile
FROM ghcr.io/open-webui/open-webui:main

# Override static assets at build time
COPY favicon.png /app/build/static/favicon.png
COPY splash.png /app/build/static/splash.png
COPY splash-dark.png /app/build/static/splash-dark.png
COPY custom.css /app/build/static/custom.css
```

Then build and run:

```bash
docker build -t my-org-openwebui .
docker run -d -p 3000:8080 -v open-webui:/app/backend/data my-org-openwebui
```

## Notes

- **Mount path**: The default `custom-static` path is `DATA_DIR/custom-static` = `/app/backend/data/custom-static`
- **Startup order**: Branding files are applied at container startup, after the default static files are copied
- **Persistence**: When using the data volume, `custom-static` can live inside it or be a separate bind mount
- **WEBUI_NAME**: Set via env var; appears in page titles, login screens, and PWA metadata
