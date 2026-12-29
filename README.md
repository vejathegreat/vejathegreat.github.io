# vejathegreat.github.io

Personal portfolio of Velaphi Mathebula, served by GitHub Pages at https://vejathegreat.github.io.

It's a single static page (`index.html`) with no build step. The screenshots are in `assets/`, one folder per project, and open from each project's **Screenshots** button. `assets/share.jpg` is the picture shown when the page is shared. Space Grotesk, Inter and JetBrains Mono load from Google Fonts.

## Demo requests

FleetHub's **Request a demo** buttons open an email with the subject "FleetHub demo request" and a short template for the person's name, organisation, fleet size and the times that suit them.

Untamed Africa has the same button, with the subject "Untamed Africa demo request". Its screenshots are in `assets/untamed/`.

FleetHub's code lives in the private `creativecast-studios/captital-fleet` repository. To give someone read-only access to it, run:

```bash
gh api -X PUT repos/creativecast-studios/captital-fleet/collaborators/<their-username> -f permission=pull
```
