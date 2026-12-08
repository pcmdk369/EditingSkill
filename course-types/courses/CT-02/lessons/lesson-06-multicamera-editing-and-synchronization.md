# CT-02 Lesson 06 — Multicamera Editing and Synchronization

- **Course:** CT-02 — Film & Cinematic Editing
- **Level:** Advanced
- **Estimated study time:** 5–7 hours, including a practical synchronization exercise
- **Prerequisites:** Lessons 01–05; basic timeline editing, audio fundamentals, frame-rate terminology and media-management practice
- **Required environment:** Any non-linear editor (NLE) that can align and edit multiple sources, or a manual multi-track timeline; a media-information utility is useful but not mandatory
- **Software policy:** The procedures below are tool-independent. Application menu names, multicamera features and supported synchronization metadata vary by product, edition and version. Record the exact application, version and operating system used in the practical submission.
- **Lesson revision:** 2.2 — drift-model and residual-analysis expansion, 2026-12-08

---

## Learning outcomes

By the end of this lesson, the learner will be able to:

1. Distinguish timecode, synchronization, clock reference, fixed offset and sync drift, using accurate technical language.
2. Inventory at least two camera sources and one external audio source, recording the metadata required to make a repeatable sync decision.
3. Select and justify a synchronization method based on the available evidence and its limitations.
4. Align at least three sources to a common event and document the chosen reference.
5. Measure synchronization at the beginning, middle and end of a recording, separating fixed offset from changing drift.
6. Diagnose common causes of sync failure without applying an unexplained global offset or destructive speed change.
7. Construct a labeled multicamera source group or equivalent synchronized multi-track timeline.
8. Select camera angles according to dramatic beats, performance, screen direction, eyelines and sound continuity.
9. Produce a short multicamera edit with an unambiguous master-audio strategy and a recoverable source structure.
10. Submit a synchronization report, editorial rationale, quality-control record and versioned project handoff.
11. Convert frame-based and audio-sample-based measurements to elapsed seconds using exact timebases, and report measurement uncertainty without overstating precision.

**Evidence standard:** A learner must provide a source inventory, sync map, start/middle/end verification, an editable synchronized structure, a review export and a written explanation of any limitations or corrections. A claim that sources are synchronized is not sufficient without evidence.

## Prerequisites and preparation

Before starting:

- Complete CT-02 Lessons 01–05, especially scene geography, coverage, continuity and pacing.
- Understand frame rate as a rate of image presentation or capture, not merely a project setting.
- Understand that audio sample rate describes the number of audio samples represented per second.
- Know how to preserve camera originals, create working copies or proxies, and save a new project version.
- Obtain footage that was recorded simultaneously or that contains clearly identifiable shared events.
- Confirm that the footage is original, licensed or otherwise authorized for the intended exercise. Do not upload confidential or identifiable footage to a cloud synchronization service without permission.

If no multicamera footage is available, use a controlled exercise: record the same visible hand clap with two devices and a separate audio recorder. This is a synchronization exercise, not a substitute for a real production's camera and audio workflow.

## Key definitions and terminology

| Term | Definition | Practical significance |
|---|---|---|
| Multicamera editing | Constructing one programme from multiple camera recordings of the same event | Provides editorial choice while requiring a stable shared timeline |
| Synchronization | Establishing the correct temporal relationship between recordings of the same event | Ensures picture and sound describe the same moment |
| Sync reference | A common event or signal used to align sources | May be a slate, clap, timecode label, waveform event or visible action |
| Timecode | A structured address that labels frames using hours, minutes, seconds and frame count | Helps locate and align media, but matching labels alone do not prove that devices captured the same instant |
| Jam sync | A process in which devices are set from a common timecode source | Reduces timecode disagreement; it must be configured and verified |
| Genlock / reference sync | A timing reference used to coordinate video capture or signal timing between devices | Relevant to certain multi-camera and broadcast systems; it is not the same thing as merely matching file timecode |
| Offset | A fixed difference between two sources at a particular point | Can often be corrected by moving one source by a known amount |
| Drift | A difference that changes over the duration of a recording | Requires diagnosis of timebase, clock or media interpretation rather than a single start offset |
| Sync point | A precise location in a source that corresponds to the same event in another source | A clap transient or a visible contact frame can be used |
| Dual-system sound | Audio recorded separately from the camera picture | Requires a reliable relationship between the recorder and camera recordings |
| Multicam source | A grouped or nested structure containing synchronized camera angles | Allows angle selection while retaining the underlying synchronized relationship |
| Master audio | The selected production or post-production audio source used as the primary sound reference | Prevents unintended doubled microphones, phase problems or changing room tone |
| Camera angle / camera label | An editorial identity assigned to a camera position or source group | Prevents ambiguous angle selection |
| Frame-rate mismatch | Different capture or interpretation rates among sources | Can create duration and sync problems if handled incorrectly |
| Variable frame rate (VFR) | Media whose frame presentation intervals vary rather than following one constant frame interval | May complicate time-based alignment and some NLE workflows |
| Sync map | A record of sources, sync references, measured offsets and corrections | Makes synchronization reviewable and recoverable |

### Important distinction: timecode is an address, not proof of a shared clock

Timecode is a frame-addressing system. Two files can display matching timecode values without necessarily having been captured at the same instant. The devices may not have been jam-synchronized, timecode may have been restarted, or unrelated clips may contain overlapping labels. Use camera identity, recording context and a second synchronization reference where possible.

Timecode and genlock solve related but different problems. Timecode labels positions in a sequence; genlock/reference timing coordinates video timing in systems designed to use it. A small production may not have genlock at all. Do not infer genlock merely because timecode matches.

## Purpose and professional relevance

A multicamera edit is only as reliable as its synchronization and source organization. A technically aligned sequence can still be editorially weak if it switches angles without purpose, changes screen direction unexpectedly or replaces a strong performance with a less effective one.

Synchronization creates a common temporal foundation. Editorial judgment then determines which camera best communicates each beat. The two tasks must be evaluated separately:

- **Technical question:** Do the camera and audio sources represent the same moment?
- **Editorial question:** Which source should the audience see or hear at this moment, and why?

