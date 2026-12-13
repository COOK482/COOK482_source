# COOK482 recipe source

The recipes, photos, and Hexo build configuration for [COOK482](https://cook482.zjyang.dev)
live here.

## Publish a recipe

1. Copy [template.md](template.md) into [`_posts/`](_posts/) and give it a new
   filename. Use the existing recipes as examples for the front matter and
   formatting.
2. Add any photos to [`images/`](images/) and reference them in the recipe.
3. Push or merge the changes into `main`. GitHub Actions builds the site with
   Hexo and publishes it to GitHub Pages. A push to `main` in the
   [Hipaper theme repo](https://github.com/COOK482/COOK482-hexo-theme-hipaper)
   also triggers a rebuild.

Check the [publishing workflow runs](https://github.com/COOK482/COOK482.github.io/actions/workflows/publish.yml)
to see whether a deployment succeeded. The Hexo config and npm manifest are
in [`hexo/`](hexo/).

> [!WARNING]
> **Do not push recipes, images, or generated site files directly to
> `COOK482/COOK482.github.io`.** Push recipe changes to this repository.
> The [`COOK482.github.io` repository](https://github.com/COOK482/COOK482.github.io)
> holds the publishing workflow and GitHub Pages settings for the live site.
> Its workflow checks out the recipes and theme, generates the site, and
> publishes the output as a Pages artifact.
