# Stage 2 UI review

The desktop workspace uses a three-pane layout: navigation, searchable item list, item details. At narrow widths, the list and detail are separate views. Personal and department navigation, favorite filtering, type filters, search, editable sample metadata, demo reveal/copy, and lock/unlock preview are interactive.

## UI decisions

- Segoe UI as the consistent system font, neutral surfaces, restrained teal accent.
- React Bits AnimatedContent uses GSAP for short entrances and detail transitions. Reduced-motion preferences disable entrance movement.
- No real authentication, encryption, secret storage, sessions, authorization or departmental access enforcement. Settings display the planned features as unimplemented. Demo values and changes are held in memory only.

## Review commands

- `npm ci`
- `npm run dev`
- `npm run build`

The initial build was successful locally. The compiled standalone HTML was rendered in Chromium at 1440 × 900 and visually inspected. Interaction testing remains outstanding. No installer exists yet.