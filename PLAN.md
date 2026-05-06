# Specto — Build Plan

## Vision

AEC teams print drawings. Those drawings sit on desks, get marked up, get lost. Specto turns every printed plan into a live AR portal — point your phone at it and the full Revit model appears, interactive, in 3D. Toggle off walls to see MEP. Adjust opacity on a structural mass. Tap a column to see its properties. All from a browser, no app install.

---

## Components

### 1. Revit Plugin (C#)

What it does:
- Adds a "Publish to Specto" button in the Revit ribbon
- Exports active model geometry as GLTF/GLB, grouped by Revit category (Walls, Floors, Structural Framing, MEP, etc.)
- Captures the current sheet/view as a PNG image target (the printed drawing Specto will recognize)
- Uploads both to the Specto backend
- Returns a QR code the user can print or share

Key Revit API calls:
- `FilteredElementCollector` — collect elements by category
- `ExportContext` / `IExportContext` — geometry export
- `Document.Export` — sheet to image
- Custom GLTF serializer to preserve category grouping as GLTF node names

Files:
```
plugin/
├── Specto.addin              # Revit addin manifest
├── Specto.csproj
├── src/
│   ├── Command.cs           # Entry point, ribbon button
│   ├── Exporter.cs          # Geometry → GLTF conversion
│   ├── ImageCapture.cs      # Sheet → PNG image target
│   ├── Uploader.cs          # POST to backend
│   └── QRDialog.cs          # Show QR result to user
└── lib/
    └── SharpGLTF/           # GLTF serialization library
```

---

### 2. Backend (Node.js + Express)

What it does:
- Receives model + image target from plugin
- Runs mesh optimization (Draco compression, polygon reduction for mobile)
- Stores files in Supabase Storage
- Creates a project record in DB
- Returns session URL + QR code data
- Serves model files to the viewer

API routes:
```
POST /api/projects          — create project, upload model + image target
GET  /api/projects/:id      — get project metadata + asset URLs
GET  /api/projects/:id/model — serve GLB file
GET  /api/projects/:id/target — serve image target PNG
DELETE /api/projects/:id   — cleanup
```

DB schema:
```sql
projects (
  id          uuid primary key,
  name        text,
  created_at  timestamp,
  model_url   text,       -- Supabase Storage URL for GLB
  target_url  text,       -- Supabase Storage URL for image target PNG
  target_width_cm real,   -- physical print width for AR scale
  metadata    jsonb       -- category list, element count, Revit version
)
```

Files:
```
backend/
├── src/
│   ├── index.ts
│   ├── routes/projects.ts
│   ├── services/
│   │   ├── optimizer.ts     # Draco compression, LOD reduction
│   │   ├── storage.ts       # Supabase Storage upload/fetch
│   │   └── qr.ts            # QR code generation
│   └── db/
│       └── schema.sql
├── package.json
└── .env.example
```

---

### 3. Web AR Viewer (Three.js + WebXR)

What it does:
- User opens link on phone (no app install)
- Camera activates, viewer watches for the registered image target
- When drawing is detected, 3D model is anchored and rendered on top
- Floating UI panel: toggle categories on/off, opacity sliders
- Tap any element → property card slides up (name, category, level, dimensions)
- Share button to pass link to teammates

AR approach options (in order of preference):
1. **8th Wall** — best image tracking, web-native, paid ($)
2. **AR.js + A-Frame** — fully free, open source, image targets supported
3. **WebXR Device API** — native browser AR, no SDK, limited image tracking

MVP uses AR.js (free). Swap to 8th Wall if tracking quality is insufficient.

UI controls:
```
┌─────────────────────────────────┐
│  [≡ Layers]   Specto   [⟳ Sync] │  ← top bar
├─────────────────────────────────┤
│                                 │
│        [AR camera view]         │
│     3D model anchored to        │
│         printed drawing         │
│                                 │
└─────────────────────────────────┘

Layers panel (slide in from left):
┌──────────────────┐
│ ☑ Walls          │  toggle
│ ☑ Floors         │  toggle
│ ☑ Structural     │  toggle
│ ☐ MEP            │  toggle
│ ─────────────── │
│ Opacity          │
│ Masses  [====--] │  slider
│ Shell   [======] │  slider
└──────────────────┘

Element tap card:
┌──────────────────────┐
│ Basic Wall           │
│ Level 1 → Level 2    │
│ Height: 3.2m         │
│ Width: 200mm         │
│ Material: Concrete   │
└──────────────────────┘
```

Files:
```
viewer/
├── index.html
├── src/
│   ├── main.ts              # App entry, AR init
│   ├── ar/
│   │   ├── tracker.ts       # Image target detection
│   │   └── anchor.ts        # Model positioning on target
│   ├── scene/
│   │   ├── loader.ts        # Load GLB, parse category groups
│   │   ├── layers.ts        # Show/hide/opacity per group
│   │   └── raycaster.ts     # Element tap detection
│   └── ui/
│       ├── LayersPanel.ts   # Toggle + opacity UI
│       └── PropertyCard.ts  # Element detail card
├── package.json
└── vite.config.ts
```

---

## Build Sequence

### Phase 1 — MVP (weeks 1–3)
- [ ] Revit plugin skeleton (ribbon button, basic geometry export to GLB)
- [ ] Backend: receive upload, store in Supabase, return URL
- [ ] Viewer: load GLB from URL, display in AR on image target (AR.js)
- [ ] End-to-end: export from Revit → scan drawing → see model

### Phase 2 — Interactive (weeks 4–5)
- [ ] Category grouping preserved in GLTF export
- [ ] Layers panel UI — toggle categories
- [ ] Opacity sliders on groups
- [ ] Mesh optimization (Draco compression) in backend

### Phase 3 — Rich Data (weeks 6–7)
- [ ] Element properties exported with geometry (as GLTF extras)
- [ ] Tap element → property card
- [ ] QR code generated and displayed in Revit
- [ ] Session sharing (link + QR)

### Phase 4 — Polish + SaaS (week 8+)
- [ ] Auth (Supabase) — project management dashboard
- [ ] Multiple projects per account
- [ ] Upgrade image tracking to 8th Wall if needed
- [ ] HoloLens / Vision Pro support (stretch)

---

## Key Technical Challenges

**Geometry weight** — Revit models are enormous. Mobile AR needs < 20MB ideally. Solution: Draco mesh compression + LOD reduction in the backend pipeline before serving to the viewer.

**Image target quality** — AR.js image tracking requires high-contrast, detail-rich targets. Architectural drawings work well. Plain white sheets don't. Plugin should warn if the exported sheet is too sparse.

**Scale accuracy** — The physical print size must match the digital model scale. Plugin captures `target_width_cm` (the real-world print width) so the viewer can set the correct AR anchor scale.

**GLTF category grouping** — Standard GLTF exporters flatten everything into one mesh. We need a custom exporter that wraps each Revit category in a named GLTF node so the viewer can reference them independently.

---

## External Dependencies

| Dependency | Purpose | Cost |
|---|---|---|
| SharpGLTF | GLTF serialization in C# | Free |
| AR.js | Web AR image tracking | Free |
| Three.js | 3D rendering | Free |
| Draco | Mesh compression | Free |
| Supabase | DB + Storage | Free tier |
| Vercel | Hosting | Free tier |
| 8th Wall | Upgrade AR tracking (Phase 4) | Paid |

---

## Open Questions

- Revit version targets: 2022? 2024? (API differences matter)
- Distribution: Autodesk App Store or direct installer?
- Pricing model: per seat, per project, or subscription?
- Enterprise angle: integrate with BIM 360 / Autodesk Construction Cloud?
