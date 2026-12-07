# Plans mock

[Open the shared mock](https://allielake1.github.io/plan-management-mock/).

An interactive, static prototype of the Plans view, built with synthetic plan data.

- Three navigation menus, including the nested Benefits menu
- Custom columns, hidden filters, and a live matching-plan count
- Sortable columns and infinite scrolling
- Multi-select grouping by State, Year, Metal, and Plan Name, nested in selection order
- Click anywhere on a plan row to expand its details; selection checkboxes remain independent
- Clickable policy counts open a separate page listing every policy within that plan
- Browser-local saved view settings; the initial year is the current year plus one

This is a design preview. Navigation destinations are previews and all plan records are generated sample data. No production systems, credentials, or real plan records are connected.

## GitHub Pages

Publish the `main` branch from the repository root in **Settings → Pages → Deploy from a branch**. Open the resulting GitHub Pages URL to share the mock.

Each viewer’s column choices, filters, search, sorting, and grouping are remembered in that browser. Preferences do not sync between viewers or devices.

## Local use

Open `index.html` in a modern browser. The page uses the bundled standalone viewer and a version-pinned Lucide icon library from a CDN; no build step is required.
