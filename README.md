# Roadmap to SRA — Nokia SRC Complete Study System

A Docs-as-Code (**MkDocs Material**) knowledge base covering the complete **Nokia Service Routing Certification (SRC)** track — from **NRS I** through **NRS II** to **Nokia SRA** — built with **100% verified SR OS MD-CLI** syntax.

## What's Included

- **12 Written Exam Master Guides (`docs/exams/`)** — Structured protocol tables, original Mermaid diagrams, SR OS defaults, and exam traps for every written exam (`4A0-111` through `4A0-116`).
- **36 Lean MD-CLI Lab Cards (`docs/lab-cards/`)** — One-screen configuration & verification blocks (*When to Apply → MD-CLI Config → Verify → Lab Gotcha*) across 11 technical domains (including Segment Routing & EVPN).
- **4 Deep-Dive MD-CLI Field Guides (`docs/field-guides/`)** — End-to-end decision matrices and multi-step templates for **BGP**, **VPLS & PBB**, **VPRN & Inter-AS**, and **QoS**.

## Local Preview

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open `http://127.0.0.1:8000` in your browser.

## Deployment (GitHub Pages)

Every push to `main` automatically builds and publishes the static site via `.github/workflows/deploy-docs.yml`.

1. Enable **GitHub Pages** in repository **Settings → Pages → Source: GitHub Actions**.
2. Update `repo_url` and `site_url` in `mkdocs.yml` with your GitHub username.

---

> *Disclaimer: Independent study resource compiled from original engineering notes and verified SR OS MD-CLI syntax. Not affiliated with, endorsed by, or reproducing official Nokia courseware, slide graphics, or exam questions.*
