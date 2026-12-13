Public source repo for [COOK482](https://cook482.github.io).

To contribute, copy template.md, rename and edit it following examples in /_posts.
## Publishing

Push or merge recipe changes into `main` to publish them. GitHub Actions
triggers the [publishing workflow](https://github.com/COOK482/COOK482.github.io/actions/workflows/publish.yml),
which builds Hexo with the Hipaper fork and deploys to
[cook482.zjyang.dev](https://cook482.zjyang.dev).

The site configuration and npm manifest live in [hexo/](hexo/). The publishing
runner stages the recipes and assets from this repository in Hexo's
`source/` directory. See the [Pages repository](https://github.com/COOK482/COOK482.github.io)
for the Actions setup and preview instructions.