In a dialogue scene, one camera may provide a stable master shot, another may cover Speaker A, and a third may cover Speaker B or a reaction. The editor should not switch simply because another angle exists. A cut should clarify information, reveal a reaction, support a performance beat, maintain geography or change point of view intentionally.

Multicamera workflows are common in interviews, live events, concerts, panel discussions, dramatic scenes and instructional productions. Each has different priorities. A live performance may prioritize continuity and musical timing; a dramatic scene may prioritize emotional reaction and performance; an interview may prioritize clean speech, natural pauses and the interviewee's eyeline.

## Theory and technical principles

### 1. Synchronization methods and their limits

| Method | How it works | Strength | Limitation / verification |
|---|---|---|---|
| Shared timecode | Aligns sources using timecode metadata | Efficient when all devices were configured correctly | Matching labels can be misleading; inspect actual events and clip identity |
| Slate or clap | Aligns a visible slate closure and its audible transient | Clear, human-readable production reference | Slate may be out of frame, obscured, clipped or recorded poorly |
| Waveform matching | Compares common recorded sound across sources | Useful when cameras and recorder capture the same event | Different microphones, noise, automatic gain or silence may prevent a reliable match |
| Visual event | Aligns a distinctive event visible in multiple cameras | Useful when audio is absent or unreliable | Rolling shutter, occlusion and frame-rate differences can make the exact frame ambiguous |
| Manual offset / in-out marks | Aligns known matching points by measured positions | Transparent and works without automatic multicam features | Requires careful measurement and independent checking |
| External synchronization reference | Uses a production timecode or reference system | Can support larger coordinated productions | Requires compatible equipment, configuration and monitoring |

No method is universally best. Choose the method supported by the actual recordings. Record why it was chosen and what could make it unreliable.

### 2. Fixed offset versus drift

A fixed offset exists when one source is consistently early or late by approximately the same amount throughout the recording. A single movement may correct it, provided the reference and source interpretation are valid.

Drift exists when the difference changes over time. If the sources align at the beginning but not at the end, a single global offset cannot correct the whole recording. Investigate:

- capture clock differences;
- incorrect or inconsistent frame-rate interpretation;
- variable-frame-rate media;
- audio sample-rate interpretation or conversion;
- timecode configuration or restart;
- recording pauses, file segmentation or dropped frames;
- an accidental speed change or retiming operation;
- an incorrect sync point or a misleading repeated waveform.

Do not assume that every end-of-recording mismatch is clock drift. A wrong camera angle, a different take, a recorder edit or an incorrect slate match can produce a similar symptom.

### 3. Measuring synchronization

Choose a recognizable event that is present in at least two sources. Record the relative offset at three or more positions:

- near the beginning;
- near the middle;
- near the end.

Use the same event definition at each check. For picture and dialogue, compare a visible mouth closure or plosive with the corresponding audio transient. For a slate, compare the first clear contact frame with the transient, taking account of the fact that the visual and audio events may not be perceived at exactly the same instant.

A simple diagnostic model is:

- **Offset at a check:** the measured timing difference between source B and the chosen reference source A.
- **Change in offset:** offset at a later check minus offset at the earlier check.
- **Residual drift:** the change that remains after any fixed starting offset has been removed.

For a frame-based comparison:

[
	ext{milliseconds per frame} = rac{1000}{	ext{frames per second}}
]

At 25 frames per second, one frame represents 40 milliseconds. At approximately 23.976 frames per second, one frame is approximately 41.7 milliseconds. These values help describe the measurement; they do not prove that a viewer will perceive a particular offset in every situation.

When comparing audio, a waveform transient may be measurable at a finer time scale than a video frame. Record the unit used. Do not mix frame counts, milliseconds and timecode labels without converting or identifying them.

### 4. Frame rate, audio sample rate and duration

Video frame rate and audio sample rate are different quantities. A video recording may use a nominal frame rate such as 24, 25, 29.97 or 30 frames per second, while audio may use a sample rate such as 48 kHz. The values must be interpreted correctly by the media pipeline.

Do not change a clip's frame-rate interpretation simply because its displayed metadata differs from the project setting. A reinterpretation may alter duration and motion. Likewise, do not resample audio as a blind synchronization fix. Determine whether the problem is metadata interpretation, a true clock difference, a fixed offset or a recording interruption.

Drop-frame timecode is a numbering convention used with certain fractional frame-rate systems; it does not drop picture frames. Non-drop-frame timecode counts labels differently. Confusing the two can create apparent timecode discrepancies. Use the actual media frame-rate/timecode metadata and the production's documented convention.

### 4.1 Exact rational frame-rate arithmetic

A frame rate should be represented as an exact rational value when the source metadata or production record provides one. Write the rate as F = N/D frames per second, where N and D are integers.

- One frame duration in seconds = D/N.
- Duration of K frames = K × D/N seconds.
- Milliseconds per frame = 1,000 × D/N.

Common examples are:

| Rate notation | Exact rate | One-frame duration | Two-frame duration |
|---|---:|---:|---:|
| 24 fps | 24/1 | 41.6667 ms | 83.3333 ms |
| 25 fps | 25/1 | 40.0000 ms | 80.0000 ms |
| 23.976 (rounded display) | 24000/1001 | 41.7083 ms | 83.4167 ms |
| 29.97 (rounded display) | 30000/1001 | 33.3667 ms | 66.7333 ms |

The decimal labels 23.976 and 29.97 are rounded display conventions. The exact rates 24000/1001 and 30000/1001 are not mathematically identical to those rounded decimals. Record the exact timebase when it is available; do not infer it solely from a rounded interface label.

For constant-frame-rate (CFR) media, convert a source frame index to elapsed time using its verified timebase and a known origin. If the media is variable-frame-rate (VFR), frame count multiplied by one nominal frame duration is not a reliable elapsed-time conversion; use verified presentation timestamps or a documented conform process.

### 4.2 Mapping video frames to audio samples

Video frames and audio samples use different time units. To compare them, convert both to seconds.

For an audio sample rate R samples per second:

- One audio sample interval = 1/R seconds.
- Elapsed audio time at sample index S = S/R seconds, relative to the verified audio origin.
- Nominal samples per video-frame interval = R × D/N.

