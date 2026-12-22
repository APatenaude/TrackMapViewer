# Track Map Viewer

Mobile-first deep-zoom race track map viewer: a tiled photo (OpenSeadragon) with SVG layers (racing line, braking zones, markers) drawn from one JSON document per track, one URL each (`/<slug>`). Vite and vanilla TypeScript, no UI framework, installable offline app (PWA), self-hosted with Docker. The repository is public.

**Read `HANDOFF.md` when you start a session:** machine setup, how to release, product decisions, next work, and the owner's pending tests (remind him until he clears the list). `track-map-spec.md` is the first version's spec, a record only.

## Commands

| What | Command |
|---|---|
| Tile the track photos (needs libvips on PATH; once, and after a photo changes) | `npm run tiles` |
| Dev server (track.json edits show on reload; editor at `/admin`) | `npm run dev` |
| Verify | `npm run build` (type and track checks; there is no test suite), plus a browser check for anything visible |
| Test offline behavior (the service worker exists only in a production build) | `npm run preview` |
| Publish track changes, from `main` | `npm run publish-tracks` (`-- --dry-run` to rehearse) |
| The image | `docker build -t track-map .`, `docker run -p 8080:80 track-map` |

A pushed `v*` tag makes `.github/workflows/release.yml` publish `ghcr.io/apatenaude/track-map`. Deployments pull that image, they never build.

## Tracks

- `tracks/<slug>/track.json` is the source of truth (types and checks in `src/trackDoc.ts`), next to `image.jpg`. Coordinates are image pixels; `metersPerPixel` scales line widths and makes 1x replay real time.
- Lines are closed loops: node order is the travel direction, the first node is the lap start. Nodes may carry `kmh` for the replay: **never show speeds in the viewer.**
- Braking zones belong to a line, their ends snapped to it when drawn. Passing zones are free open paths. A marker's imported `svg` art is sanitized when drawn.
- `/` opens the visitor's last track, else the only listed one, else a chooser. There is no default track. A bare `/?s=` link predates the per-track addresses and always means Tremblant. The share link format (`src/shareState.ts`) is versioned: old links must keep working.
- `unlisted: true` hides a track from the lists, it does not make it private: `/tracks/index.json` still names it.
- A slug cannot be an app path (`RESERVED_SLUGS`). Layer toggles in `public/config.json` use the ids of the overlay groups made by `src/trackRender.ts`.
- **Photos are committed as normal files, never Git LFS:** an LFS pointer would break the tiling in a plain clone or Docker build.
- The photo's hash names its tile folder, so cached tiles never go stale. Use `vips dzsave`, not `vips dzi` (vips-tools 8.17 and newer). The Dockerfile copies only the photos before tiling, so a track.json edit does not tile again.

## Viewer

- `viewer.addOverlay()` must be called inside OpenSeadragon's `"open"` event. The layer groups are created once and refilled on a line switch, so toggles and upright labels keep their elements (`upright.refresh()` scans again).
- Service worker: `tracks/**` is left out of the precache on purpose. `/tracks/index.json` is network first (3 s), so a new track shows right after a deploy. Track documents and tiles carry a hash in their address and are cache first.
- On a first visit the service worker takes over after the track loaded, so `warmOfflineCache` in `src/main.ts` fetches the list, the document and the overview tiles again through it.

## Editor (`/admin`)

- Edits are immutable operations on the document (`src/editor/ops.ts`). After a line edit, `anchorLine` puts its braking zone ends and cars back at the same segment and curve position.
- `serializeTrackDoc` must stay byte-identical to prettier's output with every non-empty object expanded: saving an unchanged track must give no git diff.
- Drafts save by themselves to IndexedDB, per slug (`new-<time>` for a new track). `/<slug>?draft=<id>` previews one.
- The save endpoint (`/__editor/save` in `vite-tracks.ts`) exists only in the dev server, which listens on the whole network: it must keep accepting only loopback, localhost, same-origin requests.
- `/admin` is open on every deployment on purpose: the site is static files, so the editor only touches the visitor's own browser. Only the owner's git push publishes. There is no auth to maintain.
- Deleting a track, replacing a photo and changing a slug are manual file edits (README).

## Private files

`compose.traefik.yml` (the owner's deployment) and `analytics.json` are gitignored and never committed. `compose.yml` and `analytics.example.json` are the public versions.
