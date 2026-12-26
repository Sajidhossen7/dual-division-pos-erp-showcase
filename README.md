# Dual-Division Agro & Hardware POS & ERP System

[![Live Commercial Production System](https://img.shields.io/badge/Live%20Commercial%20Production%20System-Source%20code%20in%20private%20repository%20for%20client%20security-blue?style=for-the-badge)](#)

> **Live Commercial Production System — Source code is maintained in a private repository for client security. This showcase repository contains architecture documentation and masked UI previews only.**

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-utf8mb4-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-Analytics-FF6384?logo=chartdotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![cPanel](https://img.shields.io/badge/Deployment-cPanel-FF6C2C?logo=cpanel&logoColor=white)

> This is a public showcase repository containing only this README and
> masked screenshots. The real codebase stays in a separate private
> repository. No installation steps, environment setup, database schemas,
> folder trees, or source code snippets are included. All screenshots and
> captions are free of real client names, phone numbers, admin paths, and
> actual financial figures.

## Executive Summary

A bilingual (Bangla/English), single-tenant POS & ERP system for a trading
business with two divisions: **agricultural inputs** (fertilizers, pesticides)
and **hardware** (corrugated tin, cement sheets). Both divisions run from
**one POS screen and one unified invoice**, deployed on standard cPanel
hosting with zero monthly SaaS fees.

## Problem Statement

- Tin is sold by bundle but stocked by piece, and bundle sizes are irregular
  (6ft = 12 pcs/bundle, 7ft = 10 pcs/bundle) — floating-point stock math
  creates permanent inventory drift.
- Agricultural products expire; selling must follow FIFO batches.
- Counter staff work 12+ hour shifts; browser-tab-per-invoice printing
  crashes RAM and slows queues.
- Business data needs zero-trust access control: known devices, known
  sessions, full audit trail.

## System Architecture

```
┌──────────────────────────── Browser (Single Tab) ───────────────────────────┐
│  PJAX App-Shell (persistent sidebar)                                        │
│  F1 Sales Cart │ F2 Pre-Booking │ F3 Delivery │ Keyboard-first navigation   │
│  AbortController debounced search · Cross-language (BN/EN) search           │
│  Dexie.js offline POS resilience · Hidden-iframe silent print (80mm/A4)     │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │ Fetch API
┌──────────────────────────────────▼──────────────────────────────────────────┐
│  Apache (.htaccess hardening) · Core PHP 8.x                                │
│  PDO native prepared statements (emulate=false, multi-statements=false)     │
│  RBAC permission matrix · Device approval · 2FA · Session monitor           │
│  Pure-PHP OOXML (.xlsx) engine · PHPMailer (SMTP)                           │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
┌──────────────────────────────────▼──────────────────────────────────────────┐
│  MySQL (utf8mb4, composite indexing)                                        │
│  Integer piece stock · FIFO expiry batches · Audit logs                     │
└─────────────────────────────────────────────────────────────────────────────┘

CI/CD:  git push ──► GitHub Actions ──► php -l syntax gate ──► SSH/Rsync & FTPS
        ──► cPanel production (protected live exclusions)
Backup: Nightly 11:55 PM full DB backup + email summary (20MB guard)
```

## Feature Matrix

| Area | Highlights |
|---|---|
| POS Engine | Single-screen mixed billing, F1/F2/F3 workspaces, silent thermal/A4 printing, offline resilience |
| Dual-Division Pricing | Integer piece stock, bundle-to-piece pricing, per-foot cement-sheet math, subsidy/negative-margin support, FIFO expiry |
| BI & Excel Automation | Target/scheme analytics net of returns, Chart.js P&L, zero-dependency .xlsx import (dry-run) & export |
| Zero-Trust Security | Device approval + revoke, email-OTP 2FA, live sessions + force kick-out, RBAC, audit logs |
| DevOps | GitHub Actions CI/CD, php -l gate, nightly backup + email summary |

## Security & Performance Engineering

- SQL injection hardening: `ATTR_EMULATE_PREPARES => false`,
  `MYSQL_ATTR_MULTI_STATEMENTS => false`
- Super Admin-controlled first-time device approval (6-digit code)
- Hashed backup passcode fail-safe for 2FA
- Strict BD 11-digit phone & NID validation
- Delegated event listeners and debounced search keep the POS responsive
  through 12+ hour shifts

## Screenshots

| Dashboard | POS |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![POS](docs/screenshots/pos.png) |
| Targets | Excel Import |
| ![Targets](docs/screenshots/targets.png) | ![Excel Import](docs/screenshots/excel-import.png) |
| Security | |
| ![Security](docs/screenshots/security.png) | |

## Contact

**Md. Sajid Hossen** — Full-Stack Software & Network Engineer
Portfolio: [sajidhossen.me](https://sajidhossen.me) ·
GitHub: [github.com/Sajidhossen7](https://github.com/Sajidhossen7) ·
LinkedIn: [linkedin.com/in/md-sajid-hossen](https://linkedin.com/in/md-sajid-hossen/)

Open to remote engineering roles and custom ERP/POS projects.
