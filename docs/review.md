# Review

`review` opens one run in the browser, with its video beside its data and
compared with another run of the same stage in the same car. It's for the
question the export can't answer: you know a run lost time, but not what you
were doing when it went.

```bash
uv run acr-stage-review review                    # the newest run with a video
uv run acr-stage-review review 2026-11-26T20-45   # a run by its timestamp
```

It starts a small server on `127.0.0.1` and opens the page in your browser.
Ctrl+C stops it. Nothing leaves your machine.

## Working through a run

1. **Look at the loss strip.** The stage is split into 200 m blocks, each
   shaded by how much time this run lost there against the comparison run.
2. **Take the losses one at a time, worst first.** Picking one starts the video
   5 s before the block, so you hear the pace note that set the corner up and
   see what you did with it. Watch it before reading the traces: your memory
   of the moment is most honest before the data has told you what to think.
3. **Read the input strip under the video.** It shows 100 m either side of
   the metre on screen, with that metre fixed in the middle, so the left half is
   what led into this moment and the right half is what came of it. Lanes, top
   to bottom: throttle and brake together, steering (right up, left down, with
   a line for straight), and time lost to the comparison, zeroed at the strip's
   left edge. A rise in that last line sits directly under the input change
   that caused it. Steering is drawn on one scale for the whole stage, set by
   nearly the largest steering in either run, so a small correction looks
   small; full lock in a hairpin flattens at the lane's edge. The comparison
   run is gray in every lane. **This run** and **Comparison** (`Y`, `C`) hide
   or show each run's lines, here and in the full traces. Click the strip to
   jump the video there.
4. **Then read the full traces** for the block with 200 m either side: time
   against the comparison run, speed, throttle and brake, and steering. Your
   run is in color and the comparison is gray. The cursor follows the video.
   Click the traces to jump the video to that spot.
5. **Loop it** (`L`) and slow it down (0.5×, 0.25×, or `,` and `.` to step a
   frame) until you can say what happened. Slow motion is silent, since the
   browser's stretched audio grates. The sound comes back at 1×.

The comparison defaults to your fastest other clean run, and the picker at the
top switches it. When the run you're reviewing is your fastest, it's compared
with your next best, so the "losses" are the places the slower run was
quicker.

## On the video

Down the right edge of this run's video, read at the metre on screen:

- **The gap**: how far behind (+, red) or ahead (−, green) of the comparison
  run this run is at this metre, over the whole stage so far.
- **Gear and speed**, on both videos. Gear is shown as the driver sees it,
  with N for neutral. The game counts reverse as 0 and neutral as 1, so its
  raw value is one higher.

They sit between the game's split times (top right) and its gear dial
(bottom right), so none of the game's HUD is covered. Checked on 20:59
against 20:04 at 8.35 km: the page said 3rd gear on both runs, as both
game dials did, and a gap of 0.84 s where the timers burned into the two
frames differ by 0.86 s.

## The comparison video

When the comparison run has a video too, it plays beside this run's, always
at the same piece of road. Whatever metre this run's video shows, the
comparison shows the frame where that run was at the same metre. That's
for questions the traces can't answer: where the corner came into view,
where you were looking when you braked.

- **Paused or stepping a frame**, the comparison jumps to the matching
  frame.
- **Playing**, its speed is set from how long each run took over the next
  20 m, so the two stay level through a corner one run took slower. A small
  drift is taken out by nudging that speed, and anything over 0.5 s by
  jumping.
- Above it: that run's stage time at this spot, and how far ahead or
  behind of this run it was there.

`V` or **Comparison video** hides or shows it. The comparison is always
muted, so the audio is this run's calls.

Measured on 20:59 against 20:51 at 4.90 km: the game timers burned into
the two frames read 3:09.250 and 3:09.492, a 0.24 s gap, and the page
said 0.25 s. While playing, the two stayed within 0.6 m of each other,
paused within 0.05 m.