At 48,000 samples per second:

| Video timebase | Nominal audio samples per frame interval |
|---|---:|
| 24/1 fps | 2,000 |
| 25/1 fps | 1,920 |
| 24000/1001 fps | 2,002 |
| 30000/1001 fps | 1,601.6 |

The 1,601.6 result does not mean that a file contains a fraction of a sample. It means that successive video-frame boundaries do not all land on an integer audio-sample index. A timestamp-based mapping distributes integer sample boundaries across the timeline; intervals can span 1,601 or 1,602 samples. Do not round every frame independently to 1,602 samples, because the rounding error would accumulate.

**Worked conversion:** At 24000/1001 fps, two frame intervals equal:

- 2 × 1001/24000 = 0.0834167 seconds;
- at 48 kHz, 0.0834167 × 48,000 = 4,004 audio samples.

At 25 fps, two frame intervals equal 0.080 seconds or 3,840 samples at 48 kHz. Therefore, “two frames” is not a universal duration. Convert each source using its own verified timebase before comparing event times.

A file's sample-rate label is not proof of the physical capture clock or of the conversion history. Distinguish metadata interpretation from actual resampling. A blind metadata retag, sample-rate conversion or speed change is not a synchronization diagnosis.

### 4.3 Measurement uncertainty and residual checks

A measured offset is an observation with a method-specific resolution, not an exact truth by default. Record:

- the physical event being compared and its event ID;
- the reference source and the offset sign convention;
- whether the measurement came from frame inspection, waveform/sample position, timecode, timestamps or a manual estimate;
- the timebase used for each source;
- the smallest unit the method can reliably distinguish;
- ambiguity caused by motion, occlusion, rolling shutter, microphone perspective, reflections, automatic gain or an unclear transient;
- confidence or an uncertainty range when the method supports one.

A frame-only picture comparison cannot resolve a sub-frame difference. A waveform display may expose sample-level positions, but that display resolution does not remove ambiguity caused by different microphone positions, room reflections or automatic gain. Do not claim microsecond-level synchronization merely because the audio file has a high sample rate.

Use at least three shared-event checks on each continuous recording segment. For long recordings or suspected drift, add intermediate checks and checks immediately before and after a stop, restart or file boundary. Use the same physical event definition at every checkpoint.

For four or more checkpoints, an approximate linear trend can be estimated from the first and last offsets. Compare the intermediate observations with that trend:

- small residuals within the stated measurement uncertainty may be consistent with gradual drift;
- a sudden residual step may indicate a discontinuity, source splice, restart or incorrect event match;
- irregular residuals may indicate measurement ambiguity or non-linear behavior;
- changes smaller than the method's reliable resolution should be classified as inconclusive rather than corrected.

The average ppm calculation describes the measured interval; it does not prove a device-clock defect or authorize a universal speed correction. Confirm the diagnosis with another independent event and inspect media interpretation and recording history before changing the source.

### 5. Audio strategy and channel management

Camera scratch microphones can help with waveform synchronization, but they are not automatically the correct final sound source. External production audio may provide cleaner dialogue. Establish a master-audio strategy before editing:

1. Identify the intended primary dialogue or production-audio recording.
2. Record channel names and channel assignments.
3. Confirm whether each source is mono, stereo or multichannel.
4. Listen for clipping, handling noise, radio interference, phase problems and missing channels.
5. Decide whether camera audio is retained as a reference, muted, or used for a specific purpose.
6. Avoid leaving several similar microphones active without checking for comb filtering, echo or changing room tone.
7. Preserve useful isolated tracks for later sound editing.

Do not assume that a stereo file contains two different microphones. Listen and inspect channel content before assigning roles.

### 6. Multicamera editorial logic

After synchronization, angle selection should follow the dramatic structure established in earlier lessons:

- Use a master or wide angle when the audience needs spatial orientation.
- Use a speaker angle when a line or performance detail requires emphasis.
- Use a reaction angle when the listener's response changes the meaning of the exchange.
- Preserve eyeline direction and the established axis unless a motivated transition changes the spatial model.
- Avoid cutting on every sentence or every camera movement.
- Protect pauses, overlaps, breaths and listening behavior when they carry dramatic meaning.
- Check that the selected angle actually contains the performance moment being heard.

The best multicamera edit is not necessarily the one with the most angle changes. It is the one that uses available coverage to construct a clear and meaningful experience.

## Tools, requirements and alternatives

### Required

- Original or authorized camera recordings of the same event.
- External audio where available.
- A source inventory or camera report.
- A method to compare source playback and locate a common event.
- An NLE or manual multi-track editor capable of preserving source alignment.
- A storage location with enough space for source media, project files and working copies.
- The CT-02 workbook, Section 9 — Multicamera Sync Record.

### Optional

- A slate or clap captured by all cameras.
- Jam-synchronized timecode devices.
- Genlock/reference synchronization where the production system supports it.
- A media-information utility for inspecting frame rate, duration, audio channels and timecode.
- Waveform display and audio meters.
- Proxies for performance on limited hardware.
- A checksum or verified-copy process for source-media integrity.

### Tool-independent alternatives

If the NLE has no multicamera feature, create a synchronized multi-track timeline with one camera per video track and a clearly designated audio track. Align all sources to the same reference, lock their positions, and cut visibility or use track-based edits.

If waveform synchronization is unavailable, use a slate, a visible event or measured in/out marks. If timecode is unavailable, do not invent it; document the manual sync reference and its uncertainty.

If the computer cannot play all angles in real time, create proxies or use a lower-resolution review workflow. Proxy creation must preserve the relationship to original media and must not replace the camera originals.

### Source safety

- Keep original media read-only where possible.
- Do not rename, overwrite or delete camera originals to make a sync operation easier.
- Use working copies, proxies or a separate project structure.
- Keep a record of relinking or conforming operations.
- Do not upload private or unreleased footage to an external service without authorization.
- Do not treat an automatic sync result as verified until it passes the checks below.

## Reproducible procedure

### Phase A — Prepare and inventory

