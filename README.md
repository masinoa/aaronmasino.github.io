# Aaron Masino’s academic website

This site uses the Academic Pages Jekyll template, a fork of Minimal Mistakes released under the MIT License. See [LICENSE](LICENSE) for attribution and [SITE_PLAN.md](SITE_PLAN.md) for the site plan.

## Local preview

The working local environment uses rbenv with Ruby **3.4.13**, Bundler **4.1.3**, Jekyll **4.4.1**, and Node **22.17.0**. The Ruby version is recorded in `.ruby-version`. With the project dependencies available, run these commands from the repository root.

```bash
bundle check
npm run build:js
bundle exec jekyll serve --livereload --unpublished
```

Open `http://localhost:4000/`. With no local dependencies yet, use `bundle install` for Ruby gems and `npm install` for the existing JavaScript dependencies before running the commands above. The JavaScript build writes the ignored `assets/js/main.min.js` used by the responsive navigation and theme toggle. Restart Jekyll after changes to `_config.yml`.

## Editing content

- Edit the site identity and author profile in `_config.yml`, the homepage copy and Markdown highlights in `_pages/about.md`, and the masthead order in `_data/navigation.yml`.
- Edit page content in `_pages/`. Keep `published: false` while a page is under review. `--unpublished` shows those pages locally. Removing the flag includes the approved page and its configured navigation link in a normal build.
- Add approved publication and course records to `_publications/` and `_teaching/`. Use descriptive filenames and check title, date, venue, and link metadata. The exclusions in `_config.yml` keep the upstream samples out of the build.
- Store approved images in `images/` and downloadable files such as the public CV in `files/`. The homepage and published `_pages/cv.md` both link directly to `files/Masino-CV-2026.pdf`. The CV page contains a readable HTML transcription; update it alongside the PDF when the CV changes. Keep the author headshot filename in `author.avatar`.

## Production build and deployment

```bash
npm run build:js
JEKYLL_ENV=production bundle exec jekyll build
```

Inspect the generated `_site/` for correct links, canonical URLs, and sitemap entries. Review the build without `--unpublished` to confirm that draft pages and planning files are absent.

The GitHub Actions workflow in `.github/workflows/jekyll.yml` builds and deploys on pushes to `master` or on manual dispatch. It currently specifies Ruby 3.1 and Node 24. CI compatibility with the working local Ruby setup still needs verification before launch. Deployment requires owner approval.
