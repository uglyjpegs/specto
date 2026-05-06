# Specto

> Scan your printed drawings. See your Revit model in 3D. Edit it live.

Specto is a web-based AR BIM viewer with a companion Revit plugin. Point your phone at a printed floor plan and see the full 3D model rise from the paper — then toggle layers, adjust opacity, tap elements for properties, all in real time. No app install required.

---

## How It Works

1. **Revit Plugin** — one-click export from Revit. Packages the model as GLTF with categories preserved, registers the floor plan drawing as an image target, generates a shareable QR code.
2. **Processing Backend** — receives the export, optimizes geometry for mobile, stores the model and image target, returns a session link.
3. **Web AR Viewer** — user opens the link, scans the drawing, model appears in 3D anchored to the paper. Full layer controls in an overlay UI.

---

## Repo Structure

```
specto/
├── plugin/          # C# Revit plugin (.NET, Revit API)
├── backend/         # Node.js processing + API server
├── viewer/          # Web AR viewer (Three.js + WebXR/8th Wall)
├── docs/            # Architecture diagrams, API specs
└── PLAN.md          # Full build plan
```

---

## Tech Stack

| Layer | Tech |
|---|---|
| Revit Plugin | C# / .NET 4.8, Revit API 2024+ |
| Export Format | GLTF 2.0 / GLB (with category metadata) |
| Backend | Node.js + Express |
| Storage | Supabase Storage (or S3) |
| AR Runtime | 8th Wall (Web AR) or AR.js (open source) |
| 3D Engine | Three.js |
| Auth/DB | Supabase |
| Deployment | Vercel (viewer + backend) |

---

## Status

`planning` — See [PLAN.md](./PLAN.md) for full build breakdown.