1. Create a project folder with separate locations for camera originals, external audio, proxies, project files, review exports and reports.
2. Copy or ingest the authorized source media using the production's approved process.
3. Verify that copies are readable. Where the production requires it, compare checksums or use a verified-copy tool.
4. Do not alter original filenames. Assign editorial IDs in the inventory.
5. Record for every source:
   - camera or recorder ID;
   - original filename;
   - clip duration;
   - frame rate and whether it is constant or variable if known;
   - resolution and codec where available;
   - timecode start and timecode type if present;
   - audio channel count and sample rate;
   - recording start/stop notes;
   - any known camera or recorder interruptions.
6. Identify which sources overlap in actual recorded time. Do not group clips merely because their timecode labels look similar.

### Phase B — Select the sync reference

1. Review the available slate, clap, waveform or visible action.
2. Select the clearest common event shared by the relevant sources.
3. Confirm that the event belongs to the same take and recording instance.
4. Note the source time position for each angle and audio recording.
5. Record the chosen method and any limitation.
6. If two references disagree, stop and investigate before building the multicamera source.

### Phase C — Establish initial alignment

1. Create a new synchronized group, multicamera source or manual multi-track sequence.
2. Place the reference source at the agreed timeline origin.
3. Align each additional source to the selected common event.
4. Name each source clearly, for example CAM_A_WIDE, CAM_B_LEFT, CAM_C_RIGHT and AUDIO_MIX.
5. Confirm that the intended audio channels are identifiable.
6. Lock or group the aligned sources to reduce accidental movement.
7. Save a new project version before editorial cutting.

### Phase D — Verify at multiple points

1. Check a second shared event near the beginning.
2. Check another event near the midpoint.
3. Check another event near the end.
4. At each point, record the measured difference and the measurement unit.
5. Compare the differences:
   - same difference at all points: likely fixed offset;
   - steadily changing difference: possible clock or timebase drift;
   - sudden change: possible recording interruption, dropped segment, retime or incorrect event match;
   - inconsistent measurements: reference may be ambiguous or the sources may not represent the same event.
6. Repeat the check using another event if the result is uncertain.
7. Do not declare synchronization complete while a material discrepancy remains unexplained.

### Phase E — Diagnose and correct

1. Confirm the camera and recorder identities.
2. Re-check the common event and take identity.
3. Inspect the frame-rate and timecode interpretation of each source.
4. Check for variable-frame-rate media and recording interruptions.
5. Confirm audio sample-rate interpretation and channel mapping.
6. Determine whether the problem is a fixed offset, linear drift, discontinuity or incorrect source selection.
7. Select a correction appropriate to the cause:
   - fixed offset: adjust the working source alignment;
   - constant drift: use a documented timebase or conform strategy supported by the NLE and media;
   - discontinuity: segment and re-synchronize the affected sections;
   - wrong source or take: replace it with the correct recording;
   - uncertain cause: preserve the current work and escalate for technical review.
8. Never apply an unexplained speed change, pitch change or destructive overwrite.
9. Re-check the beginning, middle and end after correction.
10. Record the before/after measurements and the reason for the correction.

### Phase F — Build and edit the multicamera scene

1. Confirm that all angle labels are unique and descriptive.
2. Identify the master or wide angle and the intended master-audio source.
3. Review the entire scene once without making angle changes.
4. Mark dramatic beats, speaker changes, reactions and important overlaps.
5. Create a first angle pass that prioritizes clear story information and performance.
6. Create a second pass to refine reaction shots, pauses, movement and emphasis.
7. Check each cut for screen direction, eyeline, action continuity and sync.
8. Listen to the audio continuously while reviewing angle changes.
9. Confirm that cuts do not unintentionally change the active audio source.
10. Preserve the synchronized source structure so later angle revisions remain possible.

### Phase G — Handoff and evidence

1. Save a clearly named project version.
2. Export a review copy using a documented temporary specification.
3. Re-open or play the exported file from its delivery location.
4. Complete the sync map and QC checklist.
5. Include the project application/version, source inventory, sync method, measurements, corrections and unresolved limitations.
6. Preserve the source media and project relationship for later relinking or finishing.

## Worked example — Three cameras and one external recorder

### Production setup

A fictional three-minute dialogue scene uses:

- Camera A: wide master;
- Camera B: close-up on Speaker 1;
- Camera C: close-up on Speaker 2;
- Recorder D: external dialogue mix.

A visible slate clap is recorded by all four sources. Camera A is chosen as the initial reference. The editor aligns the clap and records the relative offset of Recorder D at three later events.

The following measurements are illustrative training data, not a claim about a real recording:

| Check | Approximate scene position | Recorder D relative to Camera A after initial alignment |
|---|---:|---:|
| Start | 00:00 | 0 frames |
| Middle | 01:30 | +1 frame |
| End | 03:00 | +2 frames |

At 25 fps, the measured change from start to end is 2 frames, or approximately 80 ms. The result suggests a small increasing timing difference, but the three measurements alone do not prove the cause. The editor must inspect media frame-rate interpretation, recorder settings, interruptions and the exact event match before deciding on correction.

The editor should not simply move Recorder D by two frames at the start. That would make the end appear better while making the start wrong. If the difference is confirmed as steady drift, a documented conform or segment-based correction may be appropriate. If the mismatch comes from an incorrect reference, the measurements must be redone.

After correction, the editor repeats all three checks and records the new results. The external dialogue mix becomes the designated master audio. Camera audio is retained only as reference unless a specific sound is needed. The first angle pass follows dramatic beats; the second pass refines reaction shots and listening moments.

### Fractional-rate cross-check — simulated calculation

Assume a source is recorded at 24000/1001 fps and the external recorder uses 48 kHz audio. Two source-frame intervals represent 83.4167 ms, which corresponds to 4,004 audio samples at 48 kHz. If another camera is recorded at 25 fps, two of its frame intervals represent 80 ms or 3,840 samples. The frame counts are both “two,” but their elapsed durations differ by approximately 3.4167 ms.

This comparison is a unit-conversion exercise, not evidence that either source is out of sync. A real offset must be measured from the same physical event relative to verified source origins. Convert each source timestamp to seconds, state the measurement method and uncertainty, and only then calculate the relative offset.

### Editorial decision example

