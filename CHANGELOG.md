# Changelog

Release notes for MARGO. See the [README](README.md) for the product overview and the [roadmap](ROADMAP.md) for planned work.

## v0.5.2 (January 1, 2027)

Makes the list of findings calmer. The checks are unchanged.

### Added

- Distances also show how much of the logo's width they are.
- A line under the findings says whether the whole file was checked.
- Blueprint says when a logo has no circles or straight edges, and what the blue curves are.
- When two edges don't line up, the advice says which shape to move where.

### Changed

- Findings that MARGO says to keep are now notes, and tiny differences are grouped under "Minor, likely optical". Neither counts as something to review.
- Circles are easier to see in Blueprint.
- Groups in the findings list can be open together, and long descriptions are no longer cut off.
- On phones, hints say what to tap, and labels and buttons stay off the spot being inspected.
- Keyboard access is better, and pages no longer jump while they load.

## v0.5.1 (January 1, 2027)

MARGO is now available to everyone at https://margo.tools. It is free for personal and client work, with no login. 50 of 84 checks are implemented.

### Added

- Public hosting, a landing page, Terms of Service, a Privacy Policy and a site footer.
- A Roadmap page in the docs.
- Settings pages: choose what MARGO looks for, how strict the checks are and how logos look when you open them.
- Backups of every logo, past check and decision, which can be added to any browser.
- Close-up views that show where an edge should be and how far off it is.
- Keyboard shortcuts for opening findings, fitting the logo and uploading.
- Three checks: the corners of nested rounded shapes, shapes drawn twice in the same place, and sides that almost meet.

### Changed

- The workspace has a new design. Findings are numbered squares on the artwork with a matching list below it. This replaces the Tray, Loupe and Proof layouts.
- Mark as intentional is now the one decision in the workspace. It replaces accept, ignore and choose another value.
- Pointed and round letters that pass the flat ones by a usual amount are no longer flagged as off-center.

## v0.5.0 (December 2026)

Adds in-app documentation and a new workspace design. The checks are unchanged.

### Added

- Documentation inside the app: how to use MARGO, the design principles behind it, and the rule and calculation behind each check.
- A link from each finding's details to the page that explains how it is measured.

### Changed

- A new look for the designer workspace. Blue marks what is selected and orange marks findings.
- Finding cards show their category, and their crops show the measured values.

## v0.4.2 (December 2026)

Decides what is worth a designer's attention.

### Added

- One outcome for each problem: recommended change, worth reviewing or supported variation.
- Specific recommendations, such as changing one corner radius to match the others. They appear only when most matching parts agree and no known exception fits.
- Accept, ignore or choose another value. Every decision can be undone.

### Changed

- Findings that describe one problem are one card.
- Very small differences no longer appear in the designer workspace.

### Known limitations

- Recommended changes have not been proven on a wide set of real logos yet.
- MARGO does not edit the SVG. Accepted changes are saved as a list.

## v0.4.1 (December 2026)

### Added

- An explanation of the design principle behind a finding, with its sources.

## v0.4.0 (December 2026)

Adds design knowledge to the measurements.

### Added

- A library of design principles collected from published sources.
- Target values based on the pattern in the artwork.
- Known exceptions, such as nested corners and overshoot.
- An overshoot check for round and pointed shapes.

## v0.3.0 (December 2026)

Makes what MARGO already does easier to understand. The measurements are unchanged.

### Added

- A canvas-first designer workspace. It runs a default inspection automatically, with no settings to configure.
- Numbered finding markers on the artwork, and a short inspection panel that shows more detail on request.
- Tray, Loupe and Proof layouts for reviewing findings.
- Findings, Grid, Guides, Clear space and Construction toggles.
- Keyboard navigation: the arrow keys step through findings and Escape clears the selection.
- A separate Debug workspace with every inspection setting and the full report. It is now a local development tool and is not available on margo.tools.

### Changed

- Both workspaces share the file library, reports and acknowledgements. A finding marked intentional in one is marked in the other.

## v0.2.0 (December 2026)

Adds the Geometry Linter.

### Added

- Geometry Linter with 33 checks across integrity, angles, alignment, curves, corner radii, spacing, stroke thickness, proportions, grid and lockup.
- Inspection profiles that choose which checks run and with which tolerances.
- Findings grouped by what they share, so one underlying issue is not reported many times.
- Stable result ids, so a finding keeps its identity between inspections and can be acknowledged.
- A coverage statement that says what an inspection could and could not evaluate.
- Review view for designers and Debug view with full measurement detail. Debug is now a local development tool and is not available on margo.tools.
- Findings highlighted on the artwork.

### Changed

- Strokes are measured as their painted outlines, not their center lines.
- An inspection whose results are inconclusive is reported as incomplete.

### Known limitations

- Some SVG features are not supported yet.
- Not every geometric difference can be evaluated automatically.

## v0.1.0 (December 2026)

The first development milestone. It covers geometry, measurement and inspection.

### Added

- Open SVG logos in the browser workspace. Files are kept in a local library in the browser.
- Construction view with circles, edge lines, angles, alignment, spacing, sizes, clear space, anchors and handles.
- Measurements in units of the logo itself, so results do not depend on zoom or pan.
- Near-miss detection for values that are almost, but not exactly, equal.
- Inspection results that rank findings by how much evidence supports them.
- Logo analysis for base grid, construction, lockup and clear space.
- Manual edge comparison with an adjustable tolerance.

### Known limitations

- Some SVG features are not supported yet.
- Not every geometric difference can be evaluated automatically.
