# bare-site-tree

Writes a simple index.html file tree of a folder for GitHub Pages. [Preview here.](https://munr0.github.io/bare-site-tree/)

```yaml
- uses: munr0/bare-site-tree@main
  with: { path: dist, title: munr0 docs }
- uses: actions/upload-pages-artifact@v5
  with: { path: dist }
```

| Input   | Required | Default | Description            |
| ------- | -------- | ------- | ---------------------- |
| `path`  | yes      |         | Folder to index.       |
| `title` | no       | `Files` | Page `<h1>` and `<title>`. |

- Runs on Linux runners.
- Overwrites `<path>/index.html`.
- Upload that same `path` with [`upload-pages-artifact`](https://github.com/actions/upload-pages-artifact) and the tree becomes your site's home page.