Speaker 1 says, “I thought you had left.” Speaker 2 does not answer immediately. Camera B shows Speaker 1 waiting; Camera C shows Speaker 2 looking away before responding. The editor may hold on Speaker 2's reaction because the pause changes the meaning of the answer. A cut to Camera C should be checked for matching eyeline and for the correct audio source. A technically synchronized angle is not automatically the best dramatic choice.

## Dry run / annotated walkthrough

**Objective:** Demonstrate a repeatable synchronization test before editing a full scene.

**Inputs:**
- two camera clips covering the same 60-second action;
- one external audio recording;
- one clear slate clap near the beginning;
- a second visible/audible event near the middle;
- a final clear event near the end.

**Walkthrough:**

1. Create a source inventory and label the files A, B and AUDIO.
2. Identify the clap in all three sources.
3. Align the clap and record the initial offsets.
4. Find the middle event and compare the sources.
5. Find the end event and compare the sources.
6. Enter the measurements in a table.
7. Classify the result as fixed offset, possible drift, discontinuity or uncertain.
8. Write the next diagnostic action without making an unexplained correction.
9. Save the project and report.

**Expected output:**
- three-source synchronized structure;
- source inventory;
- start/middle/end measurement table;
- one-paragraph diagnosis;
- project version and review notes.

**Dry-run acceptance:** The learner can explain why the sync result is or is not trusted. No angle-editing speed is assessed at this stage.

**Precision extension:** If the sources use different frame rates, convert each event position to elapsed seconds before comparing it. Record the resolution of the chosen method. If the observed change is smaller than that resolution or the event is ambiguous, report “inconclusive” and identify the next independent reference check instead of inventing a correction.

## Guided practice — Two angles and external dialogue

**Brief:** Build a 60–90 second dialogue scene using two camera angles and one external dialogue recording.

### Tasks

1. Inventory all sources and identify the intended master audio.
2. Choose a sync reference and justify the choice.
3. Align the sources in an NLE or manual multi-track timeline.
4. Verify synchronization at three points.
5. Create a labeled synchronized structure.
6. Make at least six angle decisions based on speaker performance or listener reaction.
7. Preserve the established axis and eyelines.
8. Review the audio for doubling, channel swaps and unwanted camera microphone bleed.
9. Export a review copy and complete the workbook's multicamera sync record.

### Guided calculation extension — rational rates and measurement limits

Use the exact rates 24000/1001 fps and 25/1 fps with a 48 kHz audio reference.

1. Calculate the duration of two frame intervals at each video rate.
2. Convert both durations to audio-sample equivalents.
3. Explain why equal frame counts cannot be subtracted across these timebases.
4. State what additional source-origin and common-event evidence is needed before declaring a real offset.
5. Describe how you would record uncertainty if the picture event can only be located to a whole frame.

**Expected calculations:** Two frames at 24000/1001 fps are approximately 83.4167 ms or 4,004 samples at 48 kHz. Two frames at 25 fps are 80 ms or 3,840 samples. The difference between these durations does not itself prove a synchronization error; the same physical event and verified origins must be compared.

### Submission

- source inventory;
- sync map;
- start/middle/end measurements;
- editable project or documented track layout;
- 60–90 second review export;
- short explanation of three important angle decisions;
- limitations and unresolved issues.

## Independent assignment — Multicamera interview

**Brief:** Synchronize and edit a 5–10 minute interview recorded with at least two cameras and, where available, a separate audio recorder.

### Required deliverables

1. Media inventory with source identities and technical metadata.
2. Sync-method decision record.
3. Start, midpoint and end sync measurements.
4. Drift diagnosis and correction record, or a documented statement that no material drift was found.
5. Labeled multicamera source or manual synchronized timeline.
6. Master-audio and channel-mapping note.
7. A 2–3 minute edited interview excerpt.
8. QC report and project handoff note.

### Constraints

- Do not remove meaningful pauses solely to make the speaker appear more fluent.
- Do not construct a misleading answer by combining unrelated statements.
- Do not use a reaction shot in a way that falsely implies a response to a statement it did not accompany.
- Preserve the original media and maintain a recoverable edit.
- Record any synthetic, denoised or AI-assisted processing and require human review.



## Advanced module — Drift estimation, residual analysis and correction decision

### Learning outcomes extension

Learners can:
- distinguish constant offset, approximately linear rate error, step discontinuity and irregular measurement noise using checkpoint observations;
- calculate an endpoint drift rate in milliseconds per second and approximate parts per million (ppm), stating sign convention and interval;
- predict an intermediate offset and compare it with the observed value;
- choose Correct, Segment and re-sync, Re-measure, or Escalate / Not enough evidence without applying an unsupported speed change.

### Prerequisites, definitions and tools

Complete the core Lesson 06 procedure and understand seconds, milliseconds, subtraction and the uncertainty record in section 4.3. A calculator or spreadsheet is optional. This module is tool-independent; no particular NLE, waveform viewer or spreadsheet syntax is required.

| Term | Definition |
|---|---|
| Reference time | Elapsed time on the chosen reference source from a documented origin |
| Relative offset | Source B event time minus corresponding Source A event time, under a declared sign convention |
| Drift rate | Change in relative offset divided by elapsed reference time |
| Parts per million (ppm) | A dimensionless rate difference multiplied by one million |
| Residual | Observed offset minus the offset predicted by a stated model |
| Step discontinuity | Abrupt offset change not explained by a smooth rate trend |
| Model fit | Simplified description of observations; not proof of physical cause |

### Theory and decision logic

For a first diagnostic pass, model relative offset as:

\[
d(t)=a+bt
\]

where \(d(t)\) is measured offset, \(a\) is estimated starting offset and \(b\) is change in offset per second. With offsets in milliseconds, \(b\) is milliseconds per second.

For two endpoints:

\[
b=\frac{d_2-d_1}{t_2-t_1}
\]

Approximate rate difference:

\[
\text{ppm}=\frac{b}{1000}\times10^6
\]

when \(b\) is milliseconds per second. Positive means the B-minus-A offset becomes more positive under this lesson's convention.

A two-point slope cannot reveal a mid-recording step. With four or more checkpoints, calculate predicted intermediate offsets and inspect residuals. A smooth trend with residuals consistent with stated uncertainty may support a linear-drift hypothesis. A sudden residual step may indicate restart, edit, dropped segment, source switch or incorrect event correspondence. It does not identify the cause.

