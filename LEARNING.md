# tangent — Learning Loop

How the system learns from user decisions. Locked 2026-12-10.

## Sources (core path only)
- **Apple Music** — search, library artists, heavy rotation, 30s previews. Optional sign-in.
- **ListenBrainz** — similar-artists by MusicBrainz ID with scores. Primary similarity engine.
- **MusicBrainz** — ID crosswalk so Apple results match ListenBrainz without duplication.
- **Deezer** — related artists (`/artist/{id}/related`). Free catalog reads; used as a third cross-check.

Spotify and Last.fm remain out of the core path.

## Similarity sources (locked)
| Source | Role | Endpoint / method | Notes |
|--------|------|-------------------|-------|
| **ListenBrainz** | Primary | Labs `/similar-artists` | Session-based co-occurrence. Open, commercially clean. |
| **Apple Music** | Fallback | `views=similar-artists` | Official. Rank-based scores. Requires MusicKit. |
| **Deezer** | Cross-check | `GET /artist/{id}/related` | Free for public catalog. Often sparse on long-tail; artists that appear in two or more lists get higher confidence. |

No other similarity APIs are called. Music Map / Gnod is not a data source.

## Music Map
Music Map is not a data source and is not part of this loop.

It appeared only as a visual reference in early architecture notes (d3-force node map). The map view was later removed from the product because it made the experience feel like Music Map. Similarity comes from the locked sources above. No Music Map API or data is queried on search or on decisions.

## Loop

1. **Seed**
   Starting point is a free-text search (artist or song) or, if the user is signed in, library artists + heavy rotation.

2. **Expand**
   For each seed, ListenBrainz returns similar artists with scores. Apple Music similar-artists is the fallback (scored by rank). Deezer related is queried as a cross-check. Results are resolved through MusicBrainz so the same artist is not duplicated.

3. **Decision**
   On the deck the user can:
   - Save / yes → strong positive
   - Skip / no → weak negative
   - Preview → mild interest

4. **Update the personal graph**
   The decision is stored on-device (IndexedDB). A saved artist becomes a new seed. Its ListenBrainz neighbors are pulled and scored higher if they also sit near other saved artists. Skipped artists lower the weight of their immediate neighbors for the next round.

5. **Re-rank the next cards**
   The next deck is built from the updated seeds. Artists that appear in multiple positive neighborhoods rise. Artists that only appear near skipped items fall. One save is enough to start the loop.

## Cross-checking on every decision
Each save or skip triggers a fresh query against the locked sources:
- ListenBrainz similar-artists for the newly saved artist
- Apple Music similar-artists (when available) for the same artist
- Deezer related artists for the same artist
- Overlap between any two or more lists is treated as higher confidence
- Any artist that now appears in two or more of the user’s positive neighborhoods is surfaced sooner

No external recommendation engine is added. Learning is weighted expansion of the user’s own positive seeds, re-checked against ListenBrainz, Apple Music, and Deezer on each decision.

## Cold-start behavior
- Zero decisions → pure search or library seeds
- One save → that artist’s similar list becomes the next deck
- Several saves → deck prefers artists that sit near multiple saved artists
- Skips prune the local neighborhood so the same dead-ends do not keep appearing

This matches the handoff: Apple Music + ListenBrainz + Deezer, friends-only scope, commercially clean, and users get out what they put in.
