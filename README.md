# ZimaOS app store

A personal app store for ZimaOS / CasaOS with my own apps:

| App | Image | Port |
|---|---|---|
| [Youtubaar](https://github.com/mystikxkemix/Youtubaar) | `ghcr.io/mystikxkemix/youtubaar` | 8085 |
| [SelfHoster](https://github.com/mystikxkemix/self-hoster) | `ghcr.io/mystikxkemix/self-hoster` | 8090 |
| [Bank tracking](https://github.com/mystikxkemix/bank-tracking) | `ghcr.io/mystikxkemix/bank-tracking` | 8095 |
| [Family API](https://github.com/mystikxkemix/family-app) | `ghcr.io/mystikxkemix/family-api` | 8100 |
| [OVH DynDNS](https://github.com/mystikxkemix/ovh-dyndns) | `ghcr.io/mystikxkemix/ovh-dyndns` | 8105 |
| [Armorial](https://github.com/mystikxkemix/armorial) | `ghcr.io/mystikxkemix/armorial` | 8110 |

Monitoring tools made by others. Their images are not bumped by the workflow: change the
image tag and `x-casaos.version` by hand. Read the notes at the top of each compose file
before the install, and keep these pages on the LAN or behind a VPN.

| App | What is inside | Ports |
|---|---|---|
| Monitoring | [Uptime Kuma](https://github.com/louislam/uptime-kuma) (site checks), [Beszel](https://github.com/henrygd/beszel) (server health), [Dozzle](https://github.com/amir20/dozzle) (container logs) | 8130, 8115, 8120 |
| Proxy security | [GoAccess](https://github.com/xavier-hernandez/goaccess-for-nginxproxymanager) (visitors), [CrowdSec](https://github.com/crowdsecurity/crowdsec) (attacks, detect only) | 8125 |

## Add it to ZimaOS

App Store → **+** (add source) → paste:

```
https://mystikxkemix.github.io/zimaos-appstore
```

ZimaOS only accepts stores in the v2 protocol (a static site with `store.json` and
`index.json`); a zip URL is refused with "Unsupported import method".

## How it is built

The **Publish store** workflow runs on every push, every hour and on demand:

1. `scripts/bump_images.py` checks ghcr.io for a newer `M.N` image of each app (compared as numbers, so `2.21` is newer than `1.37`), then
   writes the image tag and `x-casaos.version` (`M.N.0`) and commits them. The apps tag their images `2.<merges into master>` (+1 per merged PR; it was `1.<all commits>` before).
2. The script of the official [`IceWhaleTech/build-appstore-action`](https://github.com/IceWhaleTech/build-appstore-action)
   (a fixed commit) builds the v2 store into `dist/`.
3. `dist/` goes to the `gh-pages` branch, served by GitHub Pages.

It runs on Mike's Mac: a GitHub Actions runner with the tag `zima-mac`, managed with
the Runner Control app. The Mac needs `brew install python@3.13 librsvg`. When the Mac
is off, the runs wait and the store keeps its last version. The repository is public, so
keep both protections: no `pull_request` trigger in the workflows, and every outside
contributor needs an approval before a workflow runs (Settings → Actions → General).

ZimaOS offers an update when an app's `x-casaos.version` goes up.

### Release notes

With each bump, the script also writes `x-casaos.release_notes` and `update_at`, so
ZimaOS shows what changed. Nothing to do in the app repositories:

- Each image gives its git commit and repository in its OCI labels
  (`org.opencontainers.image.revision` and `.source`, set by `docker/metadata-action`).
- The notes list the commits between the old image and the new one with a
  conventional type: `feat` (New), `fix` (Fix), `perf` (Faster). Merges, `docs`,
  `ci`, `chore`, `refactor`... are skipped. So write commit subjects for a reader.
- An app without notes gets the notes of its current version (compared with the
  previous `M.N` image). If the old commit is gone (rewritten history), the notes
  only link to the commits.
- Notes are in English (`en_US`), at most 15 lines, with a link to the full compare. The images must be
public: ZimaOS pulls them without a login, and so does the workflow.

## Layout

```
Apps/<app>/docker-compose.yml   compose + top-level x-casaos metadata
Apps/<app>/icon.svg
store-config.json               store id, name, maintainer
supported-languages.json
```

Format reference: [ZimaOS AppStore docs](https://github.com/IceWhaleTech/CasaOS-AppStore/tree/main/docs).
