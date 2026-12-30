# Website

Built with Hugo. Content lives in `content/`, layouts in `layouts/`, and styles in
`assets/css/site.css`. No downloaded fonts or client-side JavaScript.

## Writing guides

- The page menu lists the second and third level headings.
- `{{< section-links "heading-id" >}}` links to a section's subsections. It only shows when the page menu has no room for
  them.
- `{.stacked}` below a table gives each cell its own line on small screens. Use it when the second column holds prose.

## Local preview

Clone the repository, then run `just serve`.
Open <http://localhost:1313>.

Build the published site with `hugo --minify`.

## Development

You need [just](https://github.com/casey/just), [uv](https://docs.astral.sh/uv/) and [Hugo](https://gohugo.io/).

- `just init`: install the git hooks
- `just format`: format the repo and lint the workflows
- `just update-git-hook-dependencies`: update the git hooks

## Version check

Update `static/api/v1/public/version.json` when publishing a release.
Hugo also copies that payload to `/api/v1/public/version` for older app versions.
New clients use `/api/v1/public/version.json` so GitHub Pages serves it as `application/json`.

Deploy the website before releasing an app that uses the new endpoint.

## Links

- [Hugo](https://gohugo.io/)
