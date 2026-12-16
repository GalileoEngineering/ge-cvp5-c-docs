# CVP5-C documentation site

Customer documentation for the Galileo Engineering CVP5-C valve controller, published with GitHub Pages at
https://galileoengineering.github.io/ge-cvp5-c-docs/

Static HTML, no build step. Every push to `main` goes online.

| File | Page |
| :--- | :--- |
| `index.html` | Overview |
| `wiring.html` | Wiring and installation |
| `software.html` | PyCanGui software |
| `canopen-integration.html` | CANopen integration |
| `object-dictionary.html` | Object dictionary and EDS / XDD files |
| `diagnostics.html` | LED, fault bits, safety rules |
| `downloads.html` | Downloads and changelog |

- The top menu is repeated in every page: when you change it, change it in all seven.
- Styles are in `assets/css/site.css`, scripts in `assets/js/site.js`.
- `canopen-protocol.html` and `distributor-manual.html` only redirect old links.
- The installer link always points to the latest Release, so it does not change between versions.
