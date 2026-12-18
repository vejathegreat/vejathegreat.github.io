# vejathegreat.github.io

Personal portfolio of Velaphi Mathebula, served by GitHub Pages at https://vejathegreat.github.io.

It's a single static page (`index.html`) with no build step.

## Access requests for private repositories

The **Request access** buttons open the issue form in `.github/ISSUE_TEMPLATE/access-request.yml`.

To approve a request:

```bash
gh api -X PUT repos/vejathegreat/<repo>/collaborators/<their-username> -f permission=pull
```

Then close the issue with a short note.

To offer another private repository, add its name to the `repository` dropdown in the form. Then add a card to `index.html` with a link ending in `&repository=<repo-name>`.
