<div align="center">

# 📐 pdf-polycoords

**Interactive Client-Side PDF Polygon & Coordinate Mapper**

[![GitHub Pages Ready](https://img.shields.io/badge/GitHub%20Pages-Ready-22c55e?style=for-the-badge&logo=github)](https://pages.github.com/)
[![Zero Backend](https://img.shields.io/badge/Backend-Zero%20Infrastructure-6366f1?style=for-the-badge)]()
[![PDF.js](https://img.shields.io/badge/PDF.js-v3.11-f59e0b?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://mozilla.github.io/pdf.js/)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=for-the-badge)](LICENSE)

*Draw custom polygons and bounding boxes over PDF documents, name regions, edit vertices interactively, and export exact coordinates in `JSON` or annotated high-DPI `PNG`/`JPG` images — 100% locally in your browser.*

[Features](#-features) • [Use Cases](#-use-cases) • [Quick Start](#-quick-start-github-pages) • [Controls & Shortcuts](#-controls--keyboard-shortcuts) • [JSON Output](#-json-output-schema)

</div>

---

## 🎯 Overview

**`pdf-polycoords`** is a single-file, zero-dependency web application built for developers, data engineers, and document automation teams who need to map exact geometric regions on PDF files without uploading sensitive documents to external servers.

All PDF rendering, coordinate calculation (`pt` — 1/72 inch), collision-free label placement, and image generation run **100% client-side**.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **🔷 Polygon & Rectangle Tools** | Draw multi-vertex freeform polygons click-by-click or switch to **Rectangle Mode** for rapid click-and-drag bounding boxes. |
| **✏️ Interactive Point Editing** | **Double-click** any mapped region to enter **Edit Mode** — drag vertices in real time, insert midpoints (`+`), or right-click to remove points. |
| **🏷️ Named & Color-Coded Regions** | Assign meaningful labels and custom colors to every region, toggle visibility, duplicate shapes, or filter by current/all pages. |
| **🧭 Dual Coordinate Origins** | Switch seamlessly between **Bottom-Left** (native PDF standard) and **Top-Left** (Web / Canvas / OCR standard) in `pt` units. |
| **🖼️ Smart High-DPI Image Export** | Export annotated pages as **PNG** or **JPG** (`1x`, `2x`, or `3x` scale) with an **auto non-overlapping layout engine** that places `x, y` badges cleanly using leader lines. |
| **📦 Structured JSON Export** | Copy individual region coordinates or export the complete multi-page document mapping (vertices + bounding boxes) as `JSON`. |
| **🌐 Multi-Language Interface** | Instant UI switching between **English**, **Português (BR)**, **Español**, and **Français**. |
| **🔒 100% Private & Static** | Packaged in a single `index.html` file with zero build step — host directly on **GitHub Pages** or open locally offline. |

---

## 💡 Use Cases

* **OCR & Document AI Pipelines:** Define exact extraction zones for invoices, receipts, forms, and utility bills.
* **PDF Template Generation:** Map dynamic text/QR code insertion coordinates before generating PDFs programmatically (`pdf-lib`, `ReportLab`, `FPDF`, `iText`).
* **Visual Documentation & QA:** Export high-resolution annotated screenshots showing exact `(x, y)` coordinates for engineering specs and bug reports.

---

## 🚀 Quick Start (GitHub Pages)

No Node.js, bundlers, or server setup required:

1. **Clone or fork** this repository:
   ```bash
   git clone https://github.com/<your-username>/pdf-polycoords.git
   ```
2. **Host on GitHub Pages:**
   * Open your repository on GitHub and go to **Settings → Pages**.
   * Under **Build and deployment**, select **Deploy from a branch**.
   * Choose `main` and `/ (root)`, then click **Save**.
   * Access your live app at `https://<your-username>.github.io/pdf-polycoords/`.
3. **Run Locally (Optional):**
   * Simply open `index.html` directly in any modern browser.

---

## ⌨️ Controls & Keyboard Shortcuts

| Action | Interaction / Shortcut |
| :--- | :--- |
| **Load PDF** | Click **Open PDF** or drag & drop a `.pdf` file onto the canvas |
| **Add Polygon Vertex** | `Left Click` on the PDF document |
| **Close Polygon** | Click starting vertex (snap), `Double-Click`, or press `Enter` |
| **Undo Last Vertex** | `Backspace` or `Ctrl / Cmd + Z` |
| **Cancel Current Drawing** | `Esc` |
| **Enter Vertex Edit Mode** | `Double-Click` inside an existing polygon (or click the pencil icon) |
| **Move Vertex** | Drag any vertex handle while in Edit Mode |
| **Add Vertex on Edge** | Click the `+` midpoint handle between two vertices |
| **Remove Vertex** | `Right-Click` a vertex handle (minimum 3 vertices required) |
| **Exit Edit Mode** | Press `Enter`, `Esc`, or click outside the active polygon |

---

## 📄 JSON Output Schema

Exported coordinates preserve document metadata, selected origin system, bounding boxes, and ordered polygon vertices in PDF points (`pt`):

```json
{
  "document": "invoice_sample.pdf",
  "totalPages": 1,
  "unit": "pt",
  "coordinateOrigin": "bottom-left",
  "areas": [
    {
      "name": "Customer Tax ID",
      "page": 1,
      "color": "#6366f1",
      "unit": "pt",
      "coordinateOrigin": "bottom-left",
      "boundingBox": {
        "x": 15.0,
        "y": 119.0,
        "width": 290.0,
        "height": 48.5
      },
      "vertices": [
        { "x": 15.0, "y": 167.5 },
        { "x": 305.0, "y": 167.5 },
        { "x": 305.0, "y": 119.0 },
        { "x": 15.0, "y": 119.0 }
      ]
    }
  ]
}
```

---

## 🛠️ Tech Stack

* **[PDF.js v3.11.174](https://mozilla.github.io/pdf.js/)** — Client-side PDF parsing and high-resolution canvas rendering.
* **[Tailwind CSS](https://tailwindcss.com/)** — Utility-first responsive dark interface.
* **HTML5 Canvas & Vanilla ES6+** — Polygon geometry, point-in-polygon hit detection, collision-free label placement with leader lines, and PNG/JPG export.

---

## 📜 License

Distributed under the **MIT License**. Free for personal and commercial projects.