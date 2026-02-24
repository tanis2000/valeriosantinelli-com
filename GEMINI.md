# Valerio Santinelli - Personal Website

## Tech Stack
* **Static Site Generator**: [Hugo](https://gohugo.io/)
* **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
* **CSS Processing**: PostCSS (via `@tailwindcss/postcss`)

## Project Structure
* `assets/css/main.css`: Core Tailwind CSS v4 imports.
* `content/`: Contains all the Markdown content, organized by sections:
  * `blog/`: Articles and blog posts.
  * `games/`: Projects and video games portfolio.
  * `music/`: Music-related speaking/content.
  * `writing/`: Writing content.
  * `management/`: Management experiences.
* `layouts/`: Custom Spotlight-inspired templates.
  * `layouts/_default/baseof.html`: Base responsive structural shell.
  * `layouts/index.html`: Homepage layout displaying bio and recent articles.
  * `layouts/_default/list.html`: Dynamic grid for rendering section listings.
  * `layouts/_default/single.html`: Minimalist typography viewer for reading individual markdown pages.
  * `layouts/partials/header.html` & `footer.html`: Navigation fragments with dark-mode toggling logic.
* `.github/workflows/deploy.yml`: GitHub Action configuration for continuous deployment to OVH via FTP upon pushing to the `main` branch.

## Theme & Styling Notes
The site utilizes a custom theme deeply inspired by the premium TailwindUI "Spotlight" template. It includes native dark-mode toggling powered by vanilla JavaScript inside `baseof.html` which manipulates the `dark` class on the `<html>` root node based on `localStorage`.

## Deployment
Deployment is fully automated upon a Git Push. Ensure that the following Repository Secrets are populated in GitHub:
* `FTP_SERVER`
* `FTP_USERNAME`
* `FTP_PASSWORD`