Do not use a regression line to conceal a discontinuity. Do not turn ppm directly into a clip-speed instruction. Verify source identity, event correspondence, timebase, VFR status, recording segments and the exact application's correction limitations before any change.

### Reproducible procedure

1. Select a reference source and declare the offset convention (B minus A).
2. Choose at least four unambiguous events across the same continuous segment; add checks around stops, restarts and file boundaries.
3. Convert event positions to elapsed seconds using source timebase/timestamps; do not subtract raw frame counts from unlike rates.
4. Record offsets in one unit, event identity, method and uncertainty.
5. Calculate endpoint slope using the first and last valid checkpoints.
6. Predict intermediate offsets: starting offset plus slope multiplied by elapsed time.
7. Calculate residual = observed minus predicted.
8. Compare residuals with measurement uncertainty; inspect for steps, curvature, irregularity or ambiguous events.
9. Repeat at least one checkpoint with an independent event or method where feasible.
10. Choose fixed-offset alignment, conform investigation, segment-and-resynchronize, re-measure or escalate.
11. Preserve source media and prior project version. Apply no correction until diagnosis and application-specific behavior are verified.
12. After an authorized correction, repeat the same checkpoint set and record before/after observations.

### Worked example A — Consistent gradual change (simulated)

| Reference elapsed time | Observed B-minus-A offset |
|---:|---:|
| 0 s | +12 ms |
| 60 s | +14 ms |
| 120 s | +16 ms |
| 180 s | +18 ms |

\[
b=\frac{18-12}{180}=0.033333\text{ ms/s}
\]

\[
\text{ppm}=\frac{0.033333}{1000}\times10^6\approx33.33
\]

At 120 s the model predicts +16 ms and the observation is +16 ms, giving a 0 ms residual. This simplified dataset is consistent with a linear trend; it does not prove a device-clock fault. Confirm event identity, timebase interpretation and an independent reference before any conform decision.

### Worked example B — A hidden step (simulated)

| Reference elapsed time | Observed B-minus-A offset |
|---:|---:|
| 0 s | +12 ms |
| 60 s | +14 ms |
| 120 s | +30 ms |
| 180 s | +32 ms |

The endpoint slope is 20/180 = 0.1111 ms/s. That model predicts about +18.67 ms at 60 s, while the observation is +14 ms. The intermediate residual exposes a pattern that an endpoint-only average can conceal.

**Decision:** do not apply a global speed correction. Re-check events around 60–120 s, inspect segment boundaries/restarts and confirm the same take is being compared. If a discontinuity is established, segment and re-synchronize the affected portion. If event identity remains uncertain, report Inconclusive.

### Annotated dry run

Given four fictional checkpoints:
1. Verify they refer to the same take and continuous segment.
2. Mark an ambiguous event and exclude it only with a written reason.
3. Calculate endpoint slope on the defensible interval.
4. Compare intermediate observations with predictions and uncertainty.
5. Write a diagnosis separating observation, inference and unknown cause.

Expected artifact: source/timebase manifest, checkpoint table, calculations, residual table, disposition and limitation statement. A paper calculation is Simulated / Not Run for media synchronization.

### Guided practice

Using Example B, calculate endpoint slope, predicted offset at 60 seconds and the residual there. List two alternative causes to investigate before declaring a clock defect. Success requires correct units, sign convention, arithmetic and a non-destructive decision.

### Independent assignment

Create two fictional datasets: one approximately linear and one containing a discontinuity. Each must include four or more event checkpoints, uncertainty, endpoint slope/ppm, intermediate predictions/residuals, justified disposition and evidence that would change the decision. Label invented data Simulated.

### Troubleshooting

| Symptom | Likely explanation | Diagnosis | Safe response |
|---|---|---|---|
| Endpoint ppm seems large but middle points are unchecked | A step may be hidden | Calculate intermediate residuals | Do not conform from endpoints alone |
| Residual jumps after a boundary | Restart, segment gap or splice | Inspect segment metadata and shared events | Segment/re-sync only if confirmed |
| Residuals vary irregularly | Ambiguous event or measurement noise | Repeat with an independent event | Mark inconclusive if uncertainty dominates |
| Slope changes when one event is removed | Outlier or wrong event match | Audit event identity/method | Report sensitivity; do not cherry-pick |
| Same frame-count difference across unlike rates | Unit/timebase error | Convert timestamps to seconds | Recalculate before diagnosis |

### Knowledge check and answer guidance

1. Why can an endpoint slope hide a recording interruption?  
   **Answer:** It summarizes only endpoints; an intermediate step can be concealed by the average trend. Inspect residuals and segment boundaries.

2. Offsets +12 ms at 0 s and +18 ms at 180 s: slope and approximate ppm?  
   **Answer:** 6/180 = 0.033333 ms/s; approximately 33.33 ppm.

3. What does a large intermediate residual mean?  
   **Answer:** The observation does not follow the simple endpoint model. It may indicate discontinuity, wrong event, measurement error or non-linear behavior; it does not identify cause.

4. When is the result inconclusive?  
   **Answer:** When event identity, source origin or measurement resolution is inadequate, or change cannot be distinguished from uncertainty.

5. Why is ppm not a speed-correction command?  
   **Answer:** It describes a rate estimate; cause, timebase, segments, audio implications and application behavior must be verified.

6. What evidence is needed after authorized correction?  
   **Answer:** Repeat the same checkpoint set, preserve before/after values, verify independent events and document method/version and remaining uncertainty.

### Assessment and rubric alignment

This module contributes evidence to the existing Lesson 06 rubric; it does not change the 100-point weighting.

| Criterion | Demonstrated evidence |
|---|---|
| Measurement model | Correct sign, units, elapsed-time basis and endpoint slope |
| Residual analysis | Intermediate predictions and residuals calculated and interpreted |
| Diagnosis | Fixed offset, smooth trend, discontinuity and inconclusive evidence distinguished |
| Professional decision | No unsupported destructive/global speed correction |
| Documentation | Source/timebase, event IDs, uncertainty, version and before/after evidence |

