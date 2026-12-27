+++
title = "Contributing Code"
description = "Working on the Meridian and Bifrost themes, build pipelines, CI, and deploy chain for the Wheel of Heaven sites."
sort_by = "weight"
weight = 20
template = "section.html"
+++

For people writing or modifying the code that turns the
[content repos](@/contributing/content/_index.md) into deployed sites.
Zola builds the reading site, the JSON API, the asset CDN and this docs
site. The live reading site uses Bifrost. The local preview uses the
separate [Meridian theme](@/components/meridian.md). Python runs the
image and video pipelines.

## Most contributors only touch one or two of these

| If you're working on… | Start here |
|---|---|
| Setting up the multi-repo dev environment | [Local Setup](@/contributing/dev/local-setup.md) |
| Reviewing the new full-site theme locally | [Meridian site theme](@/components/meridian.md) |
| Templates, SCSS, Markdown components (Bifrost) | [Bifrost Theme](@/contributing/dev/bifrost-theme.md) |
| Iterating on the theme without a 3-minute rebuild | [Fast Theme Loop](@/contributing/dev/fast-theme-loop.md) |
| Image processing, build pipeline, content validation | [Pipelines](@/contributing/dev/pipelines.md) |
| Per-page Open Graph cards (social unfurls) | [OG Image Pipeline](@/contributing/dev/og-image-pipeline.md) |
| Auto-posting new content to Telegram, Bluesky, etc. | [Social Broadcast Pipeline](@/contributing/dev/social-broadcast.md) |
| Splitting long library-book paragraphs across languages | [Paragraph Split Tooling](@/contributing/dev/paragraph-split-tooling.md) |
| Generating ElevenLabs audio plays for library books | [Audio Play Pipeline](@/contributing/dev/audio-play-pipeline.md) |
| Scaffolding scenes / SFX / pauses for a full-featured audio play | [Audio Play Cue Sheets](@/contributing/dev/audio-play-cue-sheets.md) |
| Rendering cinematic-audiobook videos (web view + YouTube MP4) | [Cinematic Audiobook](@/contributing/dev/cinematic-audiobook.md) |
| Publishing videos to YouTube / video platforms + channel branding | [Video Channels & Publishing](@/contributing/dev/video-channels.md) |
| Cloudflare Pages, DNS, headers, redirects | [CI & Deploy](@/contributing/dev/ci-deploy.md) |

If you're starting cold, [Local Setup](@/contributing/dev/local-setup.md)
is the dependable entry point — it covers cloning each repo with the
right submodule flags, installing tools via `mise`, and running the
dev server.

## Bigger picture

Before touching code, the
[Architecture Overview](@/architecture/overview.md) is worth ten
minutes — it explains the submodule relationships, why the API and
www share content, and where things sit in the build chain.

## A few cross-cutting conventions

These apply across all the per-page guides below.

- **Submodules use SSH except when CI needs them.** `.gitmodules`
  entries that Cloudflare Pages must clone (bifrost) use HTTPS; the
  rest use SSH. See [Conventions](@/getting-started/conventions.md).
- **Zola version is pinned in `mise.toml`.** Each site repo also
  pins Zola in its Cloudflare Pages build command. When bumping,
  update both.
- **The build environment is Zola-only.** CF Pages downloads the
  Zola binary at build time via curl; no Rust toolchain on the
  runner. Build commands all follow the same shape — see
  [CI & Deploy](@/contributing/dev/ci-deploy.md).
