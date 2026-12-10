# Leyan Wu — MIT Media Lab Portfolio

Independent copy of the personal portfolio, prepared for MIT Media Lab.
All research, publications, practice pages, images and PDFs are included.
The public personal website remains a separate project in ../eleveneigh.github.io/.

## Local preview

bundle exec jekyll serve --host 127.0.0.1 --port 4001 --livereload --livereload-port 35731 --force_polling

## Static build

bundle exec jekyll build --destination dist

GitHub repository: https://github.com/leyan-wu/mit-portfolio
Public website: https://leyan-wu.github.io/mit-portfolio/

The main branch contains the Jekyll source. The gh-pages branch contains the generated static website, with a .nojekyll file. GitHub Pages publishes gh-pages from the repository root.

To update the website, rebuild dist, commit source changes on main, and publish the generated contents of dist to gh-pages.
Search-engine indexing is discouraged with noindex and robots.txt; the site is publicly accessible for admissions review.
