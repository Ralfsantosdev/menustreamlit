# Kit: Bootstrap ERP

Enterprise/internal-tool feel. This should look like software a company built for its own back office, not a marketing site — dense, functional, trustworthy, slightly conservative.

## Setup

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css" rel="stylesheet">
```
Optional data viz: Chart.js (`cdn.jsdelivr.net/npm/chart.js`) — Bootstrap has no native charting.

## Fonts

Pairing: **IBM Plex Sans** (UI/body) + **IBM Plex Mono** (data, IDs, timestamps, table figures). This is the tell that separates "real enterprise software" from "generic Bootstrap template" — most templates just use the Bootstrap default (system font stack). Load both from Google Fonts.

## Color system

Muted, low-saturation. Bootstrap's stock blue (#0d6efd) reads as "unstyled Bootstrap" — override it.
- Primary: a desaturated navy or slate blue (e.g. `#2C3E63`)
- Surface: near-white or very light gray (`#F7F8FA`), NOT pure white panels-on-white-background
- Borders: visible hairline grays (`#DFE3E8`), Bootstrap ERPs lean on borders/dividers more than shadows
- One status-color set for badges: success/warning/danger, desaturated versions of Bootstrap's defaults, not the saturated stock ones

## Component conventions

- Fixed sidebar nav (`.nav.flex-column`) + top navbar with breadcrumbs, not a hamburger/hero layout
- Real Bootstrap components: `.table` (striped/hover), `.card`, `.badge`, `.breadcrumb`, `.nav-tabs`, `.modal`, `.form-select` — use the actual class-driven markup, not custom divs
- Data-dense: tables with sortable headers, pagination controls, filter bars above tables
- Stat cards use small numbers with `.text-muted` labels, not oversized hero-style stats
- Dropdowns, tooltips, and modals via Bootstrap's own JS components (bundle already includes Popper)

## Signature interaction

Sortable/filterable data table with a sticky header, or a multi-step form wizard using `.nav-pills` as step indicators. Motion should be functional (collapse/expand, tab transitions) not decorative.

## Avoid

- Don't add glow/gradient/glassmorphism — that belongs to the Aceternity kit, and it reads as "trying to make Bootstrap trendy," which undercuts the enterprise-tool feel
- Don't use Bootstrap's default blue/purple/pink stock palette unmodified
- Don't use a hero-section landing-page layout; ERP tools open straight into a dashboard/table view
- Avoid rounded-4/rounded-5 utility classes everywhere — enterprise tools tend toward sharper corners (`rounded-1`/`rounded-2` or none)
