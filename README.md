# Regional Configuration System (Internationalization)

> **Internship project** — built during a software engineering internship at a legal tech company. No proprietary code is shared here; this is a case study of the problem, solution, and impact.

---

Architected a scalable internationalization system enabling new market expansion with zero database changes — built for day-1 extensibility to future regions.

## The Problem

The product was hardcoded with US legal terminology throughout the entire application ("Attorney", "Complaint", "Deposition", etc.). Expanding to new markets required swapping dozens of terms to match regional legal language. A naive find-replace approach would create maintenance debt and make future international expansion increasingly painful.

## The Solution

Designed a config-driven regional terminology system with clean separation of concerns across three phases.

### Phase 1 — Infrastructure Layer
- Built URL-based region detection leveraging existing portal routing
- Created type-safe config files (`usConfig.ts`, `caConfig.ts`) with mappings for 8+ legal terms per region
- Implemented fallback chain: `ENV variable → URL parameter → US default`
- Pure application-layer solution — zero database migrations required

### Phase 2 — UI Integration
- Developed React hooks for injecting regional terminology into components
- Refactored components across the company portal and product
- Standardized terminology keys to `snake_case` convention for consistency
- Added compile-time type safety to catch missing translations at build time

### Phase 3 — Document Generation
- Injected regional terminology into all workflow generation prompts
- Updated blueprint store to include region-specific parameters
- Exported complete terminology maps for backend consumption

## Impact

| Metric | Result |
|---|---|
| Code changes to add a new region | **Zero** — just drop in a new config file |
| UI coverage for regional terminology | **100%** across all user-facing surfaces |
| Future markets supported | Extensible to any region out of the box |

## Technical Highlights

- **URL-based region detection** avoiding database migrations and complex auth changes
- **Config-as-code pattern** making regional rules version-controlled and reviewable in PRs
- **Type-safe terminology lookups** preventing runtime errors from missing translations
- **Separation of concerns** — infrastructure, UI, and document generation layers fully decoupled

## Tech Stack

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![MobX](https://img.shields.io/badge/MobX-FF9955?style=flat&logo=mobx&logoColor=white)

---

**Role:** Sole developer — designed and implemented the full system
**Process:** 3-phase rollout over 4 weeks with incremental deployment
**Outcome:** Enabled new market launch; architecture designed to scale to additional regions
