# GitHub Marketplace Purchase Flow

Interactive diagram of the end-to-end GitHub Marketplace purchase, provisioning, and lifecycle management flow.

## 🌐 Live Page

**[View the diagram →](https://code4clouds.github.io/marketplace-purchase/)**

## 📁 Files

| File | Description |
|------|-------------|
| `index.html` | Static page with rendered Mermaid diagram (GitHub Pages) |
| `mermaid.md` | Mermaid source diagram in Markdown (renders natively on GitHub) |

## 📦 Flow Phases

1. **Discovery & Browsing** — Marketplace homepage, search, categories
2. **Plan/Product Selection** — Free, flat-rate, or per-unit plans
3. **Authentication** — Sign-in required; org purchases need owner/billing-manager role
4. **Billing & Payment** — GitHub as merchant of record
5. **Confirmation & Webhooks** — `marketplace_purchase` webhook fires
6. **Installation** — GitHub App repo install or OAuth handshake
7. **Provisioning** — Backend verifies purchase and feature-gates
8. **Ongoing Management** — Upgrades, downgrades, cancellations, trial conversion
