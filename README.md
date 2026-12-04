# docusky_widget

> **Project status: retired.** The [RISE & SHINE project](https://www.mpiwg-berlin.mpg.de/research/projects/rise-and-shine-research-infrastructure-study-eurasia) at the Max Planck Institute for the History of Science (MPIWG) has ended. This repository is kept for reference and is no longer maintained: issues and pull requests will not be answered. The hosted RISE services at `rise.mpiwg-berlin.mpg.de` may no longer be available.

This widget lets its users pull open-access resources from any SHINE-compatible repository. It was set up to access the catalogue at `rise.mpiwg-berlin.mpg.de`, which is no longer available, so point it at another SHINE-compatible API before use. It generates valid DocuXML, which can be uploaded to [DocuSky](https://docusky.org.tw/) to create a DocuSky database.

## Usage

Open `index.htm` in a browser. To point the widget at another SHINE-compatible API, change the remote set with `rise.init.setRemote(...)` (see [rise_js_client](https://github.com/RISE-MPIWG/rise_js_client)).

At runtime, the page also loads these scripts from external sites:

- `rise_client.js`, built from [rise_js_client](https://github.com/RISE-MPIWG/rise_js_client) and served locally (it was originally loaded from `rise.mpiwg-berlin.mpg.de/jslib`, which is no longer available);
- Vue 2.6.10 and XMLWriter 1.0.2 from jsDelivr;
- the DocuSky database-management UI (`docusky.ui.manageDbListSimpleUI.js`) from `docusky.org.tw`. This file belongs to the DocuSky project and is not part of this repository.

## Third-party code

The `js/` folder includes copies of these libraries, each under its own license:

| File | Library | License |
| --- | --- | --- |
| `jquery.min.js` | jQuery 2.2.4 | MIT |
| `jquery-ui.min.js`, `jquery-ui.min.css` | jQuery UI 1.12.1 | MIT |
| `jquery.csv.js` | jQuery-csv | MIT |
| `FileSaver.min.js` | FileSaver.js (Eli Grey) | MIT |
| `pagination.js` | pagination.js 2.1.2 (superRaytin) | MIT |

## License

The source code in this repository is released under the [MIT License](LICENSE). Copyright (c) 2019 Max Planck Institute for the History of Science.

That license does not cover the third-party files listed above.
