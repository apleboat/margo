<p align="center">
  <img src="assets/logo.svg" alt="MARGO" width="420">
</p>

<p align="center"><strong>MARGO helps designers check and refine the details of their logos before delivery.</strong></p>

<p align="center">Try MARGO: <a href="https://margo.tools">https://margo.tools</a></p>

---

It measures alignment, spacing, proportions, and shapes, then shows what deserves another look and why. The designer decides what to change and what to keep.

MARGO applies to logo work in general.

![MARGO live findings](assets/screenshots/margo-findings-live.png)

## What it does

- Imports logo artwork and inspects it without changing the original file.
- Measures alignment, spacing, proportions, shapes, angles, and corner radii.
- Analyzes relationships in the artwork, including repeated geometry and possible inconsistencies.
- Shows construction guides, grids, anchors, and Bézier handles.
- Marks numbered findings on the artwork so related issues can be reviewed together.
- Recommends a specific change when the evidence is strong, and says when a difference is only worth reviewing.
- Explains the design principle behind a finding, with its sources.
- Includes in-app documentation: 38 pages across seven sections on how to use MARGO, the design knowledge behind it, and how each check measures artwork.

Uneven spacing, asymmetry, and optical adjustments can all be intentional.

![MARGO live blueprint](assets/screenshots/margo-blueprint-live.png)

## Architecture

MARGO has two main parts:

- A Java 21 geometry engine that imports artwork, measures geometry, and analyzes relationships.
- A Next.js and React web app that presents the workspace, findings, documentation, and recommendations.

The Java engine runs the measurements, fixed rules, and design-knowledge policy. The Next.js app displays the workspace, findings, and docs.

## Design decisions

- A measured difference is not necessarily an error. MARGO reports what it measured and leaves the design decision with the designer.
- Recommendations come from fixed rules and design knowledge.
- MARGO does not generate logos or edit artwork. Designers edit in their own tool and upload the file again.
- Findings stay tied to the artwork, with an explanation of the measurement and the design principle involved.

## Status

MARGO is publicly available at https://margo.tools, free for personal and client work, with 50 of 84 checks implemented. It starts with SVG logos.

No account is required. Uploaded SVGs are processed in memory and not stored on MARGO's servers.

The current version is v0.5.2. It separates notes and tiny differences from what is worth reviewing, and shows distances as a share of the logo's width. See the [changelog](CHANGELOG.md) for release history and the [roadmap](ROADMAP.md) for what comes next.

This repository is a product showcase. It does not contain MARGO's source code, and nothing in it is licensed for use, copying, or redistribution. See [LICENSE](LICENSE).

## Limitations

- Some SVG features, such as live text, embedded images, and nested SVGs, are not supported yet.
- Recommendations have not yet been validated with independent designers.
- MARGO does not edit the uploaded artwork.

