# Aaron Masino’s academic website

This is the source for [aaronmasino.com](https://aaronmasino.com), built with Academic Pages and Jekyll. See [LICENSE](LICENSE), [SITE_PLAN.md](SITE_PLAN.md), and [AGENTS.md](AGENTS.md).

## Local preview

Use Ruby 3.4.13 (from `.ruby-version`), Bundler 4.1.3, and Node 22.17.0 to match the deployment workflow. The verified local Jekyll version is 4.4.1. From the repository root, run `bundle install` and `npm install` when setting up the project or when dependencies change. The repository intentionally ignores the locally generated lockfiles.

```bash
bundle check
npm run build:js
bundle exec jekyll serve --livereload
```

Open `http://localhost:4000/`. Add `--unpublished` to preview a page with `published: false`. Restart Jekyll after changing `_config.yml`. Re-run `npm run build:js` after changing JavaScript. The generated bundle is ignored by Git.

## Edit content

- Edit the homepage in `_pages/about.md`, including its **Selected highlights** list. The website title links home. The primary navigation is Research, Leadership, Teaching, and CV, in that order in `_data/navigation.yml`.
- Edit Research, Leadership, and Teaching in their respective Markdown files under `_pages/`. Keep existing permalinks, check each page’s front matter description after substantive edits, and use `relative_url` for internal content links.
- Update `_pages/cv.md` and the public PDF in `files/` together. Preserve `/cv/#bibliography` as the link to the comprehensive publication record. Keep citations in both CV formats and representative contributions on Research. The standalone Publications page is retired and the retained Academic Pages collections are excluded from builds. If the PDF filename changes, update the links on Home and CV and check that the old file can be removed from the current checkout.
- Edit sidebar identity, appointment, affiliation, links, and avatar in the `author` section of `_config.yml`. Keep approved images in `images/` and use descriptive alternative text. If replacing the headshot, check the social preview image settings in the same configuration.
- Keep handoffs, unpublished materials, and local validation files out of the public repository. Jekyll exclusions affect the site artifact only. Any source or history pushed to GitHub is publicly accessible.

## Validate a production build

```bash
npm run build:js
JEKYLL_ENV=production bundle exec jekyll build --baseurl ""
git diff --check
git status --short
```

Inspect `_site/` after the build. Open Home, Research, Leadership, Teaching, CV, Sitemap, and the 404 page. Test the navigation, bibliography link, CV download, headshot, and both framework figures. Check representative desktop, tablet, and narrow mobile layouts in both themes, including keyboard focus and menus. Check changed external links, page metadata, and that `robots.txt` points to the XML sitemap on the canonical domain. Review the artifact for draft, template, and internal files, and review the Git diff and staged paths for public disclosure separately.

## Publish an approved update

1. Confirm [repository Pages settings](https://github.com/masinoa/aaronmasino.github.io/settings/pages) use **GitHub Actions** as the source. The `github-pages` deployment environment must permit `master`. Verify the GitHub Pages URL before the first custom-domain cutover.
2. Review the worktree, stage the approved paths explicitly with `git add` (use `git add -u` with explicit paths for approved deletions), and inspect `git diff --cached`. After owner approval to publish, commit on `master` and run `git push origin master`. Include any new approved pages or assets in the commit.
3. Monitor [the Pages workflow](https://github.com/masinoa/aaronmasino.github.io/actions/workflows/jekyll.yml) through the deploy job. `.github/workflows/jekyll.yml` runs on pushes to `master` or can be dispatched from Actions. On Ubuntu 24.04 it builds JavaScript with `npm run build:js`, runs Jekyll with `JEKYLL_ENV=production` and the Pages-provided origin and base path, uploads `_site`, then deploys through the `github-pages` environment. The workflow uses `contents: read`, `pages: write`, and `id-token: write`.
4. At the URL reported by the deploy job, verify HTTPS, styling, navigation, a missing route, the sitemap, the CV download, and a direct load of the CV bibliography. After cutover, also verify the `www` redirect to the apex.

This public repository is `masinoa/aaronmasino.github.io`, with SSH remote `git@github.com:masinoa/aaronmasino.github.io.git`. It is a project site. Its default GitHub Pages URL is `https://masinoa.github.io/aaronmasino.github.io/`. Local production builds use `url: https://aaronmasino.com` and an empty `baseurl` from `_config.yml`. Actions builds use the URLs reported by GitHub Pages. Rerun the workflow after the custom domain is active to build for the apex with an empty base path.

### Custom domain

Verify `aaronmasino.com` using the TXT record GitHub supplies in the `masinoa` account’s Pages settings. Set the custom domain on this repository before directing its web DNS to GitHub Pages. For the apex, use GitHub’s four IPv4 `A` records (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) or a supported apex alias to `masinoa.github.io`. For IPv6, use GitHub's published `AAAA` records if desired. Point `www` with a `CNAME` to `masinoa.github.io`. Keep existing mail and verification records. Enable **Enforce HTTPS** once GitHub provisions the certificate. GitHub Actions publishing uses the Pages setting for the custom domain. [GitHub domain setup](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

### Troubleshoot or roll back

- **Configure GitHub Pages fails** — Check that Pages is enabled with GitHub Actions as the source and that the workflow can read the Pages configuration.
- **Dependency or build failure** — Read the first failing step in Actions. Check Ruby, Bundler, and Node against the versions above, rerun the production build locally, and compare the resolved dependencies. The lockfiles are local, so CI can resolve newer compatible versions.
- **HTML loads but assets return 404** — Check that generated stylesheet and navigation URLs use the origin and base path reported by Pages. Check the uploaded `_site` artifact for the requested files. For deploy permission errors, verify the environment permits `master` and the token has Pages and OIDC permissions.
- **Custom domain or HTTPS fails** — Check Pages domain verification, apex and `www` DNS, and certificate status. Allow time for DNS propagation and certificate issuance.
- **An approved update needs to be undone** — Identify the last successful deployment in Actions. Revert the faulty commit on `master` with `git revert <commit>`, run the production checks, then push the approved revert and monitor the redeployment. For a DNS cutover rollback, restore the previous web DNS and hosting settings with owner approval.
