# Skill Enhancement Feedback: Daniel Priestley Business Mentor

## 1. Classification Rationale
**Tier:** 2 (Domain-specific)
**Rationale:** The `daniel_priestley_business_mentor` skill requires specific domain knowledge of a recognized individual's proprietary business and marketing methodologies (Key Person of Influence, 7-11-4, Product Ecosystem). It focuses on particular use cases (entrepreneurship, personal branding, scaling) rather than being a broad, generic utility. Therefore, it requires a 150-300 character description limit.

## 2. Description Changes
- **Original Length:** 548 characters
- **New Length:** 281 characters (excluding ALWAYS rule)
- **Modifications:** Rewrote the description to be more concise and explicit about when to trigger the skill. Highlighted the primary keywords that users would type ("daniel priestley", "kpi", "7-11-4", "product ecosystems"). Added an ALWAYS rule to enforce diagnosing the user's business bottleneck first.

## 3. Structural Standardization
- Added `Overview` section to establish the premise.
- Added `When to Use` section with explicit trigger contexts matching the description intent.
- Added `Core Workflows` section, migrating the previous "How to Advise" steps into a structured 1-5 workflow.
- Migrated "What NOT to Do" into a `Rules & Constraints` section using NEVER format.

## 4. Evals Added
Created `evals/evals.json` with three highly specific scenarios:
1. **Service to Product Transition:** Tests the "Product Ecosystem" and "Lifestyle vs Performance" frameworks for an agency owner trading time for money.
2. **Best-Kept Secret:** Tests the "Key Person of Influence (KPI)" and "7-11-4" frameworks for a skilled consultant who lacks industry authority and visibility.
3. **Growth Trap:** Tests the "Crossing the Desert" scenario for a $2M company struggling with the transition from 15 employees upwards.

## 5. Notes & Observations
The original skill already had excellent reference files (`mental-models.md` and `stories.md`). The main improvement needed was structuring the prompt frontmatter to ensure reliable triggering and providing a clear, step-by-step diagnostic workflow so Claude acts more like a mentor rather than just dumping information.
