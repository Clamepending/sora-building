# Sora Building

Repo-first BuildingHub package for Sora.

Create, edit, and extend OpenAI video generations through a Videos API or provider connector.

This package mirrors the reviewed BuildingHub manifest for `sora`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Requires OPENAI_API_KEY and account access to the OpenAI Videos API where the agent runs. Sora 2 and the Videos API are deprecated and scheduled to shut down on September 24, 2026.
- Tool surface: `API`
- Tool surface: `OPENAI_API_KEY`
- Endpoint: none declared
- Capability: `API`
- Capability: `OPENAI_API_KEY`

## Setup Expectations

1. Confirm availability: Check that the account still has Videos API access before assigning Sora work.
2. Connect OpenAI: Provide OPENAI_API_KEY to the provider or local environment that will generate videos.
3. Install the building: Add the Sora studio once the external API or connector is ready.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.