## Marking pace-note calls

The game doesn't expose its pace notes, so the page can't know when a call
came. You tell it: press `N` (or **Mark call**) the moment you hear one. The
mark is saved in `runs/<run>.review.json` and drawn on the traces as a blue
line. A dotted red line shows where your brake went on after it.

For each mark the list shows, read from the pedal traces after that moment:

- **lift**: when the throttle first dropped 30 points below where it was at
  the call.
- **brake**: when the brake application that reached 30% began, and the speed
  there.
- **already braking** or **already off throttle**, if you were before the call
  came.
- **no lift and no brake for 8 s**: the call that changed nothing.
- **comparison braked N m earlier or later**: the comparison run's hardest
  brake application within 80 m before and 60 m after yours. Picking the
  hardest one matters. On 20:34, at 1.16 km, a full press is followed by a 30%
  dab 27 m later, and the dab isn't the braking point.

Distances on the page run from the start line, not the game's own `dist_m`.
On Loutraki – Aghii Theodori the line is at 224 m, so 0.96 km on the page is
1,188 m in the CSV.

Example from 18:43, with marks at three video times:

```
video 0:43.00  0.92 km  lift +1.33 s · brake +1.33 s at 117 km/h · comparison braked 28 m earlier
video 0:45.00  0.98 km  already braking (73%, since 0.67 s before the call)
video 0:50.50  1.07 km  lift +2.72 s · brake +2.72 s at 103 km/h · comparison braked 4 m later
```

## What the page measures

Everything is on one shared axis: metres from the start line. Two runs are
compared at the same piece of road, never at the same moment.

- **Distance** is the game's own. The start line is the earliest start among
  the runs of the stage, which is what the export uses too. On stages whose
  distance counts along a longer route, such as Aghii Theodori starting at
  4,648 m, it reads 0 at the line.
- **Time** is the logger's drive clock, zeroed where the game's stage clock
  started, so a slow reaction at the start counts as the loss it is. The
  command prints the time this gives at the finish beside the game's own stage
  time for every run that has both. They agree to a few hundredths.
- **Older runs** (before 10 September 2026) have no per-frame stage clock.
  Where the finish line is known from newer runs, their time is pinned to the
  game's official stage time at the finish. Where it isn't, time runs from when
  the car started moving, and the page says so.
- **Losses** are the time difference gained or lost across each block. The
  list adds the slowest speed in the block for both runs. Nothing on the page
  is a judgement about driving.

## Calibrating the video

Runs logged from now on need no calibration. The logger measures where the
video is on every run, from OBS's own start and pause signals. See
[Video](video.md#the-sync-in-the-json). The page shows "synced by the logger"
and the encoder lag it measured on that run.

Older runs only have OBS's reported times, which trail the picture by the
encoder's lag, about a second with the settings this was built on. For those,
the game's stage timer, top left of every frame, is the fix:

1. Pause on any frame where the car is moving.
2. Click **Calibrate** and type the timer you see, for example `01:26:831`.

The page works out the lag and saves it in `runs/<run>.review.json`, beside
the run, never in its `.json`. An older run with no calibration of its own
borrows the most recent one.

Measured on two runs: one timer reading put every other point within 15–31 ms,
which is one or two frames. The lag measured on one run put a different run
within 11 ms.

## Keys

| Key | Does |
| --- | --- |
| `Space` | play or pause |
| `,` `.` | one frame back or forward |
| `N` | mark a pace-note call at this point in the video |
| `Y` `C` | show or hide this run's or the comparison's lines |
| `V` | show or hide the comparison video |
| `J` `K` | previous or next loss |
| `L` | loop the selected loss |
| `R` | replay it from the lead-in |

## Video formats

The page plays the file in the browser, so Chrome and Edge need a codec they
can decode. OBS's default H.264 in MP4 works. If OBS records HEVC or AV1, the
page says it can't play the file. Switch the encoder to H.264.
