# Songtrainer: purpose and direction

## Discussion status

Discovery in progress. This document distinguishes the user's stated needs
from working hypotheses and possible features. The immediate focus is the
online workflow; offline functionality is explicitly deferred.

## Confirmed needs and use

- Songtrainer has been used extensively by its creator.
- The main clunkiness is repertoire and file administration, especially when
  bringing in a new band's repertoire and keeping it current.
- The goal is to decide what the app should help achieve, then choose what to
  simplify or build.
- The discussion should consider musicians' real practice behaviour, motivation,
  musical learning, and coherent product logic.
- Current practice includes guitar, guitar with singing, bass, and bass with
  singing. Drum practice is a future use case.
- The user has about 250 songs in their head, sometimes with different versions
  of the same song.
- The app's main value is having everything together and maintaining an overview.
  The user can decide their musical practice goals without the tool.
- User-defined skills work well. Practice counters, skill stars, and progress
  displays are actively used and should be preserved.
- The main friction is adding repertoires and files, administering multiple
  repertoires, and keeping material up to date with the newest versions.
- The user wants reliable notes stored centrally in one tool.
- Live use as a source of notes is a desired next use case, not an established
  workflow yet.
- Different arrangements can simply be separate song records. Some share only
  their lyrics; this affects roughly ten cases and does not warrant a complex
  shared-song/version model.
- For a new band, the user imported MP3s into a DAW to play along, see the
  repertoire, record parts, and listen back. This was the fastest learning
  workflow; Songtrainer fell behind because organising its file intake required
  additional work.
- Rehearsal and live use must be quick, with access to lyrics, sheet music,
  or just personal notes as appropriate.
- Personal notes are compact musical memory cues, including key, key changes,
  tuning, and structure. Example: "2rsolo" means a solo follows the second chorus.
- For the most important bands, the aim is to play without sheet music or lyrics;
  short cues can support that rather than requiring full charts on screen.
- Each band/repertoire currently has four material folders: `mp3`,
  `mp3 originale`, `textfsheets`, and `leadsheets`.
- Most recordings in `mp3` are transposed versions of the original recordings.
  The originals are stored separately in `mp3 originale`.
- The existing import/sync script reportedly does not work. This is a user
  report; the failure has not yet been reproduced or diagnosed.
- Manual initiation of updates from inside the app is acceptable. Background
  automatic synchronisation is not a stated requirement.
- The preferred workflow is clear instructions for folder structure, followed
  by one-click import/update and an overview inside the app.
- Songtrainer runs on the user's private internet-accessible Linux server.
- Rehearsal/live access will involve several devices.
- The user explicitly wants to download a snapshot of the current state and use
  it offline eventually, but has decided to defer all offline functionality
  until the core online workflow works reliably.
- The user selected offline personal-cue editing with changes brought back online,
  rather than the broader option of offline practice/skill tracking, during
  exploration of that future scope. This is not a current implementation task.
- The user also requested "editting the repertoire generator" and says the
  existing generator works well. The precise editing operations and whether PDF
  generation itself must work offline still need clarification.
- The colourful imagery and cheerful colours feel unprofessional and toy-like
  to the user. A more serious, professional visual identity is a confirmed goal.

## Existing context

The [README](../README.md) describes repertoire management, song-level skills,
practice counts and targets, priorities, notes, audio, charts, and progress
tracking. The current interface also contains focus and performance modes.

The existing [challenge proposal](challenges.md) explores streaks, time goals,
mastery goals, and other motivational features. It is an input to this
discussion, not an agreed direction.

## Emerging product direction

Working description: a trustworthy central repertoire and musical-reference
tool, retaining useful practice tracking and extending toward live use.
Downloadable offline snapshots are a possible later phase, not current scope.

The immediate problem is repertoire administration and material reliability,
not choosing practice goals or adding motivation mechanics.

The DAW already serves a valuable learning role. The emerging direction is to
complement that workflow, not build a replacement DAW.

## Visual direction: a musician's working tool

### Confirmed goal

The interface should feel serious and professional, not like a toy. This is a
separate issue from import reliability: both workflow friction and visual tone
contribute to the current sense of clunkiness.

The useful practice counters, skill stars, and progress displays should remain.
Rejecting playful styling does not mean rejecting useful progress feedback.

### Proposed design principles, not yet a chosen design

- Use neutral surfaces and a restrained accent palette instead of decorative
  multicolour gradients and competing bright colours.
- Reduce decorative imagery and playful emoji; prefer consistent, understated
  icons with clear labels where needed.
- Reserve stronger colour for meaningful states such as selection, missing
  material, warnings, and progress. Do not rely on colour alone.
- Give song titles, personal cues, key, and tuning a clear typographic hierarchy.
- Use consistent spacing, alignment, and quiet borders rather than excessive
  decoration to organise information.
- Keep reference material legible and controls easy to identify in rehearsal
  and performance contexts.

Professional does not automatically mean dark mode, monochrome, smaller text,
or removing every star. Light/dark preference, exact palette, imagery, and
information density have not been chosen.

This is a design brief only; no application styling has been changed.

## Working hypotheses, not conclusions

- Reducing administration and uncertainty about material could be more valuable
  than adding challenges or more tracking.
- Batch intake into a selected repertoire, followed by a clear review of additions
  and updates, may remove much of the friction. The four source-folder roles are
  known; filenames, storage location, and app access to those folders remain open.
