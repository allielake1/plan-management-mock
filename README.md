# Plans mock

[Products](https://allielake1.github.io/plan-management-mock/products.html) · [Plans](https://allielake1.github.io/plan-management-mock/).

An interactive, static prototype of the Plans view, built with synthetic plan data.

- Products page with Name, Metal, States, and Plans, plus all 65 Plan Loader fields visible by default and individually toggleable
- Three navigation menus, including the nested Benefits menu
- Custom columns, hidden filters, and a live matching-plan count
- Sortable columns and infinite scrolling
- Multi-select grouping by State, Year, Metal, and Plan Name, nested in selection order
- Click anywhere on a plan row to expand its details; selection checkboxes remain independent
- Clickable policy counts open a separate page listing every policy within that plan
- Saved Products filters and nested grouping by State, Metal, Product Name, and Lock Status
- Editing and Locked status filter choices across Products, Plans, and Policies
- Browser-local saved view settings; the initial year is the current year plus one

This is a design preview. Navigation destinations are previews and all plan records are generated sample data. No production systems, credentials, or real plan records are connected.

## GitHub Pages

Publish the `main` branch from the repository root in **Settings → Pages → Deploy from a branch**. Open the resulting GitHub Pages URL to share the mock.

Each viewer’s column choices, filters, search, sorting, and grouping are remembered in that browser. Preferences do not sync between viewers or devices.

## Local use

Open `index.html` in a modern browser. The page uses the bundled standalone viewer and a version-pinned Lucide icon library from a CDN; no build step is required.

## Product reference

Products and Plan Loader values come from [PY28 Strawman - v.11.30.26](https://docs.google.com/spreadsheets/d/1wHrZi9J3QDfmSu_4mrhs4HU-GLhWnP1xuVserQBykb8/edit?gid=0#gid=0). Repeated and CSR variants roll up under their base product. Plans counts on Products represent reference-sheet variants, not a count of production plan records. Blank states remain unspecified and differing field values are labeled Varies. The Plans and Policies pages continue to use generated sample records.

Product lock statuses are illustrative prototype values; the reference workbook does not define them.
