# PowerBULL Egypt — Creative Assets

> **Document status:** Folder guide. This folder is empty apart from this file. Existing creative assets are stored in `brand/` and `events/` (listed below).

## 1. Purpose

Source and exported files for PowerBULL photography, video and design work: product shots, automotive photography, campaign visuals and video edits.

## 2. Existing Assets in the Repository

| Asset | Location | Contents |
|---|---|---|
| Logo | [`brand/powerbull logo.png`](../brand/powerbull%20logo.png) | Official PowerBULL logo (PNG) |
| Brochure | [`brand/brochure.pdf`](../brand/brochure.pdf) | 12-page bilingual (EN/AR) product brochure, A4 |
| Event photos | [`events/X-MASS2026/`](../events/X-MASS2026) | 12 photos of the PowerBULL stand, products and cars |

## 3. Folder Structure

```text
creative/
├── README.md
├── photography/
│   ├── products/     # Packshots and product lifestyle photos
│   └── automotive/   # Cars, engines, customer vehicles
├── video/
│   ├── raw/          # Original footage (Git LFS)
│   └── edits/        # Final exported videos
├── design/
│   ├── source/       # Editable files (PSD, AI, Figma exports)
│   └── exports/      # Final PNG / JPG / PDF
└── templates/        # Reusable post, story and print templates
```

## 4. File Naming

Use `YYYY-MM-DD_subject_version.ext`, in lowercase with hyphens, for example:

```text
2027-01-15_ethanol-1l-packshot_v2.jpg
2027-02-03_tyre-shine-reel_final.mp4
```

Rename camera or social-media filenames (such as `619353307_1210293007972131_..._n.jpg`) when adding them.

## 5. Visual Standards

Follow [`brand/README.md`](../brand/README.md#5-visual-identity-guidelines). In short:

- **Products:** clean, controlled lighting; labels fully readable; packaging accurate.
- **Automotive:** a mix of daily drivers and modified cars; cinematic but realistic.
- **Logo:** use only the original file; never stretch, recolour or redraw it.
- **AI-generated images:** preserve exact packaging, labels and the official logo; no distorted or invented text.

## 6. Large Files

Video, raw photos and design source files can be large. Before adding them, set up Git LFS:

```bash
git lfs install
git lfs track "*.mp4" "*.mov" "*.psd" "*.ai" "*.tif"
git add .gitattributes
```

Files already committed (such as the event JPGs) are not moved to LFS automatically.
