# Personal Music Assistant changelog

## 2.11.3.dev1

- Integrate stable 2.11.3, including playlist migration, private playlists,
  remaster preferences and improvements to Sonos, AirPlay and Spotify.
- Keep edition-aware local imports and album refresh checks with source visibility
  and title/artist validation. Use the upstream release-track parser.
- Recheck surviving album mappings after deleting a separate local copy, so a
  folder rename does not leave the old album artist attached.
- Merge similar tracks before pagination and keep single additions synchronous
  with the requesting user's permissions.
- Adapt Sonic reconciliation to the dedicated analysis database, preserve FLAC
  sidecars, offline CPU/CUDA analysis and complete scans, and route both Sonos
  artwork paths through the optional HTTPS endpoint.
- Guest accounts lose playback control. Alexa users should migrate to Alexa Devices.

## 2.10.16.dev1

- Integrate the official Music Assistant 2.10.16 security patch, and build from
  the exact official 2.10.16 image so the patched JSON dependencies are included.
- Preserve all personal runtime overlays, including FLAC editions, analysis
  sidecars and Sonos HTTPS artwork.

## 2.10.15.dev1

- Integrate official stable 2.10.15, including 2.10.14, and use its exact image base.
- Preserve all personal edition/album protections, FLAC recommendations, combined
  Similar Tracks, Sonos HTTPS artwork, analysis sidecars, offline CPU/CUDA support,
  Sonic reconciliation, one-second metadata pacing, complete background scans and
  synchronous single-track playlist additions.
- Combine lazy provider exports with official auto_setup type overloads, keeping
  standalone offline imports and the official Smart Fades hardware setup policy.
- Retain official self-titled album folders, multi-file CUE handling, WiiM seek,
  WebDAV setup and SoundCloud token-refresh fixes.
- Validate the complete filesystem suites alongside the existing personal checks.

## 2.10.13.dev1

- Integrate official stable 2.10.13 and all intervening stable patches; use the
  exact official 2.10.13 container base.
- Preserve local-edition identity, safe album refresh, local FLAC recommendations,
  combined Similar Tracks, Sonos HTTPS artwork, precomputed analysis sidecars,
  offline CPU/CUDA support, Sonic reconciliation, one-second metadata pacing,
  complete background scans and synchronous single-track playlist additions.
- Retain upstream asynchronous tag probing and ReplayGain parsing, duplicate-album
  performance improvements, Sonos grouping recovery and Smart Fades download retries.
- Preserve both the upstream model-download regression and the personal CPU/CUDA tests.

## 2.10.9.dev1

- Integrate official stable 2.10.9 and use its exact container base.
- Preserve local-edition matching, local FLAC recommendations, combined Similar
  Tracks, Sonos HTTPS artwork, analysis sidecars, Sonic reconciliation,
  one-second metadata pacing and synchronous single-track playlist additions.
- Retain upstream Sonic filtering for audiobooks, podcasts and radio alongside
  the offline CPU/CUDA model and embedding device handling.
- Include upstream Sendspin pairing, player availability and playback fixes.
- Expand image validation to cover Sonic model setup and the complete queue suite.

## 2.10.8.dev1

- Integrate official stable 2.10.8 and use its exact container base.
- Preserve all personal local-edition, FLAC recommendation, Similar Tracks,
  Sonos artwork, analysis sidecar, Sonic reconciliation, metadata pacing and
  synchronous single-track playlist changes.
- Combine upstream DSD PCM container sizing with the personal decoded-codec
  override and precomputed analysis support.
- Retain upstream playback, provider, queue and Home Assistant fixes.

## 2.10.7.dev1

- Integrate official stable 2.10.7 and use its exact container base.
- Preserve local-edition matching, FLAC resolution, combined Similar Tracks,
  Sonos HTTPS artwork, analysis sidecars, Sonic reconciliation, one-second
  metadata pacing and synchronous single-track playlist additions.
- Combine upstream Sonic rebuild locking and failed-build retries with analysis
  replacement detection and forced Character reconstruction, including retries.
- Retain upstream Last.fm incomplete-search protection so a local miss does not
  become a permanent cached miss while providers are unavailable.
- Validate Last.fm and Sonos regressions alongside the existing personal suites.

## 2.10.6.dev7

- Install the Sonic Similarity reconciliation source into the personal container;
  `2.10.6.dev6` published the source commit but omitted these provider files from the
  image overlay and therefore retained the previous runtime behaviour.
- Add a build-time check against the installed package so future images cannot pass
  when the stale-entry pruning, analysis-state token or forced Character rebuild is
  absent.

## 2.10.6.dev6

- Reconcile Character with the current Sonic analysis rows, pruning deleted tracks
  and replacing embeddings when an analysis changes at an existing item path.
