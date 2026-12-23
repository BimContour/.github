<img src="./logo.svg" width="72" height="72" alt="BimContour logo">

# BimContour

Open-source tools for Autodesk Revit and BIM reporting. Use the Revit plugins to work with model data, or export a model to BimContour Storage for local reporting and 3D review.

## Revit tools

- [Revit Plugins](https://github.com/BimContour/bimcontour-revit-plugins) provides the shared add-in and its production modules. Get the installer from [GitHub Releases](https://github.com/BimContour/bimcontour-revit-plugins/releases/latest).
- [Revit Template](https://github.com/BimContour/bimcontour-revit-template) provides the host infrastructure and a sample module.
- [Plugin catalogue](https://bimcontour.github.io/bimcontour-site/) lists the plugins and links to their releases.

## Local reporting and review

1. [Exporter](https://github.com/BimContour/bimcontour-exporter) publishes Revit model data and geometry.
2. [Storage](https://github.com/BimContour/bimcontour-storage) keeps versioned model exports and serves them through a local REST API.
3. [BI](https://github.com/BimContour/bimcontour-bi) calculates quantities and presents linked reports. [Viewer](https://github.com/BimContour/bimcontour-viewer) displays versioned model geometry in 3D.

For setup and contribution instructions, open the repository for the tool you use.
