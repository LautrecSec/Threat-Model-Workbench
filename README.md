# Threat Model Workbench

A single-file interactive threat modeling site for:

- Cloud security
- AI / ML security
- Application security

It combines a guided walkthrough, a visual architecture canvas, and a built-in threat library so you can take a model from first scoping through exportable output.

## What It Does

- Guides you through an 8-step threat modeling workflow
- Lets you draw assets, data flows, and trust boundaries on a canvas
- Includes curated threat libraries mapped to frameworks like MITRE ATT&CK, MITRE ATLAS, OWASP, and STRIDE
- Supports structured threat tracking with severity, likelihood, impact, status, owner, and mitigation notes
- Exports your work as JSON, Markdown, or Print-to-PDF
- Runs as a standalone static HTML file with no build step

## File Structure

This project is intentionally simple:

- `threat-model.html` - the entire application

## Quick Start

1. Download or clone this repository.
2. Open `threat-model.html` in your browser.
3. Start a new model by naming the engagement in the left panel.
4. Pick the security domain you want to work in:
   - `Cloud`
   - `AI / ML`
   - `AppSec`

No install, package manager, or backend is required.

## How To Use The Workbench

### 1. Set the scope

Start in the walkthrough panel on the left:

- Name the engagement
- Choose the domain
- Read the current step guidance
- Add your notes for that step

The walkthrough is meant to keep the model focused and help you decide what to do next.

### 2. Draw the system

Use the center canvas to model the architecture:

- Add assets such as actors, services, data stores, models, and third parties
- Draw flows between assets
- Add trust boundaries where the level of trust changes
- Click and drag items to reposition them

This is the visual map of the system you are threat modeling.

### 3. Apply threats

Select an asset or a flow on the canvas, then use the right-side library:

- Browse relevant threats for the selected domain
- Apply threats to the selected asset or flow
- Review mapped framework tags and descriptions

Applied threats become part of the model and can be refined further.

### 4. Track mitigations and risk

For each applied threat, capture:

- Mitigation notes
- Likelihood
- Impact
- Status
- Owner

This turns the model from a brainstorming exercise into a usable working artifact.

### 5. Complete the walkthrough

Move through the guided steps as you work:

1. Frame the engagement
2. Draw the architecture or pipeline
3. Mark trust boundaries
4. Trace data flows
5. Enumerate threats
6. Map controls
7. Rate residual risk
8. Define review cadence

You can jump around, but the guided flow is designed to help you avoid missing important parts of the model.

## Domain Modes

### Cloud

Use this when modeling cloud-hosted applications, infrastructure, identities, and management-plane risks.

### AI / ML

Use this when modeling LLM, agentic, RAG, or broader AI/ML systems, including prompt injection, tool abuse, and sensitive data exposure.

### AppSec

Use this when modeling traditional application security concerns across clients, APIs, services, data stores, and third-party integrations.

## Import, Save, and Export

### Local save

The app keeps your current work in browser local storage so you can continue where you left off on the same browser and machine.

### Import

Use the `Import` button to load a previously exported JSON file back into the workbench.

### JSON export

Use `JSON` when you want:

- A full-fidelity backup
- To version the model in Git
- To re-import the exact same model later

### Markdown export

Use `Markdown` when you want:

- A report for GitHub, Confluence, or documentation
- A readable artifact for reviews and sharing

### Print / PDF

Use `Print · PDF` when you want:

- A stakeholder-friendly report
- A browser-generated PDF of the model and report output

## Best Practices

- Keep the model scoped to one system or review decision
- Draw logical architecture, not every low-level component
- Model identities, management planes, and third-party services explicitly
- Label flows with the data or purpose that crosses them
- Add real owners and actionable mitigations to open threats
- Export JSON and commit it alongside the architecture it describes

## Hosting on GitHub Pages

Because the app is a single static HTML file, it is easy to host on GitHub Pages.

### Option 1: Repository root

1. Commit `threat-model.html` to your repository.
2. In GitHub, open `Settings` -> `Pages`.
3. Set the source to deploy from your main branch and root.
4. Open the published Pages URL.

### Option 2: Rename to `index.html`

If you want the site to open directly at the root URL:

1. Rename `threat-model.html` to `index.html`
2. Commit the file
3. Publish with GitHub Pages

## Notes

- This is a client-side tool with no backend
- Imports and exports happen in the browser
- Browser local storage is per browser, so use JSON export for durable backups

## License

Add your preferred license here if you plan to publish the repository publicly.
