# Flogo Data Pipeline — user manual (published site)

This repository holds only the **published website** of the Flogo Data Pipeline user manual:
**<https://mpandav-tibco.github.io/flogo-datapipeline-docs/>**

| Version | For | Read it |
|---|---|---|
| `master` (default) | Standalone pipelines: `.datapipeline` projects on the Studio's canvas | <https://mpandav-tibco.github.io/flogo-datapipeline-docs/master/> |
| `flogo3` | Pipelines as resources of Flogo 3 apps | <https://mpandav-tibco.github.io/flogo-datapipeline-docs/flogo3/> |

The `gh-pages` branch is generated with [MkDocs](https://www.mkdocs.org),
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) and [mike](https://github.com/jimporter/mike)
from the manual's sources, which live in the `docs/` folder of the source repository; GitHub Pages
serves that branch. Don't edit it by hand: change the sources and publish again, as `docs-site/README.md`
in the source repository describes.