- Importing or updating files must not silently overwrite personal cues or
  practice progress. Exact update and matching rules are still open.
- Live reference use may need a simpler presentation than repertoire editing.
  Fast access to cues, lyrics, and sheet music is confirmed; device, offline
  access, and navigation requirements remain unknown.
- Compact personal cues should be treated as useful reference material in their
  own right, not merely secondary comments attached to a full chart.

## Proposed priorities, awaiting agreement

1. Establish and document a simple per-band folder convention, and make the
   existing import/update workflow reliable and easy to initiate.
2. Provide quick online rehearsal/live access to personal cues, lyrics, or sheet music.
3. Retain the practice tracking and repertoire generator that already work.

A restrained, professional visual identity is an additional confirmed goal
across these workflows. Its implementation order has not yet been agreed.

Offline downloads, offline editing, and reconciliation are explicitly deferred
until the online workflow works reliably.

New challenges, streaks, and rewards are not proposed as the next work.
This is a product direction, not yet an implementation specification.

## Proposed first workflow

Working goal: "I maintain one clearly structured folder per band; Songtrainer
shows what it contains and lets me import/update it with one click."

- Retain the existing four folder roles rather than require an unnecessary
  reorganisation.
- Treat the transposed/practice recording and original recording as distinct
  media roles belonging to a song, not automatically as two song records.
  This does not change the decision to use separate song records for genuinely
  different arrangements.
- Consider matching companion files by a consistent song filename stem.
  Exact naming rules and ambiguous-match handling must be agreed before coding.
- Provide an in-app repertoire administration overview showing available
  material, missing material, and unresolved matches.
- Allow the user to initiate import/update from that overview.
- Show an explicit result, including anything that could not be imported or
  matched. Do not silently guess when a match is ambiguous.

These are proposed requirements, not verified capabilities of the existing sync.

### Candidate acceptance criteria

- A new band can be imported from the documented structure without manually
  creating every song and attaching each file.
- Repeating an unchanged import creates no duplicate songs.
- Practice and original recordings are not accidentally interchanged.
- Updating material preserves personal cues, skill states, and practice history.
- Unmatched files, ambiguities, missing files, and import errors are visible.
- A file disappearing from the source does not silently delete a song or its data.

Handling changed, renamed, and removed files still needs explicit rules.

## Deferred: offline snapshots

### Future interest, not current scope

The user wants a downloadable current snapshot usable offline on different
devices eventually, but explicitly chose to postpone offline functionality
until everything else works well. Do not include offline infrastructure in the
initial implementation or make it a prerequisite for fixing online intake.

Retain these discovery notes for a later discussion, without treating them as
an agreed offline specification:

- Distinguish updating the central library from downloading a snapshot.
- A snapshot should be self-contained for its stated scope, dated, and explicit
  about missing or failed downloads.
- Personal cues, lyrics, and sheet music were suggested as initial content;
  optional audio was proposed but not agreed.
- The user expressed interest in offline cue editing and later return of changes
  online, not the broader offline practice/skill tracking option.
- Durable local edits and multi-device conflicts would need explicit handling.
- The user mentioned editing the repertoire generator; precise operations were
  not clarified before deferring offline work.
- The existing setlist PDF generator requests a server endpoint, so it would not
  automatically work offline.
- Packaging and all offline acceptance criteria must be revisited later.

## Hosted intake constraint

The hosted Linux app cannot directly scan a client device's local folders.
If source material is stored on a laptop, intake needs a browser folder/file
upload or a separate transfer mechanism. The actual source location is not yet
confirmed. Do not prescribe a server folder path as though it were a folder
on the user's device.

## Questions for the next discussion

1. Where do the source band folders live?
2. Do companion files already use matching song names? How are multiple files
   for the same song named?
3. What should happen when a later batch contains corrected files, renamed files,
   or missing files?
4. Which device types and navigation style would make online live use convenient?

## Decisions

- Keep this document as the evolving summary of the discussion.
- Do not change application behaviour during this discovery stage.
- Preserve the useful skill definitions, counters, stars, and progress displays.
- Ground priorities in repertoire administration, central reference material,
  and the intended move toward live use.
- Represent substantially different arrangements as separate songs; do not
  introduce a shared-song/version hierarchy for these occasional cases.
- Aim for a documented folder structure and user-triggered import/update with
  an in-app overview; automatic background sync is not necessary for this goal.
- Defer all offline functionality until the core online workflow works reliably.
  Offline snapshots and editing remain future interests, not current scope.
- Preserve the existing repertoire generator, which the user says works well.
- Move away from toy-like, brightly playful presentation toward a serious,
  professional visual identity, without removing useful tracking features.

## Considered but not pursued

- A song/version/repertoire-entry hierarchy was suggested during discovery.
  The user's examples do not justify that complexity; duplicate song records
  are an acceptable and preferred solution for different arrangements.

## Still open

- Source-folder location and transfer to the hosted Linux app.
- Exact folder and filename convention.
- File matching, replacement, and preservation rules during updates.
- Root cause of the reported sync failure and which existing parts can be reused.
- Live-use requirements and reliability expectations.
- Visual reference, light/dark preference, palette, and information density.
- Specific changes to simplify, remove, or add.
- Smallest worthwhile next experiment and how to judge its success.
