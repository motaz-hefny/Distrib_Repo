# AGENTS.md — MoTekLab Public Software Distribution Hub (`Distrib_Repo`)

## Mandatory Front-Page Sync Rule (All Products — Old, Current, and Future)
Whenever a new release is published for **any** MoTekLab product hosted in `Distrib_Repo` (including MetaForge, Proxy Suite, Video Encoder/`vconv`, MD Converter, Fahhim, VCEX Converter, or any future product added to `Distrib_Repo`):

1. **Always update the `Distrib_Repo` `main` front page (`README.md`):**
   - Bump the product's version number, update its release summary/features, and update its direct release/download link (`releases/tag/vX.Y.Z`) and latest blog guide link.
2. **Always update the product's subfolder manifest (`<product>/README.md`):**
   - Update the release badge, "What's New" section, package download table filenames/versions, and release links.
3. **Always update the landing page cards (`main:index.html` and `gh-pages:index.html`):**
   - Update the version badge / `Latest version` text so both `github.com/motaz-hefny/Distrib_Repo` and `motaz-hefny.github.io/Distrib_Repo/` stay 100% in sync with the latest published release.
4. **Always enrich the `Distrib_Repo` GitHub Release notes:**
   - Include the detailed changelog (`Identified`, `Added`, `Fixed`, `Changed`) and installation commands.