- Recreate Character during a manual rebuild while keeping ordinary additions and
  deletions incremental.

## 2.10.6.dev5

- Return the frontend's empty-list sentinel after a synchronous single-track playlist
  addition so it no longer displays a false background-task notification.

## 2.10.6.dev4

- Complete the return-type updates for synchronous single-track playlist additions.

## 2.10.6.dev3

- Publish the one-second global metadata pacing and synchronous single-track playlist
  additions with corrected container validation.

## 2.10.6.dev2

- Reduce the global metadata update interval from three seconds to one second.
- Add a single track to a playlist synchronously; keep bulk additions as managed
  background tasks.

## 2.10.6.dev1

- Integrate the official Music Assistant 2.10.6 stable release and retain its
  playback, provider, security and task-queue fixes.
- Reapply and validate the personal local-edition matching, precomputed audio
  analysis, Similar Tracks, Sonos artwork and metadata pacing behaviour.
- Update the personal container base to `ghcr.io/music-assistant/server:2.10.6`.
  Existing settings and analysis sidecars remain compatible; no library
  reanalysis is required.

## 2.10.5.dev6

- Reduce the global metadata update interval from 30 to 3 seconds, while keeping
  each provider's independent rate limit unchanged, including LRCLIB.
- Include the metadata controller in the personal image overlay and validate its
  installed throttle and metadata regression tests before publication.

## 2.10.5.dev5

- Merge Similar Tracks from all available supporting providers, including Last.fm
  and Sonic Similarity, instead of returning the first nonempty provider response.
  Fetch concurrently and interleave rankings within the requested total limit;
  remove seed/duplicate tracks using existing strict track identity comparisons.
  Keep healthy providers' results when another provider fails, and retain the
  existing optional lookup fallback only when the merged list is empty.
- Apply the same combined suggestions to radio/dynamic continuation and autoplay
  in Similar/Auto modes through their shared track-similarity API; retain the
  separate Library/Playlist autoplay modes and recent/queued-track filters.
- Fix the 20 existing test typing errors with explicit optional-value assertions,
  correctly typed mocks, real Mutagen tag containers and UniqueList artist fixtures.
- Restore the global mypy pre-commit gate for future image publications. These
  test-only corrections do not change the runtime code tagged as 2.10.5.dev4.

## 2.10.5.dev4

- Maintain the personal fork on `main`; identify published versions with Git tags
  and explicit container/add-on versions instead of creating a branch per release.
- Package the shared analysis models, lazy provider exports and Smart Fades helpers
  in the HA image, including the offline CUDA changes from dev3. HA defaults remain CPU.
- Validate standalone imports against the installed image, and run Smart Fades and
  offline-import regression tests before publishing.

## 2.10.5.dev3

- Keep provider exports lazy and share Smart Fades band definitions in the analysis
  model, so the portable PC worker does not import streaming/server controllers.
- Add gzip JSON `.lda` sidecars for precomputed local FLAC audio analysis, with independent provider versions and a tag-independent PCM fingerprint.
- Import valid sidecar results into SQLite during background scans before starting analysis; calculate only missing providers on the server.
- Add an enabled-by-default setting to disable local background fallback and import precomputed results only.
- Add a persistent PC worker used by FlacConverter's `analyze-audio` command, with one decode per FLAC, incremental provider updates, and atomic sidecar publication.
- Keep playback based on SQLite, without reading sidecars during playback or modifying FLAC tags.
- Include the new modules in the personal image and validate sidecar import and offline computation before publishing ARM64 builds.
- Validate a four-track Samba pilot with all three providers, successful reuse, and unchanged FLAC SHA-256 hashes.
- Verify all 12 current-version provider results in a consistent snapshot of the deployed Home Assistant database, including the four imported Sonic results and CLAP embeddings.
- Enable offline CUDA inference for Sonic and Smart Fades, move S-KEY inputs and Sonic prompt embeddings with their models, and retain CPU-only quantization on the Home Assistant path.
- Validate all four pilot tracks with CUDA models on an RTX 2080 Ti, preserving FLAC hashes and leaving the NAS sidecars unchanged; FFmpeg loudness and non-model preparation remain CPU operations.
- Validate a 100-track CUDA/Samba batch: 300 provider results, zero errors, unchanged FLAC hashes, and 285 results imported into HA while preserving 15 current results; document throughput and provisional three-PC estimates.

## 2.10.5.dev2

- Run background audio-analysis scans until all current candidates are exhausted, retaining per-track timeouts and protection against overlapping scheduled scans.

## 2.10.5.dev1

- Rebase the personal changes onto official Music Assistant 2.10.5 and correct the background-analysis PCM decoder format.
