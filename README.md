# Plans mock

[Products](https://allielake1.github.io/plan-management-mock/products.html) · [Plans](https://allielake1.github.io/plan-management-mock/).

An interactive, static prototype of the Plans view, built with synthetic plan data.

- Products page with Name, Metal, States, and Plans, plus all 65 Plan Loader fields visible by default and individually toggleable
- Product Suite identifies each row's source tab (Core Bronze, Core Silver, Signature (Clinical), and the other product tabs); it is visible by default, sortable, toggleable, filterable, and available for grouping
- Three navigation menus, including the nested Benefits menu
- Custom columns, hidden filters, and a live matching-plan count
- Sortable columns and infinite scrolling
- Multi-select grouping by State, Year, Metal, and Plan Name, nested in selection order
- Click anywhere on a plan row to expand its details; selection checkboxes remain independent
- Clickable policy counts open a separate page listing every policy within that plan
- Saved Products filters and nested grouping by State, Metal, Product Name, and Editing status
- Products Year filter uses the reference catalog's plan year (currently 2028); applied filter badges show every selected value and support individual removal or clearing all filters
- Editing and Locked status filter choices across Products, Plans, and Policies
- Browser-local saved view settings; the initial year is the current year plus one

This is a design preview. Navigation destinations are previews and all plan records are generated sample data. No production systems, credentials, or real plan records are connected.

## GitHub Pages

Publish the `main` branch from the repository root in **Settings → Pages → Deploy from a branch**. Open the resulting GitHub Pages URL to share the mock.

Each viewer’s column choices, filters, search, sorting, and grouping are remembered in that browser. Preferences do not sync between viewers or devices.

## Local use

Open `index.html` in a modern browser. The page uses the bundled standalone viewer and a version-pinned Lucide icon library from a CDN; no build step is required.

## Product reference

Products and Plan Loader values come from [PY28 Strawman - v.11.30.26](https://docs.google.com/spreadsheets/d/1wHrZi9J3QDfmSu_4mrhs4HU-GLhWnP1xuVserQBykb8/edit?gid=0#gid=0). Each distinct set of Plan Loader values appears in a separate row, including CSR and state-specific differences. The imported catalog currently has 79 products and 156 rows. Identical configurations within the same product and suite stay together even when columns are hidden. Each row shows only its states and matching reference-sheet plan variants; clicking its plan count opens those variants. Blank states remain unspecified. The Plans and Policies pages continue to use generated sample records.

Product editing statuses are illustrative prototype values; the reference workbook does not define them.

## Changes since initial load

Products retains the initial spreadsheet import as its comparison baseline. The top section lists product additions, removals, and field changes with before-and-after values, including changes within individual plan variants. Search, filters, grouping, column visibility, and pill styling do not count as product data changes. The comparison baseline is retained across page updates. Editing status is the first column; states appear as pills.
