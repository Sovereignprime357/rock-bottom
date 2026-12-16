# Canon and integration reconciliation

The operator has approved the radio's creative framework. This document compares that framework with the repository at **`200648be3d922b14f0c22f974986e20cf5a5c70e`** and gives the broader-context thread specific integration questions. It is not a request to approve the same creative work again.

## What counts as what

| Content type | Example | Treatment |
|---|---|---|
| Existing game lore or behaviour | Tony wears three coats; the office radio gates campaign interactions. | Cite the relevant VIBE/SPEC/source entry. A current mechanic needs source verification, not only a remembered document. |
| Approved radio fiction | Velvet Lunch rehearses above a sandwich shop; Low Water carries Len's show. | Use as writing continuity. Do not infer a mapped venue, transaction, spawn or playable character. |
| Lyric or caller's claim | A shoe gets married; Jo has a spare walking stair. | It is what the character says. It does not automatically establish a universal world rule. |
| Proposed integration | Freestyle Friday follows the in-game week. | Specify and review the behaviour before runtime work. |

## Supported references in the existing game

| Reference | Evidence inspected | What it supports, and its limit |
|---|---|---|
| Tony's three coats | [VIBE: Named NPCs](../../VIBE.md#named-npcs--canonical-identity); `tonyDialogue()` in [neighborhood_a.js](../../src/dialogue/neighborhood_a.js) | The coats and Tony's ordinary conviction fit existing lore. The song's independent walking shoe is a lyric event, not an implemented footwear mechanic. |
| Pete eating a hot pocket behind glass | VIBE's Pete row; `peteDialogue()` in [neighborhood_a.js](../../src/dialogue/neighborhood_a.js) | The meal and glass are existing details. The song's weather inside the food is a creative event. |
| Eleven-minute weighing | VIBE's Pete row and the copper-sale toast in [neighborhood_a.js](../../src/dialogue/neighborhood_a.js) | The comic duration is an established line. It is not evidence of an eleven-minute real-time transaction delay. |
| Pigeon, one foot and bread for secrets | VIBE's Pigeon King row; `pigeonDialogue()` in [neighborhood_b.js](../../src/dialogue/neighborhood_b.js) | A park pigeon with authority and a bread transaction fits the lore. Ownership of the narrator's shoes is not a verified gameplay system. |
| Copper singing in B-flat | [VIBE: What TO do](../../VIBE.md#what-to-do-hard-yes); pigeon secret in [neighborhood_b.js](../../src/dialogue/neighborhood_b.js) | The repeated musical claim is established lore. The song title alone does not determine the artist assignment or verify a gameplay clue. |
| Copper Choir office hours | [concessions.js](../../src/systems/concessions.js) and [SPEC: smoke concessions](../../SPEC.md#v20-landing-3--smoke-concessions-2026-07-16) | A real existing conditional schedule is tied to the choir holding B-flat. It must not be casually rewritten by a song or show. The Unclaimed Choir is not automatically that choir. |
| Approximately Tuesday | [README premise](../../README.md#what-it-is) | The opening phrase matches the game's established narration. It does not define day one's weekday for a calendar feature. |

These checks confirm useful continuity. They do not establish a complete lore audit of every lyric line. If a song is intended to teach a useful gameplay fact, create a specific clue entry with the exact claim, source location and checked revision. Keep most songs independent of that burden.

## Integration questions for the broader-context thread

### 1. Recorded audio and the existing sound specification

[VIBE's Sound aesthetic](../../VIBE.md#sound-aesthetic) says all sound is synthesized with no samples. [SPEC's Outputs](../../SPEC.md#outputs) also specifies synthesized chiptune sound. The approved radio direction calls for recorded songs and speech. A future runtime packet must explicitly amend that boundary and say how recorded broadcasts coexist with existing synthesized effects.

This documentation leaves the runtime contract intact. It does not treat model-generated audio as an exception already present in the source. No audio files or player code have been added.

### 2. The office radio already does something

[campaigns.js](../../src/systems/campaigns.js) uses the office's `radio` upgrade for work orders and hostile summons. `acceptKingdomSummons()` checks stage and radio ownership before advancing the campaign. Station selection should not accidentally grant the upgrade, answer a summons, skip a gate or replace these interactions.

Decide where music playback lives and how important dialogue interrupts or resumes it. The show roster does not decide whether the player owns a receiver or how they first access it.

### 3. One audio authority

[audio_save.js](../../src/core/audio_save.js) defines the existing `audio` object and its `ready`/`muted` gate. [AGENTS.md](../../AGENTS.md) requires audio initialization on first user interaction. A recorded-audio implementation needs shared mute, initialization and volume handling, with gameplay effects audible during broadcasts. No parallel global mute/init system should be inferred from this content catalogue.

Also specify captions/transcripts, speech intelligibility, transitions, interrupted-show behaviour, browser loading and file-size budgets. These are required design topics, not controls implemented by this documentation.

### 4. Freestyle Friday and longer shows

[update.js](../../src/core/update.js) increments `state.dayTime` and `state.day`; [start.js](../../src/core/start.js) initializes day 1. A repository search found no `friday`, `weekday`, `dayofweek` or `day_of_week` logic in `src/`. This catalogue has not established a seven-day cycle, its starting weekday, time-zone meaning or pause/load behaviour.

Freestyle Friday remains a programme concept until those choices are specified. A song saying “approximately tuesday” is not a calendar implementation. Long shows also need an explicit decision about selection, restart/resume, repeats and interruptions; avoid forcing the player to hear the beginning every time they move between areas.

### 5. Broadcast characters and map entities

Artist bios, Len and Jo can exist only on the radio. A rehearsal room above a sandwich shop is biographical texture; it does not add a visitable building. If someone becomes an interactive world NPC, follow VIBE's canonical identity table and `npc-registry-gate` rather than bypassing them with a radio card.

The Unclaimed Choir's gospel identity does not make it part of Copper Choir Yard or Bishop Wire's congregation. That relationship is open unless the broader-context thread explicitly establishes it. Keep other proposed affiliations similarly visible.

### 6. Tone and speech energy

VIBE rejects broad GTA-style social satire. The operator's GTA reference is useful for the broadcast format: a varied dial, artists, hosts and call-ins. Keep ROCK BOTTOM's actual jokes about this neighbourhood and its people.

Ordinary conviction supports expressive human speech. The operator rejected the monotone, whispered/lullaby result. Preserve Len's alertness and Jo's changing response without an announcer explaining the joke. Australian casting interest is a performance option, not a reason to add an accent caricature or rewrite the setting.

## Known gaps to import from the other thread

- Actual Suno song IDs, models, durations, input records and private playback locations for both takes of each existing song.
- Original complete `copper sings in b flat` packet and any other existing unproduced lyrics. Do not reconstruct them from titles.
- Any already approved game locations, performer relationships or station names not visible here.
- Future release-recording evidence and the intended asset-distribution plan. Free audition preferences alone do not resolve it.

## Reconciliation outcome for this branch

No gameplay or audio runtime was changed. The supported local references fit the existing source. The synthetic-only sound rule and the existing office-radio functions are explicit integration boundaries. New radio identities remain approved creative content with broader canon relationships available for review.
