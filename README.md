# mcfiles.net

A link index, resource directory, and portal site for web client utilities and documentation—featuring an Eaglercraft client list maintained in Google Docs and build archives hosted on Google Drive.

## Architecture & How It Works
- **Frontend & Navigation (`public/`):** Static website pages, navigational directories, indexed links, and the [Terms of Use & Privacy Policy](https://mcfiles.net/terms) (`/terms`), routed and protected via Cloudflare (`wrangler.jsonc`).
- **Client List & Reference Docs (Google Docs):** The Eaglercraft client list, categories, and reference documentation are maintained in Google Docs and indexed on the site.
- **Client Packages & Archives (Google Drive):** Custom client builds, HTML scripts, offline packages, and community forks are stored only on Google Drive, not in this repository or on the `mcfiles.net` website itself.

## Repository Structure
- `public/` — Static website files and `/terms`.
- `wrangler.jsonc` — Cloudflare deployment configuration.
- `CONTRIBUTING.md` — Contribution rules, proof/evidence requirements, and review standards.
- `SECURITY.md` — Vulnerability reporting guidelines, safe harbor rules, and out-of-scope services.
- `LICENSE` — Copyright and ownership notice for repository files.

## Disclaimers & Client Safety
- **Non-Affiliation & Where Files Are Kept:** NOT AN OFFICIAL MINECRAFT SERVICE. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. `mcfiles.net` is not affiliated with, endorsed by, or connected to Mojang Studios, Microsoft Corporation, LAX1DUDE, or community fork maintainers. This repository does not contain official Minecraft game files or playable client builds. Playable builds in our archive are stored only on Google Drive and are made by third parties. All Minecraft trademarks, assets, and intellectual property belong solely to Mojang Studios and Microsoft Corporation.
- **Third-Party Clients:** Indexed client builds and community forks are created and maintained by independent third-party developers, not by `mcfiles.net`. Build tools require users to supply their own legitimate game assets.
- **Execution & Save Data Disclaimer:** All links and client builds are provided "as is" without audit or warranty. Users assume full responsibility for running third-party scripts or HTML files in their browser and should regularly back up local singleplayer saves (`IndexedDB` / `LocalStorage`), which are stored on the launch origin rather than `mcfiles.net`.

## Contributions, Terms & Contact
- **Contributions Require Proof:** Submissions are reviewed at our sole discretion and require a clear explanation, verifiable proof/testing evidence, and any requested follow-up details. See [CONTRIBUTING.md](CONTRIBUTING.md) before opening an Issue or Pull Request.
- **Terms & Privacy:** Use of `mcfiles.net` is governed by the [mcfiles.net Terms of Use & Privacy Policy](https://mcfiles.net/terms) (governing law: State of Kansas, United States) as well as the terms of third-party providers (Cloudflare, GitHub, Google Docs, Google Drive, Discord, and Reddit).
- **Support & Takedown Requests:** Copyright holders, developers, or users with inquiries or removal requests can contact `support@mcfiles.net`. [Section 5 of the Terms](https://mcfiles.net/terms#copyright-policy) explains what to send and what we remove.
- **Security Vulnerabilities:** Do **not** post security issues in public Issues or Pull Requests—report them privately to `support@mcfiles.net` (`/.well-known/security.txt`) in accordance with [SECURITY.md](SECURITY.md) (voluntary disclosure only; no bug bounties).

## Copyright & Ownership
Copyright © 2026 `mcfiles.net`. All rights reserved. Viewing and forking this repository on GitHub solely to inspect the code or submit Issues and Pull Requests is permitted under GitHub's Terms of Service; copying, hosting, redistributing, or republishing the website source code, layout, or documentation elsewhere without explicit permission is prohibited. Third-party client builds linked from the site remain the property of their respective rights holders.
