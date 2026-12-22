# mihaipopescu1985.github.io

The GitHub Pages root for this account: `https://mihaipopescu1985.github.io/`.

Three files, and deliberately nothing else.

| file | what it is for |
|---|---|
| `index.html` | so that trimming a URL lands on a page instead of a 404 |
| `robots.txt` | the only place a `robots.txt` for this host can live |
| `.nojekyll` | so the files are served exactly as they are committed |

## Why this repository exists at all

Two reasons, and neither is the page itself.

Trimming the path is the first thing a person does when a link looks
suspicious, and something crawlers do as a matter of course. Without this
repository, `https://mihaipopescu1985.github.io/` answered 404, so the answer
to "what is this host" was "nothing".

And a `robots.txt` is read from the host root and nowhere else. One under
`/BTC_pulse/` is ignored by every engine, so the `Sitemap:` line that tells an
engine where to find the project's sitemap could not be stated until this
repository existed. That line is the whole practical point of the file: the
rest of it grants nothing that its absence did not grant already.

## What must not happen to it

`robots.txt` here governs **every** path on this host, including
`/bitcoin-charts/` — the retired first version of the project, whose pages
redirect into BTC_pulse and which are, for now, the oldest indexed route
anyone has into it. A `Disallow` written here with only the root page in mind
would quietly cut that route.

## Adding a project

Nothing here needs to change. A repository with Pages enabled is served at
`/<repository>/` whether or not this page mentions it. Add a line to
`index.html` when a project is worth sending a reader to, and leave it out when
it is not.

## The page itself

Plain HTML with its stylesheet inline. It shares no stylesheet, no font file
and no script with the site it points at, because it is served from a different
repository and a shared file would be a second copy of something. It fetches
nothing from anywhere: no font CDN, no analytics, no cookie, which is a
property the project states about its own pages and which would be odd to break
on the page in front of them.

It also makes as few claims as it can get away with. No test in the BTC_pulse
repository can reach a word of this page, so anything stated here twice is
stated once without a guard. The licences, the column definitions and the
coverage are named in the catalogue and linked, not repeated.
