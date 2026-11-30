<a id="readme-top"></a>

<br />
<div align="center">
  <a href="https://pgtec.webs.upv.es/">
    <img src="docs/assets/images/logo_PGTEC.svg" alt="PGTEC Logo" width="80"/>
  </a>

<h3 align="center">PGTEC Documentation</h3>

<p align="center">
    Public documentation of PGTEC, the climate and weather data space for the early prevention and management of climate emergencies. Available in English and Spanish.
    <br />
    <a href="https://pgtec-vrain.github.io/">See the documentation »</a>
    ·
    <a href="https://pgtec-vrain.github.io/es/">Ver en español »</a>
    <br />
    <a href="https://pgtec.webs.upv.es/">Project web page »</a>
  </p>
</div>

<br />
<div align="center">
  <img src="images/site_screenshot.png" alt="Home page of the PGTEC documentation" width="100%">
</div>
<br />

<!-- TABLE OF CONTENTS -->

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#contents">Contents</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#run-with-make">Run with Make</a></li>
        <li><a href="#run-manually">Run manually</a></li>
      </ul>
    </li>
    <li>
      <a href="#configuration">Configuration</a>
      <ul>
        <li><a href="#navigation-and-hidden-pages">Navigation and hidden pages</a></li>
        <li><a href="#languages">Languages</a></li>
      </ul>
    </li>
    <li>
      <a href="#writing-documentation">Writing documentation</a>
      <ul>
        <li><a href="#add-a-page">Add a page</a></li>
        <li><a href="#images-and-diagrams">Images and diagrams</a></li>
        <li><a href="#before-publishing">Before publishing</a></li>
      </ul>
    </li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#deployment-notes">Deployment Notes</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#references">References</a></li>
  </ol>
</details>

This README explains what the documentation covers, how to run it locally, how to write and translate pages and how it is published.

<!-- ABOUT THE PROJECT -->

## About The Project

