# ilemotion.com

The home page of Ilemotion. Each tool lives in its own project and appears under this domain, e.g. [Ohùn](https://github.com/basziola/ohun) at `/ohun`.

## Updating the site

Everything you see (headline, projects, clients, about text, email) lives in `content.json`. Edit that file and push; the page rebuilds itself from it. Images live in `work/`, `clients/` and `brand/`.

`projects.html` (All work), `tools.html` (Free tools) and `resources.html` (Resources) are copies of `index.html` with `<body data-page="projects">`, `"tools"` or `"resources"`. After changing `index.html`, re-make them the same way.
