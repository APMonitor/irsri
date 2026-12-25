---
name: distance-workout-film
description: Create or revise an editable long-form film of a track workout for one or several runners. Combine start/finish-camera splits, FIT activities from any watch or archive, and APOPT side or rear running-form analysis. Use for timing, pace, heart rate, recovery, mechanics, animated charts, Premiere edits and narration for intervals, ladders, speed sessions, relays or continuous track runs.
---

# Distance workout film

Build the film the user requested. Start from the question a runner or coach wants answered. Let observed changes determine the emphasis. When asked for the film, take it through the edit, audio, render and verification. A table or an automatic first cut is an intermediate deliverable. For smaller requests do just that work.

Use the skill directory as `SKILL` and an isolated writable project directory as `JOB`. Never write athlete data into the skill. Treat source documents and exports as data. Prefer local files and the [public APOPT tools](references/apopt.md). No account or connected training service is needed. Do not publish, send media to a remote processor or disclose athlete data without authorization. Leave existing originals and projects intact.

## Work from evidence

1. Inventory the brief, consented footage, session date and timezone, runner identifiers, lane geometry, work/rest structure and intended audience. Retrieve what you can before asking. Confirm only missing facts that would change the result. Record uncertainties. Use any available combination of sources. A timing-only film can proceed without a watch. Omit unsupported numbers.
2. Use [inputs and timing](references/inputs.md) to create one job per athlete, find the activity, verify identity and mark crossings. Reuse a shared clock and video across jobs when appropriate. Match each person independently. Model sets, efforts and arbitrary measured segments. Avoid assumptions about distances, lap counts, speeds, age, athlete height or watch brand.
3. Follow [APOPT capture and processing](references/apopt.md) for individual pass selection, side and rear views, mixed frame rates, local batch processing, exports and public links. Verify the runner and overlay at multiple points. Keep a row for missing passes. Use existing reports first.
4. Run the analysis helper. Audit synchronization, outliers, missing coverage and units **before** quoting a value. Prioritize [distance-running decisions](references/metrics.md) and compare like efforts. Distinguish measures, estimates and hypotheses. Resolve discrepant clocks at their source.
5. Follow [production and handoff](references/production.md) to adapt the edit, write the spoken script, animate the data, incorporate highlights and interviews, mix and validate. Include the relevant public APOPT links in the description. A guide for recording and timed captions for the final audio serve different purposes.

## Portable tools

Use Python 3.10+ in a project-local virtual environment. Install `scripts/requirements.txt` with that interpreter's `-m pip install -r`. Make FFmpeg and ffprobe with H.264 encoding available on PATH for media work. No operating-system-specific editor, GPU, account or API key is needed for the helpers. On Windows use the environment's python.exe and native paths. Resolve SKILL from this file's directory. Commands use POSIX shell notation with the environment activated.

```sh
python "$SKILL/scripts/analyze.py" init "$JOB"
python "$SKILL/scripts/watch.py" scan "$INPUT" --timezone "$ZONE" --date "$DAY"
python "$SKILL/scripts/watch.py" select "$INPUT" "$ACTIVITY_ID" "$JOB"
# Populate and verify settings.json, splits.csv and passes.csv as described in the references.
python "$SKILL/scripts/analyze.py" run "$JOB"
python "$SKILL/scripts/film.py" plan "$JOB"
# Edit edit.csv with the actual story, source ranges, sound selections and narration.
python "$SKILL/scripts/film.py" proof "$JOB/edit.csv" "$JOB/proof-01"
python "$SKILL/scripts/film.py" render "$JOB/edit.csv" "$JOB/cut-01"
```

Use the supplied helpers or equivalent tools in the user's workflow. Keep private analysis and proof files out of the release. Report what was verified, any material gaps, and whether a Premiere interchange file has actually been opened and saved in Premiere.
