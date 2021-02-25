## Introduction

This wiki has the purpose to document the SFZ Format project website and give
references and rules for maintenance.

It is built with [Gollum] which uses [Git] as content management like the website.
At the time of writing, unlike the desktop version, this one doesn't seem to support subdirectories,
so please use prefixes in page names like "Player"or "Site" for different contexts.

## GitHub and Travis-CI

The website is hosted on [GitHub] using [Git]
as content management, using 2 repositories: `source` and `master`.
The source repository is used for the website source files written in [Markdown]
format and [Liquid] language, which are used by [Jekyll],
a static pages website generator created and used by GitHub for hosting
project websites.
The master repository is used to store the generated files that are built
externally by Travis Continuous Integration service.
[Travis-CI] was chosen instead GitHub Pages to enable the use of Jekyll custom
plugins required for our purposes, following their [GitHub Pages Deployment]
documentation. However at the moment we are not using (yet?) any plugin so it might
be possible to switch from Travis deployment to GitHub Pages at any time.

[Git]:                     https://git-scm.com/
[GitHub]:                  https://github.com/sfzformat/sfzformat.github.io
[GitHub Pages Deployment]: https://docs.travis-ci.com/user/deployment/pages/
[Gollum]:                  https://github.com/gollum/gollum/
[Jekyll]:                  https://jekyllrb.com/
[Liquid]:                  https://shopify.github.io/liquid/
[Markdown]:                https://daringfireball.net/projects/markdown/syntax
[Travis-CI]:               https://travis-ci.com
