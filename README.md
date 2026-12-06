# mcfiles.net

A link index, resource directory, and redirect portal for web client utilities and documentation—featuring an Eaglercraft client list maintained in Google Docs and build archives hosted on Google Drive.

## Architecture & How It Works
- **Frontend & Redirects (`public/`):** Static website pages, navigational directories, redirect links, and the [Terms of Use & Privacy Policy](https://mcfiles.net/terms) (`/terms`), routed and protected via Cloudflare (`wrangler.jsonc`).
- **Client List & Reference Docs (Google Docs):** The Eaglercraft client list, categories, and reference documentation are maintained in Google Docs and indexed on the site.
- **Client Packages & Archives (Google Drive):** Custom client builds, HTML scripts, offline packages, and community forks are stored on Google Drive rather than directly in this repository.

## Repository Structure
- `public/` — Static website files and `/terms`.
- `wrangler.jsonc` — Cloudflare deployment configuration.
- `CONTRIBUTING.md` — Contribution rules, proof/evidence requirements, and review standards.
- `SECURITY.md` — Vulnerability reporting guidelines, safe harbor rules, and out-of-scope services.
- `LICENSE` — Copyright and ownership notice for repository files.

## Disclaimers & Client Safety
- **Non-Affiliation & No Official Assets:** `mcfiles.net` is not affiliated with, endorsed by, or connected to Mojang Studios, Microsoft Corporation, LAX1DUDE, or community fork maintainers. Neither this repository nor our linked Google Docs/Drive resources host or distribute official Minecraft game files, proprietary source code, or copyrighted assets.
- **Third-Party Ownership:** Indexed client builds and community forks are created, maintained, and owned solely by independent third-party developers. Build tools require users to supply their own legitimate game assets.
- **Execution & Save Data Disclaimer:** All links and client builds are provided "as is" without audit or warranty. Users assume full responsibility for running third-party scripts or HTML files in their browser and should regularly back up local singleplayer saves (`IndexedDB` / `LocalStorage`), which are stored on the launch origin rather than `mcfiles.net`.

## Contributions, Terms & Contact
- **Contributions Require Proof:** Submissions are reviewed at our sole discretion and require a clear explanation, verifiable proof/testing evidence, and any requested follow-up details. See [CONTRIBUTING.md](CONTRIBUTING.md) before opening an Issue or Pull Request.
- **Terms & Privacy:** Use of `mcfiles.net` is governed by the [mcfiles.net Terms of Use & Privacy Policy](https://mcfiles.net/terms) (governing law: State of Kansas, United States) as well as the terms of third-party providers (Cloudflare, GitHub, Google Docs, and Google Drive).
- **Support & Takedown Requests:** Copyright holders, developers, or users with inquiries or link removal requests can contact `support@mcfiles.net` with valid verification and exact URLs.
- **Security Vulnerabilities:** Do **not** post security issues in public Issues or Pull Requests—report them privately to `support@mcfiles.net` (`/.well-known/security.txt`) in accordance with [SECURITY.md](SECURITY.md) (voluntary disclosure only; no bug bounties).

## Copyright & Ownership
Copyright © 2026 `mcfiles.net`. All rights reserved. Viewing and forking this repository on GitHub solely to inspect the code or submit Issues and Pull Requests is permitted under GitHub's Terms of Service; copying, hosting, redistributing, or republishing the website source code, layout, or documentation elsewhere without explicit permission is prohibited. Third-party client builds linked from the site remain the property of their respective developers.
