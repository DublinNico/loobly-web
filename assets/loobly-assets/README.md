# Loobly artwork

Exported from the Loobly wireframes. All colours come from the Bean pantry palette in `CLAUDE.md`.

## Where it goes in the Expo project

Copy the folders into `assets/` so you end up with:

```
assets/
  images/        ← app icon, adaptive icon, splash, notification icon, favicon
  svg/           ← vector sources (use these with react-native-svg)
  png/           ← @3x PNGs if you need bitmaps
```

### `images/` (used by app.json)

| File | Size | Use |
|---|---|---|
| `icon.png` | 1024×1024 | App icon: Gus on olive |
| `adaptive-icon.png` | 1024×1024, transparent | Android adaptive icon foreground (Gus sits inside the safe zone) |
| `monochrome-icon.png` | 1024×1024, transparent | Android 13+ themed icon |
| `splash-gus.png` | 1024×1024, transparent | Native splash image (Gus waving, white outline) |
| `notification-icon.png` | 96×96, white on transparent | Android notification icon |
| `favicon.png` | 48×48 | Web favicon |

Suggested `app.json` settings:

```json
{
  "expo": {
    "icon": "./assets/images/icon.png",
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "monochromeImage": "./assets/images/monochrome-icon.png",
        "backgroundColor": "#4E7A22"
      }
    },
    "web": { "favicon": "./assets/images/favicon.png" },
    "plugins": [
      ["expo-splash-screen", {
        "image": "./assets/images/splash-gus.png",
        "imageWidth": 220,
        "resizeMode": "contain",
        "backgroundColor": "#4E7A22"
      }],
      ["expo-notifications", {
        "icon": "./assets/images/notification-icon.png",
        "color": "#4E7A22"
      }]
    ]
  }
}
```

## `svg/`

| Folder | Contents |
|---|---|
| `gus/` | Gus moods: `happy` (Today), `waving` (onboarding), `cheering` (Saved), `thinking` (empty states), `on-olive` (launch screens). All share one viewBox, so they swap cleanly. |
| `brand/` | "Loobly" wordmark in olive, white and ink, converted to outlines, so no font is needed |
| `bristol/` | Bristol types 1–7, coloured by zone: terracotta = constipated, olive = healthy, light teal = soft, teal = diarrhoea |
| `icons/` | Tab bar, top bar (streak, XP, water), quick-log buttons, drink types, badge, undo, lock, close, back |
| `mood/` | Check-in faces 1–5 |
| `app/` | Vector sources for the icon, adaptive icon, splash and notification icon |

For `components/Mascot.tsx`, copy the shapes from the `gus/*.svg` files into react-native-svg elements (`Path`, `Ellipse`, `Circle`). The mood variants only change the eyes, mouth and arms.

## `png/`

The same artwork as PNGs at @3x (for example, Gus is 360 px wide and the icons are 72 px).

## Licence

Original artwork for Loobly. Copyright (c) 2026 Tony Nicoletti. All rights reserved.
