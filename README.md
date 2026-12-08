# Plans, Products, and Policies mock

[Plans](https://allielake1.github.io/plan-management-mock/) · [Products](https://allielake1.github.io/plan-management-mock/products.html) · [Benefits](https://allielake1.github.io/plan-management-mock/benefits.html)

The hierarchy is **Plans → Products → Policies**. The spreadsheet design catalog appears on Plans; the former generated plan records appear on Products. Navigation follows the same order.

- Plans retains the reference designs, Product Suite, all 65 Plan Loader fields, state pills, and separate rows for distinct configurations.
- Each plan's Products count opens exactly its assigned products across all sample years. Products links back to the selected reference plan, with a Plan column in the full product listing.
- Products displays every former expanded attribute as a sortable, toggleable column. Rows do not expand.
- Each product's Policies count opens its policies. Breadcrumbs link to the product and its parent plan.
- Click any editable data cell to change it while its row is Editing. Enter, Save, or leaving the cell saves valid changes; Escape and Cancel discard the edit. Locked rows are read-only until unlocked. Required values, state codes, years, and HIOS IDs are validated.
- Record identifiers, parent links, relationship counts, calculated CSR/AIAN, and Last updated remain read-only. Business edits are stored in one browser-local data store across Plans, Products, and Policies. Editing a record preserves its identity and existing child assignments. These edits are individual mock data and do not sync to teammates or production.
- Plan data edits appear in the changes section against the retained initial import.
- Editing status is a keyboard-accessible Editing / Locked switch on each row. Status changes and presentation settings save in the viewer's browser.
- Plans, Products, and Policies share table headers, row spacing, typography, dividers, hover states, sort controls, and status switches.
- Custom columns, filtering, applied filter badges, multi-select nested grouping, sortable columns, and infinite scroll remain available.
- The default Products year is the current year plus one. Entering from a plan shows all its assigned products; users can then filter that list.

## Reference and sample relationships

Reference plan designs and Plan Loader values come from [PY28 Strawman - v.11.30.26](https://docs.google.com/spreadsheets/d/1wHrZi9J3QDfmSu_4mrhs4HU-GLhWnP1xuVserQBykb8/edit?gid=0#gid=0). The retained initial import has 79 design families and 156 configurations. Product Suite comes from the source tab. Missing states remain unspecified. Existing reference values and the initial comparison baseline are retained through the object rename.

Products and policies are generated sample records. Parent assignments are illustrative: a product is matched by metal and state, with name and CSR used when available. Sample products with no compatible reference plan remain Unassigned. The spreadsheet does not define these assignments or editing statuses. No production systems or credentials are connected.

The changes section on Plans compares reference data with the initial import. Locking, unlocking, navigation labels, columns, grouping, and filters are excluded. Spreadsheet column references are omitted from displayed details. Each viewer's status and view choices stay in that browser and do not sync between users or devices.

## GitHub Pages

Publish the main branch from the repository root. The site consists of four static pages and requires no server or build step to use. The pages use a bundled viewer and a version-pinned Lucide icon library from a CDN.

## Unified Benefits workspace

Benefits opens with primary benefit definitions. Each primary row expands to show its granular child benefits, and each granular detail links back to its primary benefit. Search and filters retain the primary parent around matching children. New granular definitions are created from their primary benefit. The workspace combines definitions, scoped exceptions, and EHB configuration. EHB is a section of each benefit, rather than a separate configuration destination; granular benefits inherit their primary benefit's EHB rules. Editing a shared rule makes that ownership explicit.

The workspace includes sample definitions, shared exceptions with product criteria and optional individual product selection, English/Spanish copies per client, comments, and state/year EHB rules with CMS benefit, Required By, Is EHB, and Is Covered. Editors validate duplicate EHB mappings, benefit types, required copy, and selected product scope. Definitions, exceptions, EHB changes, status toggles, and view preferences save in the viewer's browser.

The layout follows the supplied production Benefits and Benefit Exception Manager workflows. All benefit rule content and associations in this public mock are illustrative fixtures. The mock does not change either production tool.
