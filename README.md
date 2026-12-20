# vejathegreat.github.io

Personal portfolio of Velaphi Mathebula, served by GitHub Pages at https://vejathegreat.github.io.

It's a single static page (`index.html`) with no build step. The FleetHub screenshots are in `assets/fleethub/`.

## Demo requests

FleetHub's **Request a demo** buttons open an email with the subject "FleetHub demo request" and a short template for the person's name, organisation, fleet size and the times that suit them.

FleetHub's code lives in the private `creativecast-studios/captital-fleet` repository. To give someone read-only access to it, run:

```bash
gh api -X PUT repos/creativecast-studios/captital-fleet/collaborators/<their-username> -f permission=pull
```
