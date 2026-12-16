# ROCK BOTTOM RADIO — content foundation v0.1

**Status:** Creative framework approved by the operator on 2026-12-16. Documentation and catalogue only; runtime integration is not shipped. This packet records the radio direction and the existing audition history. It authorizes no new provider requests or purchases.

## Problem and outcome

The radio project has successful music auditions and a promising spoken-dialogue excerpt, but its identities, selections and production lessons are distributed across two chat threads. A persistent catalogue should let either thread write the next song or show without losing the artist's character, rewriting accepted material or confusing an audition with a release recording.

The first wave contains **three stations, nine artists and thirty song slots**. A station groups compatible genres; every artist keeps a distinct voice and musical identity. Programmes, host links, fake adverts and call-ins make the stations feel inhabited. Albums may later group existing song records without duplicating or regenerating them.

## Sources and authority

- The operator's approved radio framework and supplied lyric/script packets are the creative source for this package.
- [VIBE.md](VIBE.md) remains the game's tone authority. Read its ordinary conviction, specific absurdity, lowercase dialogue and mundane-over-magical rules alongside the approved radio material.
- [SPEC.md](SPEC.md) and current source remain the authority for gameplay facts. A lyric, artist biography or caller's story does not create a mechanic or a world NPC.
- The main branch inspected for reconciliation is `200648be3d922b14f0c22f974986e20cf5a5c70e`.
- New stations and artist biographies are approved radio fiction. Their relationship to broader lore is reviewable by the thread holding the full game context.

## First-wave allocation

| Station ID | Artist IDs and slots | Total |
|---|---|---:|
| `low_water_radio` | `velvet_lunch`: 4; `curbside_static`: 3; `damp_circuit`: 3 | 10 |
| `loose_wire_fm` | `spare_teeth`: 4; `municipal_leisure`: 3; `the_breakroom_five`: 3 | 10 |
| `last_stop_radio` | `the_passenger_seat`: 4; `porch_warranty`: 3; `the_unclaimed_choir`: 3 | 10 |

Six slots have named audition references. The Passenger Seat selection is tentative. Twenty-four slots remain unfilled in this catalogue; existing unproduced lyric packets may fill them after reconciliation. The unassigned `copper sings in b flat` packet and `somebody put soup in the ceiling fan` idea do not receive invented artist assignments.

## Deliverables

The package lives under `docs/radio/`:

- An entry point and station-to-artist map.
- Station and artist cards with biographies, sound, lyrical range and programming direction.
- A JSON catalogue with stable IDs, thirty slots, six song records, provenance status and open decisions.
- Exact supplied song packets, preserving lyric wording and the counted style fields where provided.
- The complete `the spare stair` script with stable turn IDs, plus the separate six-turn audition record.
- Speech casting, production workflow, acceptance criteria and a rights/provenance ledger.
- Canon reconciliation and an explicit handoff for the broader-context thread.
- A validation report stating checks actually run, including any pre-existing repository failures.

Existing root documents receive small discovery/status links and append-only session/decision records. The runtime, frozen v19 reference and media assets are outside this change.

## Catalogue invariants

1. IDs use `snake_case`, matching the repository's ID convention. Titles retain their supplied lowercase wording.
2. Three station allocations sum to ten each. Nine artist allocations sum to thirty. Every slot references an existing artist and station; every filled slot references exactly one existing song.
3. A song has one identity regardless of station rotation or album appearances. Provider takes and subsequent recordings are separate production records.
4. Creative preference, script approval, technical listening, assembly acceptance and commercial clearance are separate states. No single `approved` flag stands in for all five.
5. Missing provider IDs, model names, durations, voice settings, evidence or playback locations remain `null` or explicitly unknown. Historical balances are not current account state.
6. Free auditions remain reference assets. The catalogue does not mark a recording cleared because a subscription is later upgraded.
7. No authentication links, tokens, cookies, personal account email, signed media URLs or audio binaries enter this public repository. Provider generation IDs may identify audition references; live private playback stays in the connected account.
8. No music/speech generation or automatic retry follows from filling a catalogue row. Each production request retains its own authorization and budget.

## Music writing and production contract

