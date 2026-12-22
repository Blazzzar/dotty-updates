# dotty-updates

The public update channel ("shelf") for the **Dotty** WordPress plugin
(slug `dotty`) — served by GitHub Pages at
`https://blazzzar.github.io/dotty-updates/`.

Sites running Dotty read `dotty.json` (which versions exist on the
`stable` and `beta` tracks, plus retained releases for one-click
rollback) and download the built zips from `zips/`.

Nothing sensitive lives here: the zips contain only the plugin code and
its one self-contained page — no images, no settings, no keys. The source,
history, and docs live in the private [`dotty`](https://github.com/Blazzzar/dotty)
repo.

**Don't edit this repo by hand** — `bin/publish-channel.sh` in the code
repo writes the manifest, adds the new zip, trims retention to the last
5 releases, and prunes unreferenced zips.
