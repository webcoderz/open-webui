# Custom Branding Assets

Place your organization's assets here and mount this folder in docker-compose:

```yaml
volumes:
  - ./branding:/app/backend/data/custom-static
```

## Files to add

| File | Purpose |
|------|---------|
| `favicon.png` | Browser tab icon (32x32 or 48x48) |
| `favicon.svg` | Vector favicon |
| `splash.png` | Loading screen logo (light theme) |
| `splash-dark.png` | Loading screen logo (dark theme) |
| `logo.png` | App logo in sidebar |
| `custom.css` | Your custom styles |

See `docs/BRANDING.md` for full documentation.