### Additional QC checks

- [ ] Checkpoints refer to verified matching events and same take/segment.
- [ ] Timebases and elapsed-time conversions are recorded.
- [ ] At least four checkpoints are reviewed for drift/step diagnosis.
- [ ] Intermediate residuals are inspected, not only endpoint ppm.
- [ ] Measurement uncertainty and ambiguous events are disclosed.
- [ ] Simulated data is not represented as measured media.
- [ ] Correction is withheld when cause or application behavior is unverified.
- [ ] After-correction checks use the same events and method.


## Common errors, troubleshooting and recovery

| Symptom | Possible cause | Diagnostic action | Safe recovery |
|---|---|---|---|
| Sources are all late by the same amount | Fixed offset or wrong reference origin | Compare the same event in each source | Re-align working copies and record the offset |
| Start is aligned but end is not | Drift or timebase interpretation problem | Compare start, middle and end; inspect media metadata | Diagnose before conforming; re-check after any correction |
| Middle is correct but end suddenly changes | Recording interruption, dropped segment or source splice | Inspect the interval around the change | Segment the source and re-synchronize affected sections |
| Waveform sync cannot find a match | Different microphone perspectives, noise, silence or automatic gain | Listen to each source and locate a slate/visual event | Use a clearer manual reference |
| Timecode matches but picture does not | Devices not actually synchronized, restarted timecode or unrelated clips | Compare slate and distinct visible events | Use verified event alignment; document timecode limitation |
| Dialogue has echo or comb filtering | Several camera microphones are active | Solo channels and compare the sound | Choose a master source and mute or deliberately mix others |
| One camera appears to be a different take | Similar-looking but non-identical recordings | Compare action, slate, dialogue and background events | Remove the incorrect source from the multicam group |
| Sync is good in picture but wrong in audio | Incorrect audio mapping or channel routing | Check channel assignments and transient alignment | Correct mapping and repeat the audio checks |
| Angle cuts reverse screen direction | Camera positions cross the axis or wrong angle is selected | Revisit the scene geography diagram | Select a compatible angle or motivate a new spatial orientation |
| Angle changes cut off a word or reaction | Editorial decisions are based only on camera availability | Review dialogue and dramatic beats | Restore handles and choose an angle that covers the complete beat |
| Project opens with missing sources | Media was moved or relinked incorrectly | Compare source inventory and project paths | Relink to verified originals; do not create duplicate ambiguous copies |
| Proxy playback is synchronized but original is not | Proxy relationship or conform mapping is incorrect | Compare proxy and original at identical source events | Rebuild or verify proxy mapping before finishing |
| A correction changes pitch or motion | Uncontrolled speed change or resampling | Compare duration, pitch and source properties | Restore the untouched source and use an appropriate documented conform process |

If the cause cannot be established, preserve the current project, mark the source as unresolved and request technical review. A transparent limitation is preferable to a hidden sync error.

## Knowledge check

Answer without looking at the guidance first.

1. What is the difference between timecode and synchronization?
2. Why can two sources with matching timecode labels still be out of sync?
3. Explain the difference between fixed offset and drift.
4. Why should synchronization be checked near the beginning, middle and end?
5. Name four possible synchronization references.
6. What is the difference between timecode and genlock/reference sync?
7. Why should camera scratch audio not automatically become the master audio?
8. What does a sudden change in offset suggest compared with a steady gradual change?
9. Why is a manual synchronized multi-track timeline a valid alternative to a dedicated multicamera feature?
10. Give three editorial reasons to choose a reaction angle.
11. What evidence should accompany a claim that a multicamera sequence is synchronized?
12. Why must an editor re-check synchronization after a conform or correction?
13. Why must frame counts from 24000/1001 fps and 25 fps sources be converted before comparison?
14. At 48 kHz, how many audio samples correspond to two frame intervals at 24000/1001 fps?
15. What does 1,601.6 nominal samples per frame at 30000/1001 fps mean in a digital timeline?
16. Why is a frame-only measurement not proof of sub-frame synchronization?
17. What can intermediate residuals reveal when an average drift rate is calculated?

## Answer key / instructor guidance

1. Timecode labels positions; synchronization establishes the actual temporal relationship between recordings.
2. Timecode may have been restarted, configured independently, duplicated across files or not tied to a shared capture reference.
3. Fixed offset is approximately constant; drift changes over time.
4. Multiple checks reveal changing timing relationships and possible discontinuities that a single start alignment cannot reveal.
5. Shared timecode, slate/clap, common waveform, visible event, manual in/out reference or an external synchronization system.
6. Timecode is an address/label; genlock/reference sync coordinates video timing where supported.
7. Camera microphones may be distant, noisy, clipped or different from the intended production mix; multiple active microphones can cause echo or phase effects.
8. A sudden change may indicate a recording interruption, segment splice, dropped frames or wrong event match; steady change may indicate clock/timebase drift.
9. It preserves a common timeline and allows manual angle selection without depending on a specific software feature.
10. To reveal a change in understanding, show listening behavior, emphasize a reaction, or shift the audience's point of view.
11. Source inventory, chosen sync method, sync map, measurements at multiple points, correction notes and verified playback.
12. A correction can alter duration, timing, mapping or audio interpretation; the result must be checked again rather than assumed correct.
13. Frame counts represent different durations at different timebases. Convert each event position to elapsed seconds using its own verified rational rate before calculating a relative offset.
14. Two frame intervals at 24000/1001 fps equal approximately 0.0834167 seconds. At 48 kHz this equals 4,004 samples.
15. The fractional nominal sample count does not create fractional stored samples. Video frame boundaries map to integer sample positions using cumulative timestamps; successive intervals can contain 1,601 or 1,602 samples. Do not round each frame independently.
16. A frame-only observation is quantized by the frame interval and may also be affected by event ambiguity. It cannot support a more precise claim than the method can distinguish.
17. Intermediate residuals can expose a sudden discontinuity, non-linear behavior or an incorrect event match that an endpoint average hides. They must be interpreted against the stated measurement uncertainty.

## Assessment rubric — 100 points

