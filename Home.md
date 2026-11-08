# Open MABEL Safety Edition · Visual Engineering Wiki

**Safety-Enabled Robotics · Learn → Design → Implement → Verify → Maintain**

This version-controlled documentation hub is the source for a future GitHub Wiki. It links directly to engineering artifacts in this repository, so diagrams, guides, and evidence can be reviewed together.

## Standards-driven process library

[**Explore the controlled process library**](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Process-Library) · [Master register](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/wiki/processes/process-register.csv) · [Standards register](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/wiki/processes/standards-register.csv)

Five foundational procedures are drafted for technical review. The full 36-process register tracks remaining work.

## Start here

| Guide | What you will learn | Primary artifact |
|---|---|---|
| [Getting oriented](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Getting-Oriented) | Platform boundaries, current vs proposed design | [Item definition](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/safety/00_item_definition/item_definition.md) |
| [Risk assessment](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Risk-Assessment) | Hazard → risk reduction → requirements | [Hazard register](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/safety/01_risk_assessment/hazard_register.csv) |
| [Safety architecture](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Safety-Architecture) | Application control vs independent safety authority | [Architecture](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/safety/03_safety_architecture/architecture.md) |
| [Safety requirements](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Safety-Requirements) | Traceability and acceptance criteria | [Requirements](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/safety/02_safety_requirements/safety_requirements.csv) |
| [Verification and evidence](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Verification-and-Evidence) | Test planning and evidence linkage | [Verification plan](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/safety/07_verification_validation/verification_plan.md) |
| [Contributing visual docs](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Visual-Authoring-Guide) | SVG animation, accessibility and review rules | [Visual assets](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/README.md) |

## Four core process modules

| Module | Animated workflow | Static fallback | Editable template |
|---|---|---|---|
| [Risk assessment](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Risk-Assessment) | [Play/view](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/risk-assessment-animated.svg) | [SVG](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/risk-assessment-static.svg) | [CSV](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/wiki/templates/risk-review-template.csv) |
| [Safety requirements](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Safety-Requirements) | [Play/view](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/safety-requirements-animated.svg) | [SVG](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/safety-requirements-static.svg) | [CSV](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/wiki/templates/requirements-review-template.csv) |
| [Safety architecture](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Safety-Architecture) | [Play/view](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/safety-architecture-animated.svg) | [SVG](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/safety-architecture-static.svg) | [CSV](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/wiki/templates/architecture-decision-template.csv) |
| [Verification & evidence](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/wiki/Verification-and-Evidence) | [Play/view](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/verification-evidence-animated.svg) | [SVG](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/verification-evidence-static.svg) | [CSV](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/wiki/templates/evidence-record-template.csv) |

These diagrams illustrate processes rather than verified robot capabilities. SVG animation may be disabled by GitHub's image proxy; open the raw SVG or use the static fallback for consistent display.

## Animated process map

![Animated safety engineering lifecycle](https://raw.githubusercontent.com/TomcoGame/Open-MABEL-Safety-Edition/main/docs/assets/wiki/safety-lifecycle-animated.svg)

[Open the standalone animated SVG](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/safety-lifecycle-animated.svg) · [Static fallback](https://github.com/TomcoGame/Open-MABEL-Safety-Edition/blob/main/docs/assets/wiki/safety-lifecycle-static.svg)

> Some GitHub views suppress SVG animation. All essential labels, arrows and statuses remain visible without motion.

## Documentation standard

Every process guide must define: **purpose → scope → inputs → responsible roles → activities → decisions → outputs → traceability → verification → change control**. Link to actual repository artifacts. Distinguish baseline functionality from proposed integration. Do not infer completed verification from illustrations.

## Roadmap

1. Baseline process guides and cross-links (this release)
2. One process infographic and one accessible animated SVG per guide
3. Worked examples using stable hazard/requirement/test identifiers
4. Review workflow and publication into GitHub Wiki
