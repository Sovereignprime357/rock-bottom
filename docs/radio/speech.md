# Shows, hosts and speech auditions

## Low Water Radio / One Thing at a Time

The show solves one practical problem at a time, even when the problem is an extra stair walking around the caller's house. Len wants a useful next action. The caller wants something ordinary done. Their priorities carry the comedy.

| Character | Role and performance | Current state |
|---|---|---|
| **Len** (`len`) | Alert midrange host. Practical, engaged, warm but firm. Brisk enough to keep a call moving; no sleepy announcer or smug retort. | Character established; final voice uncast. |
| **Jo** (`jo`) | Practical lower-alto caller. Slightly quicker sentences. Irritated about holding the washing, incredulous at the suggestion, then observing what happens. | Character established for this call; final voice uncast. |
| Jo's husband | A person Jo describes. He puts socks on the stair. | No spoken turns and no voice to generate. |

The desired revision is **more rasp and character while keeping the speech clear**. Australian voices are welcome. The operator disliked the current British sound; this does not establish the nationality of either character or require every station to use the same accent.

## The complete pilot and what was tested

[The spare stair](scripts/the-spare-stair.md) has **314 spoken words in 33 turns**: 17 Len and 16 Jo. Words are counted by whitespace after excluding IDs, speaker labels and editorial prose. The full clean dialogue is 1,690 characters summed across turns, excluding inter-turn separators.

The ElevenLabs test covered only **SS-015 through SS-020**, 57 spoken words and 281 clean characters summed across the six turns. With the proposed tags, the prompt total was 317 characters. It tested voices and delivery in the middle of the scene. The operator heard the separate clips, said they sounded good and clean, and later laughed when the walking-stair premise was explained.

That clarification resolved the initial concern about context. The test excerpt does not require its own opening explanation, setup or punchline. The full story remains approved. The previous suggestion to make that rewrite mandatory was withdrawn.

Earlier Suno Speech attempts were rejected by the operator: incomplete scripts, long pauses, low energy, monotone or whisper-like delivery, and an unwanted lullaby-like bed. Adding a paid plan alone has not been demonstrated to fix those issues. The Six-turn ElevenLabs test is the useful speech evidence so far. No complete, accepted ElevenLabs skit is claimed.

## Tested cast — reference, not final casting

These IDs and labels are preserved from the previous tool results. They were not freshly queried during this documentation task. Availability, rates and model compatibility must be checked before reuse.

| Character | Tested library voice | Real voice ID | Recorded distinction |
|---|---|---|---|
| Len | Daniel — Warm and Engaging | `hQliHpmmIbGvY0pPEeaO` | Catalogue described a British male voice. |
| Jo | Matilda — Knowledgable, Professional | `XrExE9yKIg1WjnnlVkGX` | Catalogue described an American female alto; the operator's overall impression was British-sounding. |

Speech model returned in the record: **`eleven_v4`**. The assembly operation reported **`eleven_sandbox`**. Numeric voice settings are not retained in the available handoff and are not invented. A model name records what was returned, not a claim about current defaults.

The assistant did not listen to the recordings. Numerical inspection was used for assembly. The operator's praise of the individually played source clips does not establish acceptance of the assembled timing.

## Catalogue candidates for a future audition

The prior read-only search returned these candidates. Descriptions are catalogue information; none has been auditioned or selected for this scene. No cost estimate or generation is implied.

| Possible role | Candidate | Voice ID | Fit to test |
|---|---|---|---|
| Len, rougher texture | Maurice — Deep Australian Bloke | `NuKmd2SdjmAFaiRGFW7W` | Deep, slightly gruff, warm and relaxed; potentially deeper than the original midrange brief. Check energy. |
| Len, conversational character | Lachlan — Warm Australian Narrator | `ueUlgK9eWikst4Ql2op1` | Expressive, conversational, subtle humour; rasp and exact pitch unverified. Avoid narrator cadence. |
| Jo | Lily — Australian Female in her 40's | `0QT4OrDTvpDlUPmFsUWN` | Described as clear and sassy but pleasant; lower-alto range and rasp unverified. |
| Jo | Gemma | `jQQiXyFE3PBHLF8znAIb` | Grounded Sydney conversational description with gentle breathiness. Breathiness is not rasp; check clarity and energy. |

