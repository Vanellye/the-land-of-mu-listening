# Returning Light — Review Allocation

**Track:** `demo-returning-light`  
**Master under review:** `returning-light-demo-master.wav`  
**Master SHA-256:** `e69f1f247a17d0cbd4f8877bc9e4ddaac1ac4c77f7bd3e4bde8f8d836f45b2dc`

This allocation activates two separate human review work items. It does not pre-approve either gate.

## Work items

1. **Rights and provenance review** — [Issue #1](https://github.com/Vanellye/the-land-of-mu-listening/issues/1)  
   Status: OPEN / NOT REVIEWED  
   Outcome required: asset-by-asset rights basis, contributor/ownership evidence references, scope and restrictions, named human reviewer, dated decision.

2. **Human listening approval** — [Issue #2](https://github.com/Vanellye/the-land-of-mu-listening/issues/2)  
   Status: OPEN / PENDING  
   Outcome required: a real listening session, playback environment, checklist, timestamped notes, decision, and exact master SHA-256.

## Current known evidence

- The arrangement JSON describes eight note events and says it is a dependency-free sine-oscillator proof.
- The renderer source generates sine waves directly and writes WAV/MIDI; it is not a sampled-instrument engine.
- The mastering tool performs two-pass FFmpeg EBU R128 loudness processing only; it does not do creative EQ, saturation, stereo widening, or reverb.
- The master is 5.644146 seconds, stereo PCM S24LE at 48 kHz.
- Automated final-pass measurements: -13.77 LUFS integrated, -9.41 dBTP true peak, 0.20 LU LRA.

These technical facts do not establish authorship, legal ownership, rights clearance, artistic quality, or human approval.

## Decision controls

- Keep both gates pending until the evidence and review decisions are actually supplied.
- Rights review must cover the composition/arrangement, all contributors, any third-party materials, and artwork/metadata before distribution.
- Listening approval must identify the exact master hash. A changed master requires a new review.
- No public distribution or commercial release is authorized by opening these tasks or by a positive listening opinion alone.
- Do not place confidential contracts, personal data, passwords, API keys, or private signing material in this public repository. Store only non-confidential evidence references and decisions here; retain sensitive source evidence privately.

## Entry points

- [Open Listening Room](https://vanellye.github.io/the-land-of-mu-listening/)
- [Production rights-review procedure](https://github.com/Vanellye/the-land-of-mu/blob/main/production/RIGHTS-REVIEW.md)
- [Production listening-review procedure](https://github.com/Vanellye/the-land-of-mu/blob/main/production/LISTENING-APPROVAL.md)
- [Mastering measurement report](https://github.com/Vanellye/the-land-of-mu/blob/main/renders/wav/returning-light-demo-master.wav.mastering.json)