This repository contains the source of [pgtec-vrain.github.io](https://pgtec-vrain.github.io/), a static site generated with MkDocs and Material for MkDocs and published with GitHub Pages.

PGTEC connects data providers and service providers through a FIWARE data space: observations and weather forecasts are shared under common data models and access rules, and services turn them into information for decision-making.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Contents

| Section | What it covers |
|---|---|
| Welcome | The project, its technologies, data sources and services |
| Getting Started | What PGTEC is, what it offers, how to join and the onboarding process |
| Data Sources | AEMET, AVAMET, CHJ and Open-Meteo |
| Data Flow | Real-time data and weather prediction flows |
| Smart Data Models | `WeatherObserved`, `WeatherForecastSeries` and `StreamFlow` |
| Data Space | Architecture, participants and services, identities, access control, participant guides and administration |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

<div align="center">

|                     |                  |                   |
| :-----------------: | :--------------: | :---------------: |
| [![Python][Python]][Python-url] | [![MkDocs][MkDocs]][MkDocs-url] | [![Material for MkDocs][Material]][Material-url] |
| [![Markdown][Markdown]][Markdown-url] | [![GitHub Actions][Actions]][Actions-url] | [![GitHub Pages][Pages]][Pages-url] |

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->

## Getting Started

You need **Python 3.12** (the version used to publish the site) and **Git**. A development container with Python 3.12 is also available in `.devcontainer/python`.

Clone the repository and enter the folder:

```sh
git clone https://github.com/PGTEC-VRAIN/PGTEC-VRAIN.github.io
cd PGTEC-VRAIN.github.io
```

Keep the full Git history (do not use a shallow clone): the dates and authors shown on each page are read from it.

### Run with Make

1. Create the virtual environment (`.env`) and install the dependencies

```sh
make virtenv_create
```

2. Start the development server

```sh
make run_mkdocs
```

3. Open the site

```sh
http://127.0.0.1:8000
```

The Spanish version is at `http://127.0.0.1:8000/es/`.

### Run manually

```sh
python3 -m venv .env
source .env/bin/activate
pip install -r requirements.txt
mkdocs serve
```

To generate the static site (in the `public/` folder):

```sh
mkdocs build
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONFIGURATION -->

## Configuration

Everything is configured in `mkdocs.yml`: site data, theme, styles, navigation, Markdown extensions and plugins.

### Navigation and hidden pages

- `nav` defines the menu.
- `exclude_docs` lists the files that are kept in the repository but **not published**, such as the obsolete SmartFlow section and the data sources that are no longer used.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Languages

The site uses [mkdocs-static-i18n](https://github.com/ultrabug/mkdocs-static-i18n) with the `suffix` structure:

| File | Language | URL |
|---|---|---|
| `page.md` | English (default) | `/page/` |
| `page.es.md` | Spanish | `/es/page/` |

- A page without `.es.md` file is shown in English in the Spanish site.
- Menu titles written in `nav` are translated in `nav_translations`.
- The texts of the home page header are in `docs/overrides/home.html`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- WRITING DOCUMENTATION -->

## Writing documentation

### Add a page

1. Create `docs/<section>/<page>.md` in English.
2. Create `docs/<section>/<page>.es.md` with the translation.
3. Add the page to `nav` in `mkdocs.yml`, with its translated title if you give it one.

When you change a page, update **both languages**.

If another page links to a heading of a translated page, give that heading the same identifier as in English:

```markdown
## Escribir políticas { #writing-policies }
```

### Images and diagrams

- Images go in `docs/assets/images/<section>/`.
- Markdown images (`![alt](path)`) are resolved automatically.
- Paths in raw HTML (`<img src="...">`) are **not** rewritten. Spanish pages are one level deeper, so they need one more `../`:

```html
<!-- page.md -->
<img src="../../assets/images/dataspace/keycloak_users.png" alt="Keycloak Users list">

<!-- page.es.md -->
<img src="../../../assets/images/dataspace/keycloak_users.png" alt="Lista de usuarios de Keycloak">
```

- A file with the `.es` suffix replaces the original in the Spanish site. For example, `architecture.es.svg` is the Spanish version of `architecture.svg`; keep referring to `architecture.svg` in both pages.

### Before publishing

- Blur personal data (names, e-mail addresses, identifiers) and QR codes in screenshots.
- Never include passwords, tokens or secrets in pages, examples or images.
- Run `mkdocs build` and check that it reports no errors.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- PROJECT STRUCTURE -->

## Project Structure

```text
.
├─ mkdocs.yml                  # Site configuration and navigation
├─ requirements.txt            # Python dependencies
├─ Makefile                    # Local environment and development server
├─ docs/
│  ├─ index.md                 # Home page
│  ├─ welcome/                 # Project overview
│  ├─ getting_started/         # Introduction and onboarding
│  ├─ data_sources/            # AEMET, AVAMET, CHJ and Open-Meteo
│  ├─ pipeline/                # Data flows
│  ├─ SmartDataModels/         # Data models
│  ├─ DataSpace/               # Data space documentation and diagrams
│  ├─ SmartFlow/               # Obsolete, not published
│  ├─ assets/                  # Images, CSS and JavaScript
│  ├─ stylesheets/             # Theme styles
│  ├─ fonts/                   # Web fonts
│  └─ overrides/               # Home page and footer templates
├─ images/                     # Images of this README
└─ .github/workflows/          # Publication to GitHub Pages
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- DEPLOYMENT NOTES -->

## Deployment Notes

- Every push to `main` runs the GitHub Actions workflow in `.github/workflows/`, which installs `requirements.txt` and publishes the site with `mkdocs gh-deploy --force`.
- There is no manual publication step.
- Pin new dependencies in `requirements.txt`, so that the published site matches the local one.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->

## Contact

Project Link: [https://github.com/PGTEC-VRAIN/PGTEC-VRAIN.github.io](https://github.com/PGTEC-VRAIN/PGTEC-VRAIN.github.io)

Organization: [https://github.com/PGTEC-VRAIN](https://github.com/PGTEC-VRAIN)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- REFERENCES -->

## References

- [MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- README template inspiration: [https://github.com/othneildrew/Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->

<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->

[Python]: https://img.shields.io/badge/python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
[MkDocs]: https://img.shields.io/badge/MkDocs-526CFE?style=for-the-badge&logo=mkdocs&logoColor=white
[MkDocs-url]: https://www.mkdocs.org/
[Material]: https://img.shields.io/badge/Material_for_MkDocs-00223B?style=for-the-badge&logo=materialformkdocs&logoColor=white
[Material-url]: https://squidfunk.github.io/mkdocs-material/
[Markdown]: https://img.shields.io/badge/markdown-000000?style=for-the-badge&logo=markdown&logoColor=white
[Markdown-url]: https://www.markdownguide.org/
[Actions]: https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white
[Actions-url]: https://docs.github.com/actions
[Pages]: https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white
[Pages-url]: https://pages.github.com/
