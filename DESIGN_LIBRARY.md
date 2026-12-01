# Solomantalgo design direction library

This is a record of **adaptable lessons**, not a set of default client templates. Add entries only after a direction has been reviewed. For a new project, use entries as inspiration and still develop at least three client-specific directions.

## Entry template

### [Pattern or direction name]

- **Project and industry:**
- **Customer/business problem solved:**
- **Visual idea:**
- **Layout and content rhythm:**
- **Interaction and motion:**
- **What the owner liked or rejected:**
- **Where this idea could work again:**
- **What must change for another client:**
- **Preview/reference paths:**

### Sprite art mapping by inspected subject and crop

- **Project and industry:** Black Room Lounge; restaurant and lounge menu.
- **Customer/business problem solved:** Category navigation cards need distinct, useful images that actually match their labels. Assigning sprite tiles by category order can make a label such as “Hot Drinks” show unrelated cocktail or juice art.
- **Visual idea:** Inspect the sprite sheet tile by tile and verify the final crop math used by the UI. Map relevant unique tiles to categories explicitly. If the sheet does not contain enough suitable images, create only the missing generic category illustrations rather than forcing unrelated tiles into the mapping.
- **Layout and content rhythm:** Keep the established image-card category navigation; use one relevant thumbnail per category and preserve the existing layout and labels.
- **Interaction and motion:** This is an asset-selection pattern. Keep the current category selection, active state, and navigation behavior unchanged.
- **What the owner liked or rejected:** The owner approved saving this pattern on 2026-12-01. The implementation corrected mismatched drink-category art while preserving unique images per category.
- **Where this idea could work again:** Menus, product or service categories, and other interfaces that use sprite sheets or contact sheets for navigation thumbnails.
- **What must change for another client:** Inspect that client’s actual source tiles and labels, crop geometry, brand rules, and image provenance. Do not reuse Black Room Lounge artwork or assume generated category art depicts a real product.
- **Preview/reference paths:** `C:\Solomon\Projects\Clients\Dine and Drift Restaurant\images\NewImages\black-room-drink-category-sprite-ai.png`; `C:\Solomon\Projects\Clients\Dine and Drift Restaurant\images\NewImages\drink-categories\`; `C:\Solomon\Projects\Clients\Dine and Drift Restaurant\PROJECT_PLAN.md`.
- **What was tested or observed:** The builder inspected the 4×7 sheet and crop mapping, assigned 23 relevant unique sprite tiles, generated five generic illustrations for missing category types, and verified all 28 categories are mapped once with Hot Drinks on coffee tile 12. JavaScript syntax, mapping assertions, asset presence, source assertions, and `git diff --check` passed. Browser access was unavailable, so no rendered visual pass is claimed.
- **Owner approval:** Approved in chat on 2026-12-01.
- **Saved by:** Codex planning agent for the Black Room Lounge project, 2026-12-01.
