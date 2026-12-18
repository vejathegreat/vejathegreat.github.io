# vejathegreat.github.io

Personal portfolio of Velaphi Mathebula, served by GitHub Pages at https://vejathegreat.github.io.

It's a single static page (`index.html`) with no build step.

## Access requests for private repositories

The **Request access** buttons open the issue form in `.github/ISSUE_TEMPLATE/access-request.yml`.

Private repositories offered here live in the `creativecast-studios` organisation, so approved people get **read-only** access as outside collaborators. They can view and clone the code, but they can't push, open branches or change settings.

To approve a request, give read access:

```bash
gh api -X PUT repos/creativecast-studios/<repo>/collaborators/<their-username> -f permission=pull
```

Then close the issue with a short note. To remove someone's access:

```bash
gh api -X DELETE repos/creativecast-studios/<repo>/collaborators/<their-username>
```

To see who has access:

```bash
gh api repos/creativecast-studios/<repo>/collaborators --jq '.[] | [.login, .role_name] | @tsv'
```

Only offer repositories owned by the organisation. On a repository owned by a personal account, GitHub ignores `permission=pull` and every collaborator gets write access.

To offer another private repository:

1. Transfer it to `creativecast-studios`.
2. Add its name to the `repository` dropdown in the form.
3. Add a card to `index.html` with a link ending in `&repository=<repo-name>`.
