<p align='center'><img src='docs/brand/banner.svg' alt='Technology & creative profile banner' width='100%'></p>
<p align='center'><img src='docs/brand/mark.svg' alt='Technology & creative profile mark' width='52'></p>


Source repository for the Kastine Augak website hosted at [kastineaugak.kesug.com](https://kastineaugak.kesug.com/).

## Purpose

The site is the public home for Kastine Augak's professional profile, technology and innovation work, research, publishing, projects, articles and digital media.

## Project details

- **Repository:** [Augak/Kastineaugak-kesug-website](https://github.com/Augak/Kastineaugak-kesug-website)
- **Live host:** InfinityFree
- **Public URL:** https://kastineaugak.kesug.com/
- **Maintainer:** Kastine Augak
- **Deployment model:** source maintained in GitHub; hosting files are deployed to the InfinityFree web root (`htdocs`).

## Development principles

Changes should preserve the site's existing content and working URLs while improving clarity, mobile usability, accessibility, performance and search discoverability.

- Design for phones and affordable Android hardware first.
- Keep pages lightweight and usable on slower connections.
- Use semantic HTML, keyboard-visible focus and meaningful image alternatives.
- Keep navigation and page structure consistent.
- Use canonical URLs, descriptive page titles and accurate structured data.
- Do not add decorative controls that do not perform a real action.
- Do not publish credentials, private contact data or user-submitted information.

## Local review

This repository does not currently document a package-based build process. Review the existing source files before introducing a framework, build system or new runtime dependency. For a static HTML/CSS/JavaScript site, a local static server is sufficient; PHP pages, if added later, must be tested with a PHP-capable local server.

## Deployment

The production site is hosted on InfinityFree. The repository README does not establish an automated deployment workflow, so a Git push alone must not be treated as a production deployment.

For a manual deployment:

1. Review and test the changed files locally.
2. Back up the current hosting files before replacing them.
3. Upload the intended site files to the hosting account's `htdocs` directory.
4. Keep credentials outside the repository. If FTP deployment is automated later, store credentials only in GitHub Actions secrets.
5. Open the live site on a phone and desktop and verify the changed pages, navigation, forms and assets.

Do not configure a second host to replace the existing production site without an explicit migration decision.

## Security and privacy

- Never commit passwords, FTP credentials, API keys, private keys or database credentials.
- Keep any future server-side secrets out of browser-delivered JavaScript.
- Request camera, location or other sensitive browser permissions only when a user starts a feature that needs them.
- Explain any data collection before enabling it.

## Status and limitations

This repository is the source of the InfinityFree-hosted website. A successful GitHub commit does not prove that the live host has been updated. Production readiness requires a successful upload and a real-browser check of the deployed site.

## Maintainer

**Kastine Augak** — Technology, Innovation & Digital Media.