Write a catchy song with a coherent instrumental arrangement and intelligible human-sounding delivery. Give verses a tune where the lane calls for singing, and give choruses memorable repeated shapes. The singer believes the words. Instruments supply much of the grit and strangeness; effects must not obscure the lyric.

Use the successful custom title + exact lyrics + style workflow. Only the intended musical paragraph enters the style field, with a project maximum of **1,000 characters**. Recount the actual complete field. Keep administrative notes, performer biography and approval instructions outside it. The lyric-length maximum remains unverified; report a rejection rather than silently shortening text. Tempo, key and duration are requests, not measured output guarantees. Optional controls that failed previously remain outside the working recipe until separately verified.

Preserve selections: `approximately tuesday` T1; `three coats, no weather` T2; `the pigeon owns my shoes` T1; `hot pocket behind the glass` T2; `your aunt owes my dog money` T2; `i married the vending machine` T2 as a tentative working preference. The existing selections are not overwritten by later experiments.

## Spoken content contract

`One Thing at a Time` belongs to Low Water Radio. Len is an engaged practical host; Jo is the caller in `the spare stair`. Jo's husband is mentioned but does not speak. The moving stair creates an ordinary household inconvenience. The full story remains intact.

The six-turn SS-015 through SS-020 audition is a middle excerpt, not a standalone sketch. The operator liked its clarity. Initial confusion about its missing context did not require adding a setup or punchline to the excerpt; that proposed rewrite rule was withdrawn. The current tested voices are not final casting. Direction is raspier and more characterful while understandable, with Australian voices welcome and the current British sound undesired. Accent preference does not establish character nationality.

Keep a clean script and a separate provider production copy. IDs, speaker labels, biography and editorial intentions stay outside spoken prompt text. Use actual library voice IDs and model-supported controls. One take per turn, tag interpretation and pricing must be rechecked against the active tool before a new request; the completed test is evidence of that test, not a promise about every future model.

Separate technical completeness from entertainment value. Stored text does not prove spoken words. Automated timing does not prove natural exchanges. The operator's listening accepts performance and joins. Retain accepted turns for selective revisions; no automatic whole-scene regeneration.

## Runtime integration boundary

The repository currently specifies synthesized Web Audio and no samples in VIBE's Sound aesthetic and SPEC's Outputs section. Recorded music and speech therefore need an explicit integration amendment before runtime work. This documentation records the approved content direction and does not silently replace those rules.

The existing office radio in `src/systems/campaigns.js` gates work orders and hostile summons. The future station player must preserve that behavior. Audio already has `audio.ready` / `audio.muted` and first-interaction initialization in `src/core/audio_save.js`; an integration plan must use the existing audio authority rather than create a parallel mute/init system.

Freestyle Friday is a programming proposal. The current source tracks `state.day` and `state.dayTime`, but this packet establishes no weekday epoch, wall-clock scheduling, pause behavior or persistence rule. Those require a future behavioral specification. No provider API calls are introduced into the game.

Artist biographies and radio-only callers do not register new interactive NPCs. If a future task gives one a world body, transaction or threat, it must follow VIBE's NPC registry and the existing identity gate. Runtime cues, ducking, interrupt/resume policy, captions, accessibility, downloads/packaging, file size and long-show scheduling are also future integration work.

## Acceptance of this documentation change

- Verify allocation arithmetic, all references and unique IDs.
- Compare preserved lyrics and scripts with the supplied source text; record the count rule and any supplied-count discrepancy.
- Check the full script's exact ending and keep it out of the six-turn excerpt.
- Verify local Markdown links and scan new material for accidental secrets or signed media URLs.
- Inspect the diff to confirm only documentation/data files changed and append-only logs retain their previous bytes.
- Run the repository's mandated gate runner. Preserve honest baseline and final results; do not report green if a gate failed, and do not weaken gates to obtain a pass.
- Push a named branch and open a draft pull request. The broader-context thread can review lore and integration boundaries before merge. Audio quality, release clearance and runtime integration remain separate acceptance steps.

## Decision record

`OD-RADIO-CONTENT-01` records the operator's 2026-12-16 approval of the creative framework and permission to create/push this documentation. It does not ratify an audio-engine rewrite or authorize spending. See the append-only register entry in [REFACTOR-FINDINGS.md](REFACTOR-FINDINGS.md).