| Criterion | Evidence | Points |
|---|---|---:|
| Source inventory and media preservation | Correct identities, metadata, safe handling and clear organization | 10 |
| Sync-method selection | Appropriate reference chosen and limitations explained | 10 |
| Initial synchronization | Sources aligned to a valid shared event | 15 |
| Multi-point verification | Start/middle/end measurements use stated timebases, consistent offset signs, appropriate precision/uncertainty and correct interpretation | 15 |
| Drift diagnosis and correction | Cause investigated; correction is justified, non-destructive and re-verified | 15 |
| Multicamera organization | Clear angle labels, source grouping, audio mapping and recoverability | 10 |
| Editorial angle selection | Decisions support dramatic beats, performance and point of view | 10 |
| Continuity and sound | Screen direction, eyelines, dialogue and audio transitions reviewed | 5 |
| Handoff and evidence | Project, review export, sync report and limitations documented | 10 |
| **Total** | | **100** |

**Pass threshold:** 75/100 and no critical failure in source preservation, unexplained synchronization error, or ambiguous master-audio mapping.

A learner who cannot establish reliable synchronization should receive feedback and repeat the technical portion. Do not award full synchronization credit for an attractive edit whose sync has not been verified.

## Quality-control checklist

### Source and project integrity
- [ ] Original media is preserved.
- [ ] Camera and recorder identities are documented.
- [ ] File names and source IDs are unambiguous.
- [ ] Project and proxy relationships are recoverable.
- [ ] No source was destructively overwritten or silently replaced.

### Synchronization
- [ ] Sync reference is identified and justified.
- [ ] Timecode assumptions are documented.
- [ ] Start, midpoint and end are checked.
- [ ] Fixed offset and drift are not confused.
- [ ] Any correction is documented and re-verified.
- [ ] Exact rational frame rates are recorded where available; rounded display labels are not treated as exact rates.
- [ ] Frame counts from different timebases are converted to elapsed seconds before comparison.
- [ ] Audio sample-rate assumptions and sample/time conversions are documented.
- [ ] Measurement method, resolution and uncertainty/confidence are recorded.
- [ ] Intermediate checks are reviewed for residual steps or discontinuities when drift is suspected.
- [ ] Unresolved discrepancies are disclosed.

### Audio
- [ ] Master-audio source is named.
- [ ] Channel mapping is verified.
- [ ] Unwanted doubled camera audio is controlled.
- [ ] Dialogue and visible mouth movement are checked.
- [ ] No unintended mute, clip, phase or routing problem remains.

### Editorial continuity
- [ ] Angle labels are descriptive.
- [ ] Angle changes serve performance or story.
- [ ] Eyelines and screen direction are consistent or intentionally re-established.
- [ ] Reactions are not misleadingly reassigned.
- [ ] Dialogue overlaps and pauses remain intentional.

### Delivery
- [ ] Project version is recorded.
- [ ] Review export plays from its delivery location.
- [ ] Sync report and media inventory are included.
- [ ] Application, version and platform are recorded.
- [ ] Limitations and unverified operations are disclosed.

## Further study and references

1. **SMPTE ST 12-1:2014 — Time and Control Code.** The standard defines time-address and timecode transport structures for supported nominal frame rates. It is a technical reference, not a substitute for verifying a production's actual device configuration. [Official SMPTE publication PDF](https://pub.smpte.org/pub/st12-1/st0012-1-2014.pdf).
2. **Adobe Help — Create a multi-camera source sequence in Premiere.** Current documentation describes synchronization options including in/out points, timecode, audio and clip markers. Treat the instructions as application-specific and confirm the installed version before following them. [Adobe documentation](https://helpx.adobe.com/ca/premiere/desktop/edit-projects/set-up-multi-camera-sequences-for-editing/create-a-multi-camera-source-sequence.html).
3. **Blackmagic Design — DaVinci Resolve Cut page.** Official product documentation describes Sync Bin and multicamera-related workflows. Feature availability and exact operation depend on the installed Resolve version and page/workspace. [Blackmagic Design documentation](https://www.blackmagicdesign.com/products/davinciresolve/cut/).
4. **Frame.io — Timecode is Not Time.** An explanatory technical article on why matching timecode labels should not be mistaken for a guaranteed shared capture clock. [Article](https://blog.frame.io/2022/07/11/reinventing-timecode-for-the-cloud/).
5. **PCMDK369™ CT-02 textbook, Chapter 7 — Multicamera Synchronization and Scene Management.** Use this lesson for the detailed practical workflow and evidence requirements.
6. **PCMDK369™ CT-02 Student Notes & Practical Workbook, Section 9 — Multicamera Sync Record.** Use the workbook to record source IDs, sync method, measurements and correction notes.
7. **CT-02 Lab 03 — Multicamera Synchronization and Editing.** Use the lab for a shorter implementation exercise and submission checklist.

External product documentation is supplementary. Do not copy a software workflow into a course exercise unless its application, edition, platform and version have been verified. The tool-independent procedures in this lesson remain the primary learning outcomes.

## Version and change notes

- **2.2 — 2026-12-08:** Added drift estimation, endpoint slope/ppm calculation, multi-checkpoint residual analysis, simulated smooth-drift and step-discontinuity examples, diagnostic procedure, guided/independent practice, answer guidance, troubleshooting and QC. No media sync correction or NLE operation was executed.
- **2.1 — 2026-12-02:** Added exact rational frame-rate and audio-sample conversion, explicit mixed-timebase comparison, measurement uncertainty, intermediate residual checks, a fractional-rate worked calculation, guided calculation extension, answer guidance, troubleshooting/QC precision gates and aligned workbook/textbook evidence.
- **2.0 — 2026-11-17:** Expanded definitions, timecode and genlock distinctions, synchronization methods, offset/drift measurement, frame/audio timing principles, audio strategy, reproducible procedure, worked example, dry run, guided and independent practice, troubleshooting, answer guidance, rubric, QC and references.
- **Software coverage:** Tool-independent. No NLE was executed or tested during this lesson revision.
- **Known limitations:** A written lesson cannot prove synchronization of any actual media. Learner evidence must come from the supplied or independently authorized source recordings.
- **Next lesson:** CT-02 Lesson 07 — Assembly, Rough Cut, Fine Cut and Picture Lock.
