# IncidentPilot

IncidentPilot is a local-first, AI-assisted Kubernetes operations console. It brings cluster health, workloads, events, logs, and Prometheus metrics into one dashboard, while an AI investigator can inspect failures and propose targeted changes. In assisted mode, a human reviews the exact YAML diff and explicitly approves or rejects each proposal; the AI agent has read-only Kubernetes permissions, and only the server can apply an approved change. The application uses Go, React, Kubernetes, Ollama, and Prometheus, and the local setup is accessed through a private port-forward rather than a public endpoint.

## Current interface

Verified captures from the current application are maintained in `docs/public/screenshots/`:

- Incident command center
- AI Assistant
- Kubernetes pod browser
- AI review history
- Provider and model settings

These screenshots illustrate the current product state; they are not experimental trial records.

## Build and verification

```sh
go test ./...
cd web && npm install && npm run build
cd ../docs && npm install && npm run build
```

Deployment, configuration, security boundaries, API behavior, and agent tools are documented under `docs/`. Generated dependency directories, build outputs, local kubeconfigs, and compiled binaries are intentionally not stored in the repository.

## Upstream and license

IncidentPilot adapts the Apache-2.0-licensed [Kentinel](https://github.com/emreoztoprak/kentinel) codebase for the CMSC 691 project. The repository retains the applicable Apache License and upstream NOTICE. This statement describes verified source provenance; it does not assign authorship of later IncidentPilot-specific changes.
