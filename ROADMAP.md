# MARGO Roadmap

MARGO helps designers check and refine the details of their logos before delivery. It measures alignment, spacing, proportions, and shapes, then shows what deserves another look and why. The designer decides what to change and what to keep.

**Current version:** v0.5.2, a working early release. It is publicly available at https://margo.tools, free for personal and client work, with 50 of 84 checks implemented.

The current v0.5.2 release starts with SVG logos. Supporting other file formats is a later decision. Future versions and priorities may change based on testing with designers. No release dates are set.

## Released

| Version | Milestone |
| --- | --- |
| v0.1.0 | Geometry measurements and construction analysis |
| v0.2.0 | Geometry checks and grouped findings |
| v0.3.0 | Designer workspace |
| v0.4.0 to v0.4.2 | Recommendations based on design knowledge and context |
| v0.5.0 | In-app documentation and redesigned workspace |
| v0.5.1 | Public launch at margo.tools |
| v0.5.2 | Calmer findings and phone fixes |

See the [changelog](CHANGELOG.md) for details and the [README](README.md) for the product overview.

## Upcoming

### v0.6.0: Designer Experience and Validation

- Reduce incorrect warnings on typography and improve handling of optical corrections and intentional differences.
- Improve finding priorities and construction grids.
- Support more of the SVG files that designers use.
- Test MARGO with brand designers and their own logos.

### v0.7.0: Export and Documentation

- Export inspection reports, construction sheets, and clearspace sheets as SVG, PNG, or PDF.
- Choose which layers and measurement units to include.

### v0.8.0: Controlled Corrections

- Preview and apply corrections to corner radii, alignment, spacing, and angles.
- Undo changes, inspect the result again, and export a new file while preserving the original.

Exports and corrections may swap order if designer testing shows that corrections are more valuable.

### v0.9.0: AI-Assisted Explanations

- Explore AI-written explanations that use MARGO's measurements and design knowledge.
- Add this only if testing shows it helps designers. Measurements will continue to come from the geometry engine.

### v1.0.0: Public Product Release

- Make the full app publicly available. **Done in v0.5.1.**
- Protect uploaded artwork and explain how it is handled.
- Provide onboarding and validate the supported workflow with designers.

## Later

These are not assigned to a version:

- Broader support for SVG features and other vector file formats.
- Configurable design checks and brand standards.
- Illustrator and Figma plugins.
- Batch inspection and advanced brand documentation exports.
- Integrations for developers and AI assistants.
- Team workspaces.
