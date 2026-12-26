<img src="./logo.svg" width="72" height="72" alt="BimContour logo">

# BimContour

Open-source tools for Autodesk Revit and local BIM analytics: from Revit plugins and model export to reports, 3D review, and MCP access for AI agents.

**Explore all eight engineering projects, how they connect, and their detailed web reviews in [English](https://bimcontour.github.io/en/) or [Russian](https://bimcontour.github.io/).**

## BIM analytics

### BimContour BI

Local BIM reporting service: loads models from Tangl Cloud or BimContour Storage into SQLite, calculates quantities by configurable report items, builds quantity matrices and detail sheets, and links report rows to 3D elements. The public release uses a synthetic demo dataset.

[Source code](https://github.com/BimContour/bimcontour-bi) · [Web review](https://bimcontour.github.io/en/projects/bimcontour-bi/) · [Project website](https://bimcontour.github.io/bimcontour-bi/)

### BimContour Exporter

Open Revit add-in that publishes visible elements from the active view, instance and type parameters, materials, built-in quantities, and geometry to BimContour Storage. It reads the Revit document without modifying it.

[Source code](https://github.com/BimContour/bimcontour-exporter) · [Web review](https://bimcontour.github.io/en/projects/revit-data-exporter/)

### BimContour Storage

Local versioned data store and REST API for Revit exports. It accepts uploads from Exporter, keeps immutable model versions in SQLite, and serves rows, parameters, and geometry to BI and Viewer.

[Source code](https://github.com/BimContour/bimcontour-storage) · [Web review](https://bimcontour.github.io/en/projects/bimcontour-storage/)

### BI Platform

Shared server and Vue core for the BimContour BI product line. A product pins the platform as the `platform` submodule, supplies its own data-source adapters and UI profile, and `node platform/build.mjs` composes the runnable application.

[Source code](https://github.com/BimContour/bimcontour-bi-platform) · [Web review](https://bimcontour.github.io/en/projects/bi-platform/)

## Revit development

### BimContour Revit Plugins

Production plugins for Autodesk Revit 2022–2027 with one shared installer. The public catalogue presents 18 tools across classification and schedules, parameters, model validation, technical and economic indicators, model care, and modelling. The latest release is [v1.0.3](https://github.com/BimContour/bimcontour-revit-plugins/releases/latest).

[Source code](https://github.com/BimContour/bimcontour-revit-plugins) · [Web review](https://bimcontour.github.io/en/projects/bimcontour-revit-plugins/) · [Plugin catalogue](https://bimcontour.github.io/bimcontour-site/)

### BimContour Revit Template

Starter platform for custom Autodesk Revit 2022–2027 plugins: host, shared ribbon and windows, Debug hot reload, ribbon settings, a Sample module, and the built-in MCP bridge. The production plugins repository includes the template as the `template` submodule.

[Source code](https://github.com/BimContour/bimcontour-revit-template) · [Web review](https://bimcontour.github.io/en/projects/bimcontour-revit-template/)

### BimContour MCP

MCP bridge between an AI client and the active Revit model: a loopback-only local TCP bridge plus a stdio server for Claude Desktop, Claude Code, Cline, and other clients. The agent can read the model, invoke plugin skills, and use 101 tools of the `revit_*` command core.

MCP is part of Revit Template: its sources live in `src/BimContour.Revit.Mcp`, `.Mcp.Core`, and `.Mcp.Server`. Before connecting an AI client, review the Commands tab: the documented default “Power mode” allows model changes and C# execution through `send_code`.

[Source code](https://github.com/BimContour/bimcontour-revit-template/tree/main/src/BimContour.Revit.Mcp) · [Web review](https://bimcontour.github.io/en/projects/mcp/)

## 3D viewing

### BimContour Viewer 3D

Open Vue 3 and Three.js viewer for BIM geometry from BimContour Storage. It supports meshes and bounding boxes, multiple model versions in one scene, element selection, and two-way selection sync with BI tables. It runs as a standalone demo and as an embedded component in BI.

[Source code](https://github.com/BimContour/bimcontour-viewer) · [Web review](https://bimcontour.github.io/en/projects/bim-viewer/)

## How the projects connect

- **Data:** Revit → Exporter → Storage → BI and Viewer 3D. BI can also read data from Tangl Cloud; Viewer is embedded in BI and also runs standalone.
- **Development:** Revit Template → Revit Plugins and MCP; BI Platform → BimContour BI.

The source code is released under the MIT licence. See each repository’s README for setup, contribution, and security guidance.
