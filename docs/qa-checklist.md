# QA checklist

| Check | Status |
|---|---|
| Phase 1 project opens / refreshes without errors | PASS (reported by user) |
| Report JSON against Microsoft PBIR schemas | STATICALLY CHECKED, 81 files valid |
| Desktop visuals do not overlap, stay on canvas | STATICALLY CHECKED |
| Report pages open and render | NOT TESTED |
| HTML Content KPI strips | NOT TESTED |
| New DAX measures | NOT TESTED |
| Reference totals match Power BI | NOT TESTED |
| Slicers and synced slicers | NOT TESTED |
| Cross-filtering | NOT TESTED |
| Mobile layout | NOT TESTED |
| Power BI Service | NOT TESTED |

## Navigation (native page navigator on every page)
| From | To | Result |
|---|---|---|
| Any page | Overview, Profitability, Returns & Shipping | NOT TESTED |

Slicer selections are expected to persist across pages (synced).

## Interactions to verify (Power BI defaults, cross-highlight/filter)
| Page | Click | Expected | Result |
|---|---|---|---|
| Overview | segment, category, region | KPI strip and other visuals follow | NOT TESTED |
| Profitability | sub-category, discount, point, state | KPI strip and other visuals follow | NOT TESTED |
| Returns & Shipping | region, category, ship mode, sub-category, customer | KPI strip and other visuals follow | NOT TESTED |
