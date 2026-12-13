# MainCrafts Multi-Page Site

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2Fmaincrafts-site-181717?style=flat-square&logo=github)](https://github.com/kalyan870/maincrafts-site) [![Primary language](https://img.shields.io/badge/Primary%20language-HTML-2563eb?style=flat-square)](https://github.com/kalyan870/maincrafts-site) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://kalyan870.github.io/maincrafts-site/)

<p align="center"><strong>A small static multi-page website created for the MainCrafts internship Task 2.</strong></p>

<p align="center">HTML · CSS · JavaScript</p>

## Live demo

[Open the MainCrafts multi-page demo](https://kalyan870.github.io/maincrafts-site/)

This is a static internship exercise. Example contact information is part of the sample content; its contact form has no backend and does not submit messages.

## Hosted site preview

Current capture of the static MainCrafts homepage. The contact form is sample content and does not submit to a backend.

![MainCrafts static homepage with navigation and service overview](docs/screenshots/maincrafts-live-homepage.webp)

## Project overview

The site is organized into three pages: home, about, and contact. Shared styles live in `css/style.css`, and browser interactions live in `js/script.js`.

## Architecture

![maincrafts-site architecture map](docs/images/maincrafts-site-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/maincrafts-site-architecture.svg)


```mermaid
flowchart LR
  B[Browser] --> I[index.html]
  B --> A[about.html]
  B --> C[contact.html]
  I --> S[css/style.css]
  A --> S
  C --> S
  I --> J[js/script.js]
```

## Run locally

Open `index.html` in a browser, or serve the repository root with a local static-file server. No package installation, API server, or database is required by the current files.

## Project structure

- `index.html` — home page
- `about.html` — about page
- `contact.html` — contact page
- `css/style.css` — shared styles
- `js/script.js` — page interactions

## Scope

This repository is a static frontend exercise. Any form or contact action should be checked in the browser before relying on it; there is no backend service in the repository to deliver or store form submissions.
