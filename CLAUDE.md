# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Setup

```sh
npm install
```

## Architecture

This is a static HTML project — no build step, no bundler. The main deliverable is `user-profile.html`, a self-contained Bootstrap 5 user profile page.

- **Bootstrap 5** and **Bootstrap Icons** are npm dependencies installed to `node_modules/`, but the HTML currently references them via CDN (`cdn.jsdelivr.net`).
- **Playwright** is installed as a dev dependency for browser-based testing, but no test scripts are wired up in `package.json` yet.

## Key design patterns in user-profile.html

- Avatar initials, name, title, department, and status badges are driven by `id` attributes (`#avatarInitials`, `#fullName`, `#headerMeta`, etc.) to support future JS population.
- Status badge colors use dedicated CSS classes (`status-active`, `status-inactive`, `status-enabled`, `status-disabled`, `status-fulltime`, `status-parttime`, `status-contractor`) rather than Bootstrap utilities, so they can be applied dynamically.
- Cards use a shared `.section-card` class; field labels/values use `.field-label` / `.field-value` (add `.mono` for monospace fields like IDs or tokens).
