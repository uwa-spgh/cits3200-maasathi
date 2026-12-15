## Application Icons and Splash Screens

The `assets/` directory contains the master artwork used to generate application icons and splash screens. Always update these source images before regenerating platform-specific resources.

| Source file | Purpose |
|---|---|
| `assets/icon-only.png` | Standard application icon |
| `assets/icon-foreground.png` | Android adaptive icon foreground |
| `assets/icon-background.png` | Android adaptive icon background |
| `assets/splash.png` | Light-mode splash screen |
| `assets/splash-dark.png` | Dark-mode splash screen |

### Generate Native Assets

Native icons and splash screens are generated using `@capacitor/assets`. Run the appropriate command from the repository root.

**Android:**

```bash
npx capacitor-assets generate --android
```

**iOS:**

```bash
npx capacitor-assets generate --ios
```

**Both platforms:**

```bash
npx capacitor-assets generate --android --ios
```

These commands regenerate both icons and splash screens for the selected platforms.

### Generate Web Icons

The `icons/` directory contains WebP versions of the application icon, including the icon displayed in this README.

Regenerate these using ImageMagick:

```bash
for size in 48 72 96 128 192 256 512; do
    magick assets/icon-only.png \
        -resize "${size}x${size}" \
        "icons/icon-${size}.webp"
done
```

ImageMagick can be installed on macOS using `brew install imagemagick`.

### Maintaining Artwork

- Treat `assets/` as the single source of truth for application branding.
- Avoid manually editing generated platform resources.
- Commit both the updated source artwork and generated resources.
- Rebuild and verify the application on each affected platform.