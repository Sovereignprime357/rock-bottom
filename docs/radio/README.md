# ROCK BOTTOM RADIO — the working bible

**Version:** 0.1 · **Recorded:** 2026-12-16 · **Status:** creative framework approved; content preparation, not a shipped radio player.

ROCK BOTTOM's stations should sound like places people already listen to. The music has hooks, grooves and identifiable performers. The conversations follow a situation a listener can understand. Impossible things happen; the people still want the washing downstairs, their money back or their lunch.

The first wave is **3 stations → 9 artists → 30 song slots**. Six slots have existing Free audition references, including one tentative selection. Twenty-four remain open in this catalogue. An open slot may use an existing lyric packet from the other thread; it does not automatically require a newly written song.

## The station map

| Station | Music families | Artists and first-wave slots | Broadcast identity |
|---|---|---|---|
| **Low Water Radio** | Soul/lounge-funk, rap, dub/reggae-pop | Velvet Lunch **4** · Curbside Static **3** · Damp Circuit **3** | Bass, groove and people explaining unreasonable business with ordinary confidence. Len hosts **One Thing at a Time**. |
| **Loose Wire FM** | Garage-punk, garage rock, sweaty funk | Spare Teeth **4** · Municipal Leisure **3** · The Breakroom Five **3** | Hot rooms, live drums, guitars and people who have already waited long enough. Principal host uncast. |
| **Last Stop Radio** | Dirty country, bluegrass, junk gospel | The Passenger Seat **4** · Porch Warranty **3** · The Unclaimed Choir **3** | Roadside romance, family grievances, misplaced faith and sincere terrible decisions. Principal host uncast. |

Each station has ten slots. Genres remain distinct inside a compatible station. A band's home station is its default placement, not a ban on occasional cross-station play.

## What to read for the next task

| Task | Source |
|---|---|
| Understand tone and game boundaries | [VIBE](../../VIBE.md), [radio contract](../../SPEC-radio-content.md), [canon reconciliation](canon-reconciliation.md) |
| Write a song for an existing act | [Artist cards](artists.md), that artist's existing [song packet](#existing-music-references), [production workflow](production.md) |
| Plan station rotation or a programme | [Station cards](stations.md), [catalogue](catalogue.json) |
| Work on Len, Jo or the speech pilot | [Speech and casting](speech.md), [complete script](scripts/the-spare-stair.md) |
| Recover an accepted recording or prepare revisions | [Production ledger](production-ledger.json), [acceptance and rights notes](production.md) |
| Continue in the broader game thread | [Handoff](handoff.md), [validation](validation.md) |

## Existing music references

| Artist | Exact packet | Working selection | What the feedback establishes |
|---|---|---|---|
| Velvet Lunch | [approximately tuesday](songs/approximately-tuesday.md) | Take 1 | Strongest enthusiastic response so far: voice, groove and chorus especially landed. |
| Spare Teeth | [three coats, no weather](songs/three-coats-no-weather.md) | Take 2 | Preferred over Take 1; a less intense response than Tuesday. |
| Damp Circuit | [the pigeon owns my shoes](songs/the-pigeon-owns-my-shoes.md) | Take 1 | Selected from the pair. |
| Velvet Lunch | [hot pocket behind the glass](songs/hot-pocket-behind-the-glass.md) | Take 2 | Selected from the pair. |
| Curbside Static | [your aunt owes my dog money](songs/your-aunt-owes-my-dog-money.md) | Take 2 | Selected from the pair. |
| The Passenger Seat | [i married the vending machine](songs/i-married-the-vending-machine.md) | Take 2, tentative | The operator said he was thinking Take 2; preserve that degree of certainty. |

These are audition references. Playback URLs, Suno generation IDs and model records are not available in this handoff and are not invented. The current recordings are not catalogued as cleared game assets. Repeating a prompt under a paid plan does not promise the same tune, vocalist or performance.

## What makes a ROCK BOTTOM song

An artist needs a point of view broad enough to write several good songs. Velvet Lunch can sing about waiting, heartbreak, embarrassment or an unreliable possession. She does not need another wet sock in every chorus. Curbside Static can be the observer, the mediator or the person who caused the problem. The Passenger Seat can make a terrible commitment without marrying a different appliance on every track.

Write the ordinary desire first. Let one strange detail make satisfying trouble. Keep the musical form enjoyable before the listener notices how unreasonable the words are. A recurring local character is available material, not a compulsory reference. Most singles should stand on their own.

The artist biography guides the writer; the provider receives the actual lyrics and a concise musical direction. Spoken performances use character intentions to guide production, not as text to be read aloud.

## What makes it a station

Songs establish the sound. Hosts, familiar callers, short identifiers, adverts and recurring shows establish the place. Speech can range from a quick link to a longer sketch once the cast and editing work. Length is earned by the scene; three minutes is not a universal ceiling or a reason to pad a short bit.

For Low Water, **One Thing at a Time** is the established pilot show. **Freestyle Friday** is a proposed artist-visit format: a real beat, a recognisable act and a ridiculous but coherent performance. Friday-to-game-calendar behaviour is still an integration decision. Loose Wire and Last Stop have programming directions in their station cards; this document does not invent finished hosts or recordings for them.

The GTA reference concerns station variety and a sense of people broadcasting. ROCK BOTTOM's humour remains local and specific, as VIBE requires.

## How the records connect

```mermaid
erDiagram
    STATION ||--o{ ROTATION_ENTRY : schedules
    ROTATION_ENTRY }o--|| SONG : references
    ARTIST ||--o{ SONG : performs
    SONG ||--o{ RECORDING : has
    STATION ||--o{ SHOW : carries
    SHOW ||--o{ SCRIPT : contains
    SCRIPT ||--o{ TURN : contains
    VOICE_CAST ||--o{ TURN : performs
    TURN ||--o{ RECORDING : has
    RECORDING ||--o{ PRODUCTION_RECORD : documents
```

The catalogue is an editorial record, not an implemented game database. Song IDs survive albums and cross-station appearances. Turn IDs survive selective dialogue revisions. Provider IDs identify outputs; they never replace the project's creative IDs.

## Expansion without losing the artists

The first wave gives established acts four songs and the others three. Build from listening decisions. A later ten-song rap lane could contain four acts with 3 + 3 + 2 + 2 songs; a fifteen-song lane could contain five acts with three each. Across the nine planning families, ten songs each would mean **90 songs**; fifteen each would mean **135**. These are scale options, not an approved generation order.

Collect accepted singles into albums when an act has a worthwhile body of work. Album order and artwork can be separate tasks; membership does not require regenerating the recording. Preserve useful winners and write into missing catalogue needs rather than chasing a quota with near-duplicates.

## Current production boundary

This package authorizes writing and documentation. Further audio needs an explicit production instruction. Current account allowances, model availability, voice rates, variation count and export costs must be checked at that time. Existing audition feedback does not verify unheard material or a future subscription's permissions.

The next useful production decision is casting a raspier, more characterful Len and Jo while preserving intelligibility. The full stair story is already here. The separate integration task will decide how recorded audio, captions, scheduling and the existing office-radio mechanics coexist.