A previous strict accent/gender search returned mismatches. Searching the English-language library for `Australian` and reading each actual label/description gave more useful candidates. Recheck the available tool's current search schema rather than assuming a filter worked.

## Preserved production copies

Only each prompt's content goes to speech generation with the relevant voice selected separately. The intentions below are editorial guidance, not spoken text. Tags were in the previous test; verify support before using them with another model.

### SS-015 — Len

Intention: Accept the objection briskly and ask a useful question.

```text
fair enough. [curious] what's the basket sitting on?
```

### SS-016 — Jo

Intention: Answer promptly, then let the callback carry mild impatience.

```text
my hip. it's been on my hip since you said one thing at a time.
```

### SS-017 — Len

Intention: An ordinary practical instruction. He has an idea, not a revelation.

```text
put it on the extra stair.
```

### SS-018 — Jo

Intention: Restrained disbelief. Do not shout or punch the profanity as the joke.

```text
[surprised] you want me to give it the whole fucking washing?
```

### SS-019 — Len

Intention: Sincere and slightly firm in one natural breath. Avoid patronising stress on “something” or a pointed final “jo.”

```text
i want you to put something down, jo.
```

### SS-020 — Jo

Intention: Accept the suggestion, then report the activity. “he's watching” is an ordinary update, not a horror whisper.

```text
right. [short pause] it's on. husband's taken his socks off it. he's watching.
```

## Historical production result

| Turn | Tagged characters | Provider generation ID | Returned duration |
|---|---:|---|---:|
| SS-015 | 52 | `ks5lhXmWHZZOzfEswE6G` | 3.04 s |
| SS-016 | 63 | `Ad9AF2X0veSyEZmDhGR4` | 4.40 s |
| SS-017 | 26 | `7eaSFA1sM1RPhsOPhhO9` | 1.68 s |
| SS-018 | 61 | `4V3lKsKJkM58ygqzmHmt` | 3.04 s |
| SS-019 | 37 | `WNGmQW6JMpctEHwxWTiC` | 2.16 s |
| SS-020 | 78 | `EnCBD1X4Sl0H9rkha9Z6` | 5.20 s |

One take was produced per turn. The assembled WAV is generation **`tHxsbKiw3tkY7T2mOzjv`**, duration **19.865102040816325 s**. The inspection text result is **`gAyRerxulsG9HAa1QxDR`**. The [ledger](production-ledger.json) stores these links by durable ID; signed playback URLs and authentication-bearing workspace links are intentionally not public project data.

The requested join gaps were **0.20 → 0.15 → 0.20 → 0.15 → 0.35 seconds**. Preserve the complete “he's watching.” and its natural tail. Do not append the full skit's final socks line to the excerpt.

The historical completed operation cost **337 credits**: speech 317, inspection 12, assembly 8. This is not a current account balance or a quote for future work. No further production occurred to write this document.

## A workflow lesson from that assembly

The inspection result completed, but its text was not exposed by the status/listing tools in a form the assistant could read. The workflow passed the existing inspection output directly into the assembly operation instead of rerunning inspection. The assembly consumed its metrics file. That solved the test's dependency without another generation, but did not create a human listening check.

For the next plan, verify how inspection results become reviewable and include every billed inspection/assembly operation in the estimate. Do not assume a completed node exposes its report inline or that assembly is free. Use only the current connector's supported operations.

## Longer shows

Keep the scene's cause and effect legible. Introduce the ordinary need, complicate it through a specific impossible condition and let the characters' decisions change the situation. A host can be alert, irritated, amused or surprised while still treating the caller seriously. Deadpan does not mean every voice must whisper or flatten every sentence.

Once casting works, produce and review the complete pilot using an agreed budget and a documented assembly plan. Longer talk shows, artist interviews, adverts and freestyles can grow from that foundation. Their titles, cast, lengths and delivery methods are future writing/production decisions; no extra audio is authorized by this direction.
