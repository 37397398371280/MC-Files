# mcfiles.net

Web frontend and policies for `mcfiles.net` — an Eaglercraft client list and resource directory backed by Google Docs (for the client list and documentation) and Google Drive (for hosted files).

## How It Works
- **Website (`public/`):** Static site pages, navigation, and the Terms of Use & Privacy Policy (`/terms`), deployed via Cloudflare (`wrangler.jsonc`).
- **Client List & Docs (Google Docs):** The main Eaglercraft client list, categories, and reference documentation are maintained in Google Docs and linked from the site.
- **Files & Builds (Google Drive):** Client builds and related files are stored and shared through Google Drive rather than directly in this GitHub repository.

## Project Structure
- `public/` — Static website files and `/terms`.
- `wrangler.jsonc` — Cloudflare deployment configuration.
- `CONTRIBUTING.md` — Contribution rules, proof/evidence requirements, and review standards.
- `SECURITY.md` — Vulnerability reporting guidelines and out-of-scope services.

## Rules, Assets & Contributions
- **No Official Game Assets:** Neither this repository nor our linked Google Docs/Drive resources host or distribute official Minecraft game files, proprietary code, or copyrighted assets owned by Mojang Studios or Microsoft Corporation.
- **Contributions Require Proof:** Not all Issues or Pull Requests will be accepted. Submissions require clear explanations, verifiable proof/testing evidence, and any requested follow-up details. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.
- **Third-Party Platforms:** Google Docs, Google Drive, GitHub, and Cloudflare are operated by their respective providers and are governed by their own terms and privacy policies in addition to the [mcfiles.net Terms of Use & Privacy Policy](https://mcfiles.net/terms).

## Contact & Security
- **Support, Takedowns & Inquiries:** `support@mcfiles.net`
- **Security Vulnerabilities:** Do **not** open public Issues or Pull Requests for security issues—report them privately to `support@mcfiles.net` per [SECURITY.md](SECURITY.md).
