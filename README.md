# Pilgrim Preceptors — Hellas Secretariat

The Secretariat's website for the Masonic Order of Pilgrim Preceptors in Greece, hosted on GitHub Pages.

Live site: https://webappibds.github.io/Pilgrim-Preceptors-Constitution/

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | Secretariat hub: the landing page that links to every service |
| `emblem.jpg` | The Order's emblem, used in the hub header and as the favicon |
| `constitution/index.html` | Constitutions & Regulations 2026: all 46 rules and both appendices, with full-text search, a topic index and an access code |
| `constitution/constitutions-2026.pdf` | The original PDF. It remains the authoritative text. |

The Membership Application lives in its own repository, [webappngdsib/pilgrim-Greece](https://github.com/webappngdsib/pilgrim-Greece), and is published at https://webappngdsib.github.io/pilgrim-Greece/. The hub links to it.

## Hosting

Settings → Pages → *Deploy from a branch* → `main` / `(root)`. No build step or dependencies are needed: every page is static HTML.

To add a service, add a `<a class="card">` block to the grid in `index.html`.
