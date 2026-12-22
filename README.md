# Railways | Railway Data & Document Management Portal

A web-based workspace designed to organise railway project information and make supporting documents easier to access, review and manage. The application brings railway-related data and reference files into a single interface, with a focus on practical day-to-day use, clear navigation and structured document access.

> **Live application:** [Open Railways](https://amanjaina.github.io/Railways/)

## Overview

The Railways project is a front-end web application for working with railway data and project documentation. It is intended to provide a central, user-friendly place to browse information and access files without having to navigate through scattered folders.

The deployed interface is built as a React single-page application and uses a responsive dashboard-style UI.

## Key Capabilities

- **Centralised document access** – browse railway-related project files from one interface.
- **File-type filtering** – quickly narrow documents by category, including images, PDFs, Word documents and Excel workbooks.
- **Direct file access** – open or download available documents through their file links.
- **Structured presentation** – organise information in a consistent interface for easier navigation and review.
- **Document-oriented workflows** – supports common working formats used for reports, records, spreadsheets and reference material.

*The available features depend on the documents and data configured for the application.*

## Technology Stack

| Technology | Usage |
|---|---|
| **React.js** | Component-based front-end application and UI rendering |
| **JavaScript (ES6+)** | Application logic and interactive behaviour |
| **HTML5** | Application structure |
| **CSS3** | Styling, layout and responsive presentation |
| **Bootstrap / Metronic UI assets** | Dashboard styling and interface components |
| **Git & GitHub** | Version control and source hosting |
| **GitHub Pages** | Static deployment and application hosting |

## Application Structure

The published `gh-pages` branch contains the production build used by GitHub Pages.

```text
Railways/
├── index.html
├── 404.html
├── manifest.json
├── favicon.ico
├── logo192.png
├── logo512.png
├── asset-manifest.json
├── assets/
│   ├── css/
│   ├── js/
│   ├── media/
│   └── plugins/
└── static/
    ├── css/
    ├── js/
    └── media/
```

The `static/` directory contains the compiled React assets. The `assets/` directory contains the UI theme, supporting scripts, plugins and related resources.

## Deployment

This application is published through **GitHub Pages** from the `gh-pages` branch.

Live URL: https://amanjaina.github.io/Railways/

To publish an updated production build:
1. Build the application from its development/source project.
2. Place the generated production files in the `gh-pages` deployment branch.
3. Commit and push the changes to GitHub.
4. GitHub Pages serves the updated static application.

## Local Development

The `gh-pages` branch contains compiled deployment files, not the complete React development workspace. For local development, use the source branch or source project containing the React application and its package configuration.

Typical React development commands (run from the source project directory):

```bash
npm install
npm start
```

Create a production build using the build script configured in the source project's `package.json`.

## Project Notes

- This repository branch is the **deployment output** for the live application.
- The application is delivered as a static front end; any connected services or data sources must be configured separately in the source project.
- Do not place credentials, private records or confidential operational data in a public repository.

## Maintainer

**Aman Jain**  
[GitHub](https://github.com/AmanJainA)

---

If you find the project useful or have suggestions for improvements, feel free to open an issue or share feedback.
