<p align="center">
  <img src="assets/logo.svg" alt="MARGO" width="420">
</p>

<p align="center"><strong>MARGO helps designers check and refine the details of their logos before delivery.</strong></p>

<p align="center">v0.5.0 is a working early release in private development. The full app currently runs locally.</p>

---

It measures alignment, spacing, proportions, and shapes, then shows what deserves another look and why. The designer decides what to change and what to keep.

MARGO applies to logo work in general. The current v0.5.0 release starts with SVG logos.

![The designer workspace showing findings and a recommended corner radius change on a sample mark](assets/screenshots/workspace-v0.5.0.png)

## What it does

- Imports logo artwork and inspects it without changing the original file.
- Measures alignment, spacing, proportions, shapes, angles, and corner radii.
- Analyzes relationships in the artwork, including repeated geometry and possible inconsistencies.
- Shows construction guides, grids, anchors, and Bézier handles.
- Marks numbered findings on the artwork so related issues can be reviewed together.
- Recommends a specific change when the evidence is strong, and says when a difference is only worth reviewing.
- Explains the design principle behind a finding, with its sources.
- Includes in-app documentation: 37 pages across seven sections on how to use MARGO, the design knowledge behind it, and how each check measures artwork.

A measured difference is not necessarily an error. Uneven spacing, asymmetry, and optical adjustments can all be intentional.

![Clear space and alignment guides on the MARGO logo](assets/screenshots/guides-v0.5.0.png)

## Architecture

MARGO has two main parts:

- A Java 21 geometry engine that imports artwork, measures geometry, and analyzes relationships.
- A Next.js and React web app that presents the workspace, findings, documentation, and recommendations.

The engine produces the measurements. The app uses those measurements, fixed rules, and design knowledge to show what deserves another look and why.

## Design decisions

- A measured difference is not necessarily an error. MARGO reports what it measured and leaves the design decision with the designer.
- Recommendations come from fixed rules and design knowledge.
- MARGO does not generate logos or edit artwork. Designers edit in their own tool and upload the file again.
- Findings stay tied to the artwork, with an explanation of the measurement and the design principle involved.

## Status

The current version is v0.5.0, a working early release in private development. It starts with SVG logos. The full app currently runs locally and is not yet available for public use.

v0.5.0 adds in-app documentation and a redesigned workspace. See the [changelog](CHANGELOG.md) for release history and the [roadmap](ROADMAP.md) for what comes next.

This repository is a product showcase. It does not contain MARGO's source code, and nothing in it is licensed for use, copying, or redistribution. See [LICENSE](LICENSE).

## Limitations

- Some SVG features are not supported yet.
- Recommendations have not yet been validated with independent designers.
- MARGO does not edit the uploaded artwork.
- There is no public demo or video yet. The full app currently runs locally.
