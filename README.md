# Cold Case Files

Detective games in the style of Unsolved Case Files: ten cold cases, each with three objectives that unlock one after another.

| Case | Folder | Format |
| --- | --- | --- |
| The Birch Lane File (1987) | `cases/birch-lane/` | Web (+ printable PDF) |
| The Teviot Inn (1994) | `cases/teviot/` | Web |
| Closing Night (2004) | `cases/closing-night/` | Web |
| The Westbury Hoard (1998) | `cases/westbury-hoard/` | Web |
| The Kittiwake Light (1981) | `cases/kittiwake-light/` | Web |
| Night Owl (1977) | `cases/night-owl/` | Web |
| The Escarpment Road (1968) | `cases/escarpment-road/` | Web |
| The Night Train (1959) | `cases/night-train/` | Web |
| The Setter (1991) | `cases/the-setter/` | Web |
| Fiddler's Rapids (1985) | `cases/fiddlers-rapids/` | Web |

## Detective's Toolkit

`tools/` is a standalone page with a cryptogram solver (manual letter-for-letter substitution with counts), a Caesar shift wheel, mirror alphabet (Atbash), A=1 numbers, a keyword (Vigenère) cipher and a manual anagram board. Every case page links to it: select text in any document and a **Decode** button opens the toolkit in a sheet with that text loaded. Results can be added to the case notes.

To add the toolkit button to a new case page, run `python3 inject_toolkit.py cases/<case>/index.html` (kept outside this repo) or copy the `<!-- ccf-toolkit -->` block from an existing case.

## How it works

- Everything is static HTML. There's no server, database or build step.
- Each web case is one self-contained `index.html`. Rounds 2 and 3, the solutions and the epilogue are encrypted with the correct answers to the round before, so they can't be read in the page source. That makes it safe to host in a public repo.
- Progress is saved in the browser's `localStorage`, one key per case, on this device only. The landing page (`index.html`) reads those keys to show which cases are solved or in progress.

## Hosting on GitHub Pages (free)

1. In this repo, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`. Save.
3. After a minute the site appears at `https://<username>.github.io/<repo>/`.

### Using your own subdomain (e.g. `cases.example.com`)

1. In **Settings → Pages → Custom domain**, enter `cases.example.com` and save. GitHub adds a `CNAME` file to the repo.
2. At your domain's DNS provider, add a **CNAME** record. Set the name to `cases` and the value to `<username>.github.io`.
3. Wait for DNS to update (minutes to a few hours), then tick **Enforce HTTPS**.

(Cloudflare Pages works too: connect the repo, leave the build command empty, set the output directory to `/`, then add the custom domain.)

## Adding a new case

1. Make a new folder under `cases/` containing the case's `index.html`.
2. Add an entry to the `CASES` list near the bottom of the root `index.html`. Use the same `key` that the case page uses for `localStorage` (the `const KEY = "..."` line).

The answer sheets and generator scripts are deliberately left out of this repo, because they contain the solutions in plain text.
