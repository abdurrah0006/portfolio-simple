# Simple Portfolio

A single-page portfolio template exploring a compact introduction, experience timeline and project grid.

[Live site](https://abdurrah0006.github.io/portfolio-simple/) · [Case study](https://abdurrah0006.github.io/#/projects/portfolio-simple)

![Simple Portfolio preview](screenshots/cover.webp)

## What it does

The template puts an introduction and section navigation above a short project list and a sample contact form.

- Sample profile
- Experience timeline
- Project gallery
- Contact form layout

## Technology

`HTML` · `CSS` · `JavaScript`

HTML supplies the content and CSS controls the responsive sections. Small JavaScript interactions handle navigation.

## Run locally

From the repository root, serve the site with Python 3.

```sh
python -m http.server 5500 --directory "Portfolio"
```

Open [localhost:5500](http://localhost:5500/) in a browser.

## Implementation notes

The initial page expected images and styles in different directories. Matching the actual asset hierarchy brought back the intended layout.

I learned how a predictable folder structure reduces the number of links that need repair when publishing.

## More screenshots

![Simple Portfolio view 2](screenshots/view-1.webp)

## Deployment

The Pages workflow publishes from `main`. [View the workflow](.github/workflows/pages.yml).
