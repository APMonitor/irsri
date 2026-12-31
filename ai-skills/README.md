# IRSRI AI skills

A growing collection of reusable workflows for athletes, coaches, educators and researchers. Each ZIP is a self-contained skill with instructions and supporting files. Choose the skill that fits the outcome you want.

| Skill | Best for | Download |
| --- | --- | --- |
| [Instructional Training Video](#instructional-training-video) | Teaching a movement, leading a workout or demonstrating a training tool | [ZIP](https://raw.githubusercontent.com/APMonitor/irsri/main/ai-skills/instructional-training-video.zip) |
| [Distance Workout Film](#distance-workout-film) | Explaining performance across efforts using timing, watch data and running form | [ZIP](https://raw.githubusercontent.com/APMonitor/irsri/main/ai-skills/distance-workout-film.zip) |

## Instructional Training Video

Turn a filmed session into a lesson viewers can follow. Match camera angles, preserve complete movements and rest periods, and pair clear coaching cues with demonstrations. The skill covers [APOPT training resources](https://apopt.com/train/), report excerpts, sound, accessible graphics, editable timelines, review MP4s, chapters and thumbnails. It includes a lesson map and optional tools for estimating camera offsets and checking previews.

[Watch video examples in the playlist](https://www.youtube.com/watch?v=NSCAhQQmnQk&list=PLOTdpgzrtsBBFygn4aM4cavgb6AYUUbe6)

> Use $instructional-training-video to edit this session into a follow-along lesson. Show each movement, explain one common mistake and give a clear correction. Keep the full set in real time and deliver an editable timeline, preview and three thumbnail options.

## Distance Workout Film

Tell the story of a running workout using measured splits, wearable data and side or rear views. Compare pacing, recovery and movement across intervals or continuous efforts. The skill supports one or more runners and includes helpers for FIT data, analysis, edit planning and rendering.

[Watch a workout analysis](https://youtu.be/21rK8LqCmH8) · [Explore APOPT running form](https://apopt.com/form/)

> Use $distance-workout-film to compare the first and last intervals in this session. Check the watch against the finish-line video and show what changed in the runner’s stride.

## Use a skill

1. Download one ZIP and extract it. Keep the named folder containing SKILL.md, its scripts and references together.
2. For Codex, place the folder under `~/.codex/skills/` or your configured skills directory. In another compatible tool, follow its instructions for loading a skill folder. You can also give an assistant the extracted folder and ask it to follow SKILL.md.
3. Start a new session and use the skill name in your prompt. Describe the audience, available material and desired output. Keep the working files outside this public repository.
4. Review the skill’s dependencies before running scripts. The video skills use Python and FFmpeg for media work. Native Premiere projects require access to Premiere.

## Add a skill to the collection

Give the skill a descriptive folder name, a focused SKILL.md and a short example prompt. Include only the supporting files needed to run it. Test it in a clean folder with synthetic or de-identified inputs. Package the named folder as a ZIP and add a row here and a short highlight to the [repository overview](../README.md). Keep existing downloads working. Exclude athlete media, personal records, credentials, caches and machine-specific paths.
