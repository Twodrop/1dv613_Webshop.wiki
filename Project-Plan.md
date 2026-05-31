---
title: Project Plan & Risks
---
## Overview

| | |
|---|---|
| Project name | Webshop |
| Developer | Robin Helander |
| Course | 1DV613 |
| Start date |2026-03-30|
| End date |2026-06-07|

## Scope


**In scope:**
A backend + frontend for a webshop. With continually added features, starting at a products pages and ending with a checkout flow.

**Out of scope:**
Having a properly secured and safe webshop that could actually be used in real life. Since i doubt there would be time, and also from an ethical point of view i lack the confidence to include this in the scope as a novel webdeveloper.

## Milestones

[View milestones](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones)

[Iteration 0](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/1)

| Milestone | Git tag | Due date | Done |
|---|---|---|---|
| [Iteration 0](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/1) | `-` | | ☑ |
| Iteration 1 | `-` | | ☑ |
| [Iteration 2](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/2) | `-` | | ☑ |
| [Iteration 3](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/3) | `-` | | ☑ |
| [Iteration 4](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/4) | `-` | | ☑ |
| [Iteration 5](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/5)| `-` | | ☑ |
| [Iteration 6](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/6) | `-` | | ☑ |
| [Iteration 7](https://gitlab.lnu.se/1dv613/student/rh223ea/project-hub/-/milestones/7) | `-` | | ☐ |
| Final delivery | `v1.0.0` | | ☐ |

## Risks
| Risk | Likelihood (1-3) | Impact (1-3) | Mitigation |
|---|---|---|---|
| Checkout scope grows too large for the remaining time. | 3 | 1 | Push it forward. |
| Backend and frontend integration issues slow down feature delivery. | 2 | 3 | Build and test each feature end to end as soon as the API or view changes are made. |
| Test coverage misses regressions in core webshop flows. | 2 | 3 | Keep Playwright tests for the main paths and add focused tests for new behavior. |

## Definition of Done

An issue is done when:
- [ ] Code is written and pushed.
- [ ] Relevant automated or manual tests pass.
- [ ] The change is reviewed, or self-reviewed if working alone.
- [ ] The change matches the intended iteration scope.
- [ ] Any related documentation or planning notes are updated.
