# PFP Fit Pal — Remote Image Assets

This public repository stores optimized, non-sensitive visual assets used by the PFP Fit Pal Flutter app.

## Folder structure

```
app_assets/
├── workouts/
├── chase_the_pump/
├── nutrition/
├── articles/
├── ai/
└── popups/
```

## Upload approved WebP files only

Use the **PFP Firebase Approved WebP Assets** package. Keep the original filenames unchanged.

| Folder | Approved WebP files |
|---|---|
| `workouts/` | `Gym_Illustration_02.webp`, `03`, `05`, `06`, `07`, `08`, `13`, `14`, `24`, `28`, `29` |
| `chase_the_pump/` | `Gym_Illustration_25.webp` |
| `nutrition/` | `Gym_Illustration_04.webp`, `16`, `17` |
| `articles/` | `Gym_Illustration_01.webp`, `33` |
| `ai/` | `Gym_Illustration_15.webp` |
| `popups/` | `Gym_Illustration_20.webp`, `21` |

Total: 20 approved images.

Do not upload:
- Popup reference screenshots; rebuild popup UI natively in Flutter and use only the character artwork above.
- Home/onboarding exclusions.
- Review-required images with fixed embedded scores, metrics, phone UI or text.
- The image with other app branding.
- API keys, `.env`, Firebase configuration, private user data or application source code.

## CDN URL convention

After publishing the `v1.0.0` release, the app can use version-pinned URLs:

`https://cdn.jsdelivr.net/gh/danifari723-svg/pfp-fit-pal-assets@v1.0.0/app_assets/<folder>/<filename>.webp`

Publish a new version tag when an asset changes; do not rely on a moving branch URL for production.

## Important

This repository is public. Anyone with an asset URL can read/download the images. It is for static, non-sensitive app artwork only—not user uploads, private content, or secrets.

PFP should download images on first use, persist them in app-specific local storage, and reuse the local copy offline. Images not yet downloaded require an internet connection.
