# render-queue

`rq` lets several [Claude Code](https://claude.com/claude-code) sessions share one Mac for rendering, each working on
its own project. Jobs declare the cores and memory they use and run side by side while those fit, in queue order,
and a short job starts ahead of a longer one that can't start yet if it ends first (backfill). Stills run next to
them at low priority, in their own queue. A
local status page shows the queue with expected start and end times, the CPU cores each project uses and the GPU
load.

![The status page: CPU and GPU use per project, the job rendering now next to a light job, the queue with expected start and end times, the light queue, and recent jobs with how many outputs each declared](docs/status.png)

## Setup

You talk to two kinds of Claude Code sessions: one **queue session**, which keeps the queue running and makes the
queue decisions you hand it, and one **render session** per project, which submits its renders to the queue instead
of starting them itself.

### Requirements

- macOS. rq uses `caffeinate` (keeps the Mac awake while a job runs), `ioreg` (GPU load, no admin rights needed),
  `lsof` and `ps` (which project a process belongs to, work outside the queue) and `/bin/zsh` (runs job commands).
- Python 3 at `/usr/bin/python3` (it comes with the Xcode Command Line Tools), standard library only.
- Claude Code.

### Folder layout

Put your projects side by side with the `render-queue` folder, in one root folder. The folder directly under that
root is a job's project everywhere: on the status page, in job ids and in the core usage.

```
~/renders/
  render-queue/      this repository
  project-a/         one render session per project, started in this folder
  project-b/
```

If your projects live somewhere else, set `RQ_ROOT` to the folder that contains them, for the dispatcher and the
render sessions alike. A project folder in the root may be a symlink to a folder elsewhere (a project on another
disk): a session in its real folder belongs to that project too.

### 1. The queue session

A Claude Code session in the `render-queue` folder. It runs no renders itself.

1. Clone this repository into your projects' root and start a Claude Code session in it. Tell it its job, for
   example:

   > You are the queue session for rq, the render queue in this folder. Read README.md. You run no renders yourself.
   > Start the dispatcher, keep it running, and change the queue (rq move, cancel, pause, resume, keep, estimate)
   > only when I ask, when a render session passes on my "go" for one of its jobs, or when a render session asks
   > to move its own jobs.

2. It starts the dispatcher: `./rq start`. The dispatcher runs detached, so it outlives the session that started it,
   and only one can run at a time. After a restart of the Mac, start it again. A full disk doesn't stop it (it writes its state again on the next tick), and `rq status` warns when less than 20 GB is free.
3. Open the status page: http://localhost:8642 (local only; `rq start --port N` for another port).
4. Optional: have it write `state/sessions.json`, the video projects, every project folder name (the values aren't
   used):

   ```json
   {
     "project-a": null,
     "project-b": null
   }
   ```

   Their work outside the queue then shows on the page even before they queued a job, and the page gives them their colors
   in name order.

From then on you tell the queue session what to change, and it runs:

| You say | It runs |
| --- | --- |
| "go" for a queued job | `rq move ID first` (it runs next) |
| a session asks to move its own jobs (allowed at any time, the user's rule since 2026-11-18) | `rq move ID first`, `rq move ID before OTHER` or `rq move ID after OTHER` (every other job keeps its place) |
| a running light job may run longer than 5 minutes | `rq keep ID` (before the 5 minutes are up) |
| let a light job or still the cap paused and moved into the queue run now | `rq resume ID` (it continues at once, past the cap) |
| the light jobs and stills of a step tonight may run longer | `rq keep --match 'gewalt/*-inst-cgrun*' --until 09:00` |
| a job will take longer or shorter | `rq estimate ID 2h` |
| a queued job mustn't start yet (e.g. into a full disk; a session can also submit with `rq run --free 25G ...`) | `rq hold ID --free 30G` (it keeps its place and starts once 30 GB are free; the jobs behind it go first), or `rq hold ID` until `rq hold ID --off` |
| a job takes a lot of memory (its measured peak) | `rq run --mem 40G ...` (it starts only while 40 GiB plus the 10 GiB margin are available; while it runs, the queue counts what it may still take). No job starts while less than 10 GiB would stay available, and a main queue job waiting for memory keeps light jobs and stills from taking it. `rq status` shows the memory available |
| a job keeps only a few cores busy (a serial suite) | `rq run --cores 1 --mem 8G ...` (its busiest cores and its measured memory peak): it shares the machine with the next job in line that declared both, see "Jobs side by side" below. `--gpu` too if it loads the GPU |
| see what fills the disk | `rq disk` (each project's share and its change; `rq disk gewalt` lists its folders). The dispatcher scans the project folders and their scratchpads once an hour, niced; `rq status` shows its alerts: a project that grew 50 GiB in a day, one that grew 20 GiB in 3 days with nothing freed, free space within 20 GiB of the 100 GiB floor. rq never deletes anything |
| stop a job | `rq cancel ID` |
| hold a running job, keeping its turn | `rq pause ID`, later `rq resume ID` |
| pause the main job and let the queue run meanwhile (the user's say) | `rq pause ID --yield`, later `rq resume ID` |
| a running light job or still should wait its turn | `rq move ID queue` |
| a session lost track of its job (after a restart or an account switch; the page says "unwatched" or "unseen") | tells it to run `rq wait ID`, not to resubmit |
| a job whose session ended isn't wanted any more ("unwatched · session ended") | `rq cancel ID` |
| rq was updated and its rules changed | tells every render session that the render-queue rules changed |

### 2. The render sessions

Start one Claude Code session per project, in the project's folder (that is how rq knows which project a session
is). The rules they follow are in `render-session-rules.md`: import that file from each project's
`CLAUDE.md`, together with the two names it uses, and replace `/path/to/render-queue` with your path:

```markdown
## Render queue

In the rules below, `rq` is `/path/to/render-queue/rq`, and "the queue session" is the Claude Code session in
`/path/to/render-queue`.

@/path/to/render-queue/render-session-rules.md
```

Not into `~/.claude/CLAUDE.md`: the queue session would get the rules too, and they tell it not to change the queue.
All render sessions then read the same rules. A session keeps the text it read in its context, so when the file
changes, tell the render sessions (or have the queue session tell them) that the render-queue rules changed: the
file asks them to read it again then. The render sessions need to be allowed to write to
`/path/to/render-queue/state`: if a sandbox blocks it, allow that folder.

Optional: so that a session learns about its jobs by itself after a restart or an account switch, add a hook to
each project's `.claude/settings.json` (next to whatever is in it already). When the session starts or gets a
prompt, it tells the session which of its jobs no task watches and which results nobody has seen, each with the
`rq wait ID` to run; it prints nothing while there is nothing to report:

```json
{
  "hooks": {
    "SessionStart": [{"hooks": [{"type": "command", "command": "/path/to/render-queue/rq mine --unwatched --hook"}]}],
    "UserPromptSubmit": [{"hooks": [{"type": "command", "command": "/path/to/render-queue/rq mine --unwatched --hook"}]}]
  }
}
```

### 3. Daily use

- Ask a render session for a render as usual ("render the final cut"). It queues the job, tells you the id and gets a
  notification when the job is done.
- Restarting a session or the app, or switching accounts, doesn't stop the jobs. Afterwards, on its next prompt, a
  session that waited for a job runs `rq mine` and `rq wait ID` (the hook above tells it to then). rq can't wake an
  idle session: tell it, or send it any prompt. The status page tags such a job "unwatched" while it runs, and its
  result "unseen" until the session that queued it has it.
- Watch the status page: what renders now, the queue with expected start and end times, cores per project, the GPU,
  and heavy work outside the queue.
- Click a job under "Recent" to see what it produced: the videos, pictures and frame sequences at the outputs its
  session declared when it queued it.
- Tell the queue session when you want to change the order or a job: "go for ID", "cancel ID", "let ID run on",
  "ID will take 2h". After a restart: "start the dispatcher".
- To change a rule for all render sessions, change `render-session-rules.md` and tell them the render-queue rules
  changed (or ask the queue session to, if your sessions can message each other).

## How jobs run

- `rq run` hands the job to its own rq supervisor, a process it starts detached from the session (its parent is
  launchd), with the session's folder, environment and sandbox. The supervisor waits for the job's turn, runs the
  command and records the result. `rq run` itself only watches: it shows the job's place in the queue, streams its
  output live and exits with the job's exit code. A single command argument runs through `/bin/zsh -c`, several
  run as an argument list. The job's stdin is `/dev/null` and its output goes to its log (`rq log ID`).
- Every `rq run` and `rq light` says where the job writes its pictures and videos, with `--output PATH` (`-o`,
  once per file, folder or frame sequence) or `--no-output` if it writes none. rq doesn't guess: the status page
  shows only what is at the declared paths. rq's own options go before `--` and the command. PATH is one of
  - a file: `renders/final.mp4`
  - a folder: `renders/stills/` (a trailing `/`, or a folder that exists already)
  - a frame pattern, its frame number in the file name as a run of `#` (as Blender writes it) or `%04d` / `%d`
    (ffmpeg, printf), with the zero padding of the files the job writes: `'renders/frames/####.png'`,
    `'out/frame_%04d.exr'`, `'shots/f%d.jpg'`. `####` and `%04d` match 0000 to 9999 and longer numbers unpadded
    (12345), `#` and `%d` unpadded numbers (1, 2, 10); frame numbers can have up to 18 digits. A `#` in a file
    name is always a frame number.

  A relative PATH is from the folder `rq run` runs in. rq refuses (exit 64, nothing queued, a message that says
  what to pass)
  - a call with neither or both of `--output` and `--no-output` (and says so when an `--output` came after the
    command, where it belongs to the command);
  - a PATH outside the project's folder and its Claude Code scratchpads, also through a symlink (a folder in the
    project that links to another disk counts as outside, and the message says so), and the project folder or
    its scratchpads' folder as a whole;
  - a file or pattern that isn't a picture or video the page shows (png, jpg, jpeg, webp, gif, avif, bmp, tif,
    tiff, heic, exr, mp4, mov, m4v, webm, mkv, avi): for frames or files in another format (DPX, MXF, a PDF),
    declare their folder, so the sheet offers Show in Finder;
  - a frame number rq can't read: `%4d` or `%00d` (write `%04d` or `%d`), digits right after a `#` (`take#1.mp4`:
    declare its folder), a frame number in a folder's name, several in one name, and Blender's `//` (relative to
    the .blend file; give the path from the folder you submit from);
  - a `--project` that isn't one folder name in the projects folder (`/`, `..`, `a/b`).

  For example:

  ```
  rq run --name final --estimate 2h --full-render -o 'renders/final/####.png' -o renders/final.mp4 -- ./render.sh
  rq run --name shot --estimate 1h --cores 8 --mem 16G --gpu -o 'renders/shot/####.png' -- blender -b shot.blend -t 8 -o '//renders/shot/####' -a
  rq run --name grade --estimate 20m --cores 4 --mem 8G --output renders/graded/ -- python3 grade.py
  rq run --name dpx --estimate 30m --cores 2 --mem 4G --output renders/dpx/ -- ./export-dpx.sh
  rq run --name tests --estimate 2m --cores 2 --mem 4G --no-output -- python3 -m pytest
  ```

  rq doesn't check the outputs when a job ends; the status page looks at them when you open the job.
- What `rq run` and `rq wait` exit with:
  - once the job has ended: 0 done; the job's code if it failed, or 128+n if signal n ended it (143 for SIGTERM,
    also when `rq cancel` stopped it while it ran; 137 for SIGKILL); 130 if it was cancelled before it started;
    75 if it was lost;
  - when they stop watching first (the job carries on): 128+n for the signal they got (143 for a TaskStop), 129 if
    the session they reported to ended, 141 if nobody reads their output any more. So 143 alone doesn't tell a
    stopped watcher from a cancelled job: the last line says which;
  - 76 when the job passed its deadline and keeps running (see "Over-time jobs" below);
  - when nothing was queued: 64 for no `--output` and no `--no-output` (or both), an `--output` rq can't show,
    a `--project` that isn't one folder name, an `rq run` without `--estimate`, an `rq run` without
    `--cores` and `--mem` or `--exclusive` (see "Jobs side by side"), or an estimate over 1h without
    `--why` (a full render needs none); 65 for an identical job that is still queued or running and
    unwatched, 69 while an older dispatcher runs; 70 if the job's supervisor could not start. `--detach` exits 0
    once the job is submitted.
- `--estimate` (e.g. `45m`, `2h30m`) feeds the status page's times and the job's deadline; `rq run` needs it (since
  2026-12-28), `rq estimate ID 90m` corrects it later. For light jobs and stills without it, the median of earlier
  successful runs with the same project and name is used.
- **The queue's times** (`start ~`, `done ~` in `rq status` and on the page): each queued job, in queue order, starts
  once the running jobs and those ahead of it leave room by their declared cores, the GPU and the job limit, as
  they end by their estimates (or their progress). A job that declared no cores, or is exclusive, starts once all
  before it ended (2027-01-02: the times before added the estimates up in a line, so a suite waiting for 12 cores
  showed 14:21 when it could start at 14:50). Backfill isn't forecast: a job may start sooner than shown.
- **Progress** (the user's wish, 2026-12-29): a job reports how far it is by writing `37/120 part q7` (or `31% part
  q7`, or `0.31`) into the file `$RQ_PROGRESS`, which rq sets for every job, or with `rq progress 37/120 "part q7"`
  from a shell script (it reads `$RQ_JOB_ID`; `--id ID` from outside). The page draws the job's bar from it (the
  thin line is its time against its estimate) and `rq status` shows it. From 10% done on, the job's end and the
  queue's times behind it are forecast from its progress (its running time over the share done) instead of its
  estimate; a report older than 30 min shows as stale and isn't used, and so is one at 100% while the job still runs
  (the estimate, and OVER past it, take over: 12-29, a suite reported 100% while 60 of its parts never started).
- **Idle jobs**: a running job that keeps no core busy (under 0.05) for 30 min gets an `IDLE` line under it in
  `rq status`: it waits on something, or it's stuck (12-29: a suite waited 3h20m for an exclusive job queued behind
  it, which could only start once the suite ended).
- **What a job used**: every running job's cores (sampled every 10 s) and resident memory are kept in its record as
  `used`, and `rq status` shows them on its line under recent: "used 3.2 cores, peak 7.9, memory peak 12.0 GiB".
  The memory peak is also floored by the kernel's count at the job's end (`rss_exit`, the largest ru_maxrss of its
  waited-for processes), since 10 s samples miss a spike of a few seconds (12-30: a package test peaked at 42.8 GB
  for part of its 11 s, and rq's samples recorded 6.2 GiB). Declare `--cores` and `--mem` for its next runs from
  these figures. rq counts the job's process group and every
  descendant, also one that started a session of its own (12-30: a suite runner's parts did, and read 0 cores); the
  IDLE line, the cores and memory checks and the page count the same processes.
- **What a job declared, in its environment**: rq sets `RQ_CORES` (its `--cores`) and `RQ_MEM_GIB` (its `--mem` in
  GiB) for a job that declared them, unset otherwise, so a job that sizes its own parallelism (a suite runner's
  width, Blender's threads) can honour its declaration (gewalt's request, 12-31). As at its start: a later
  `rq declare` does not reach the running process.
- **Jobs side by side** (the user's rule, 2026-12-29: a single-core suite held the whole machine for 8 hours):
  - A main queue job that declares its cores and its memory, `rq run --cores N --mem SIZE`, shares the machine. While
    every main job running declared both, the next job in line that declared both starts beside them, on the
    beside turn, if their cores add up to at most 16 (the machine's 18 less 2 for the sessions), two declare `--gpu` only while the
    GPU is under 50% busy (10 s average; the user's go, 12-29, to be adjusted if it leads to failures), and its memory fits with the 10 GiB margin. With the 3 jobs at a time, the main
    job and one beside it count, so the light queue keeps a turn; up to two more declared jobs start beside them on
    further beside turns, to 5 jobs at a time in all (the user's go, 2026-12-30: declared 1 core jobs waited behind
    the 3 job limit while 15 cores sat idle). A job whose rq is from before 12-30 takes only the first beside turn.
  - `rq run` needs `--cores N --mem SIZE`, or `--exclusive` (or `--full-render`) for a job that must run alone (the
    user's go, 2027-01-01: undeclared jobs held the whole machine while it sat 60 to 75% idle). The refusal lists
    the project's last runs of the same kind of job with their measured cores and memory peaks, to size them from.
    Jobs queued before keep their place as they are, and `rq still` needs neither. `rq light`, since the same day
    the same as `rq run`, needs both (it has no `--exclusive`).
  - A job that declared nothing (queued before 2027-01-01, or an older rq) holds the whole machine, as before: nothing starts beside it, and it waits for the
    jobs side by side to end. Strictly in queue order: nothing behind it passes it. Exclusive jobs and full renders
    never share.
  - A job that keeps more than its cores plus 2 busy for 10 minutes, or holds more than 110% of its `--mem`, gets a
    line in its log, and nothing starts beside it until it ends.
  - The last resort: below 5 GiB available with jobs side by side, rq pauses the one furthest past its `--mem` (else
    the one that started beside) and continues it at 10 GiB again; its log says so. A paused job keeps its memory,
    so the guard is the declared `--mem`, which must be the job's measured peak.
- **Over-time jobs** (the user's rule, 2026-12-28, in place of his manual reviews; the CI job timeout pattern):
  - An estimate over 1h needs a one-line reason, `--why "..."` (on `rq run`, or on `rq estimate` when it raises one
    past 1h); the status page shows it under the job. A full render (`--full-render`) needs none.
  - When a job starts, its deadline is its estimate plus half of it (at least 10 min, at most 1 h), in running
    time, pauses left out. `rq estimate` on a running job doesn't move it; only `rq extend` does.
  - A job past its deadline keeps running, and its watchers (`rq run`, `rq wait`) print the overrun and exit 76,
    which wakes their session. It either runs `rq extend ID 30m --why "..."` (that much longer from now) or
    `rq cancel ID`, then `rq wait ID` again. With neither within 30 min, rq cancels it. A full render is never
    cancelled; its overrun is logged.
  - Every reason, overrun, extension and cancel goes into `state/overruns.jsonl`; `rq overruns --since 24h` lists
    them for film's review. `rq estimates` shows each project's kinds of jobs (names without their commit ids) with
    their estimates against their running times.
  - Jobs submitted before the rule have no deadline. A job with neither (such as a
  light job the cap moved into the queue) shows an unknown duration, and the jobs after it show their times as a
  lower bound, `~06:04 + ?`: the known estimates added up.
- `--project` defaults to the project folder you are in (also the real folder of a project folder that is a
  symlink in the projects folder). It is one folder name in the projects folder.
- Stopping the `rq run` process (or the background task running it) only stops watching: the job carries on,
  queued or running, and so it does when its session or the app ends or you switch accounts. `rq cancel ID`
  cancels it; `rq wait ID` watches it again, and for a job that has ended, it reports the result at once.
  `rq wait ID1 ID2 ...` watches several jobs at once (all count as watched from the start): it follows them one at
  a time, shows one that ends meanwhile right away, and exits with the first non-zero code in the order given. A
  stopped task's output file gets a note that the job carries on, and later its result. The status page and
  `rq status` mark a job that no task of its session watches "unwatched", and a result that hasn't reached that
  session "unseen".
- `--detach` submits without watching. An identical job (same project, name, folder and command) that is still
  queued or running and that no task of its session watches isn't submitted again: `--again` queues another copy
  anyway, `--replace` first cancels this project's jobs with that name (and the new job takes a queued one's place in the queue). If only its outputs differ (a session
  correcting its `--output`s), the job, queued or running, takes the new ones when the same session resubmits it
  (another session's job keeps its own, and the message says they differ). A job with the same name from another
  folder (a new snapshot) or with another command isn't refused, but `rq run` names it, since it was not cancelled.
  A finished job is never refused: check `rq mine` first.
- `rq mine` lists the current session's jobs (by `CLAUDE_CODE_SESSION_ID`, else by project) that no task of that
  session watches, and the results of the last 24 hours that didn't reach it. A terminal or another session
  following a job doesn't count for the session that queued it. With `--hook` it reads a Claude Code hook's JSON
  on stdin; it prints nothing when there is nothing to report and always exits 0.
- **No light queue** (the user's rule, 2027-01-01): with every job declaring its cores and memory, short work goes
  through the main queue like everything else, and `rq light` is `rq run` under another name (the same options but
  `--exclusive` and `--full-render`; `--estimate` defaults to the median running time of the project's earlier runs
  of the same kind of job, names without their commit ids, or 5m). Light jobs queued before keep the old light
  queue, its 5 minute cap and `rq keep`, described below, until they have run.
- **Backfill:** the main queue keeps its order, but a short job doesn't wait behind a longer one that can't start
  yet. While the job first in line can't start (its cores or the GPU don't fit beside what runs, or it is exclusive
  or takes the whole machine), the first job behind it that declared `--cores` and `--mem`, fits beside what runs
  now (as on the beside turn) and ends by its `--estimate` before the first one could start, starts now on a beside
  turn, or on the main turn when the main turn is free and no beside turn is (2027-01-02: three clips held the three
  beside turns while an 8 minute check that fit waited 5 minutes behind a suite, 14 of 18 cores idle); it ends before
  the first could start, so the first finds the main turn free again. When the first one could start is worked out from the running jobs' estimates: as they end, in order, until
  its cores fit. The first job's memory stays set aside for it. Nothing passes it while a running job has no
  estimate or is past it (then nobody knows when it ends), or while it waits for memory or for a turn. One job a
  tick; `rq status` says "granted ID ahead of FIRST" on the dispatcher line. So an honest estimate gets a short job
  going sooner, and a backfilled job that runs past its estimate delays the first one by that much.
- **Stills** (`rq still`) have a third queue of their own, the same way. A still job renders one picture, or for a
  look page what one new knob combination needs: the frame, its 2 charts and a Blender render if necessary (the
  user's rule, 2026-11-17); several pictures are several jobs, and a job rendering more goes through `rq run`: one still at a time, next to the heavy job
  and the light job, at `nice -n 10`, so a still renders even while the light queue is busy with tests, encodes or
  analyses. Stills borrow the turns of the other queues while those are empty: one more while the main queue has
  nothing running or queued, and the light queue's (one next to a heavy job, two without) while it has none, but
  never more than three jobs at a time in all queues together (the user's rule, 2026-11-22; declared jobs on the further
  beside turns don't count against it, up to 5 in all, see Jobs side by side): while borrowed turns
  fill them, a job that gets its queue's own turn (a heavy job too) waits for one to end. A still that started on a borrowed turn runs on when work
  comes to that queue. A still writes pictures (a picture, a frame pattern or a folder of pictures): it needs `--output`, and
  rq refuses `--no-output` and a video file (exit 64). Stills have no time limit: the 5 minute cap below is for light
  work only.
- **Exclusive jobs** (`rq run --exclusive`) are for measurements (render timing, GPU load) that need the machine to
  themselves, and for full renders (a whole film or cut; the user's rule, 2026-11-24, after the Mac hung with a full
  render and two stills running), which go through `rq run --full-render` (exclusive, and never cancelled for running
  over time). One waits in the main queue like any heavy job. Once it is next and nobody has the main turn, no
  light job or still starts any more, and it starts when the light jobs and stills running then have ended (a
  light job paused with `rq pause` doesn't count; light work outside the queue, at `nice` 10 or more, may run on
  beside it, the user's rule, 2026-11-27). While
  it runs, the light and stills queues hold, until it ends, also past its estimate. It needs `--estimate` (exit 64
  otherwise), with no limit. The status page tags it "exclusive".
- Light work is capped at 5 minutes while other work is active (a heavy job running or queued, or a light job
  waiting); alone, a light job runs on. Once it is past 5 minutes and other work shows up, it is paused where it is
  and moved to the end of the queue as a heavy job; it continues, with its progress, when it's its turn (the status
  page marks it "paused · was light"). `rq keep ID` before the 5 minutes are up lets it run on; once it is paused,
  `rq resume ID` continues it at once as what it was, beside whatever runs and past the cap, and `rq move ID first`
  makes it the next job. For jobs that aren't queued yet, `rq keep --match 'PROJECT/NAME*'
  --until HH:MM` (or `--for 10h`) does the same for every light job and still whose project/name matches the glob
  while the rule lasts: the dispatcher flags each one and notes it in its output. `rq keep` lists the rules,
  `rq status` shows them, `--off` ends one. The 5 minutes are running time: while `rq pause` holds a light job, it
  isn't moved, and a job that `rq pause` holds when its turn comes keeps its turn and stays paused until
  `rq resume ID`.
- **Work outside the queue:** a busy or paused Blender or ffmpeg anywhere on the machine, or any other process group
  in a video project's folder (or its Claude Code scratchpad) that uses more than about one core at normal priority,
  is shown on the status page and in `rq status`, but holds up no job, not even an exclusive one (the user's rule,
  2026-12-29: waiting for it guarantees nothing, since outside work may start while a job runs all the same). The
  cores it keeps busy count against the 16 for jobs side by side. A video project is one in
  `state/sessions.json` or one that has queued a job with rq; other projects' work (a benchmark in a code project,
  say) isn't shown. Heavy low-priority work outside rq is shown too. The render sessions run work that renders nothing and isn't computationally heavy (checks, git,
  tests that render nothing, watchers) off the queue at `nice -n 10`, however long it takes (the user's rule,
  2026-11-15).

## Commands

```
rq run --name NAME (--output PATH... | --no-output) --estimate 90m [--why "..."] [--project P] [--detach]
       [--again | --replace] [--exclusive | --full-render] -- COMMAND...
                             (--estimate is required; over 1h it needs --why, except a full render)
rq light --name NAME (--output PATH... | --no-output) --cores N --mem SIZE [--estimate 2m] ... -- COMMAND...
                             (the same as rq run, since 2027-01-01; --estimate defaults to earlier runs' median, or 5m)
rq still --name NAME --output PATH... [--project P] [--detach] [--again | --replace] -- COMMAND...
                             (stills: the stills queue, one at a time (more while the other queues are
                             empty), at nice 10, pictures only)
                             (--output PATH, -o PATH: a file, a folder/ or a frame pattern like 'renders/####.png'
                             the job writes, repeated for several; --no-output: it writes no pictures or videos;
                             every rq run and rq light needs one of them, before -- COMMAND)
rq wait ID... [-n 20]        (watch jobs again: their output from here and their exit codes; at once if ended;
                             several IDs count as watched at once, the first non-zero code is the exit code)
rq mine [--unwatched] [--hook]   (this session's jobs no task of it watches, results that didn't reach it)
rq status [--json]           (also: jobs nobody watches, results nobody has seen, with their ids)
rq log ID [-n 40] [-f]
rq cancel ID
rq pause ID / rq resume ID   (stop or continue the job's processes; it keeps its turn. rq resume of a light job or
                             still the cap moved into the queue continues it now, past the cap)
rq pause ID --yield          (the job with the main turn stops where it is, keeping its memory, and gives its turn to
                             the queue: the jobs behind it run, and the light and stills queues if it is exclusive.
                             rq resume ID then has it take the turn back as soon as the main turn is free, ahead of
                             the queue (an exclusive one first waits for the light jobs and stills running, and
                             none starts meanwhile); the dispatcher continues it. Only on the user's say)
rq move ID first             (when the user says go: this queued job runs next)
rq move ID before OTHER      (this queued job goes right before another queued job in its queue; after OTHER
                             right after it; every other job keeps its place)
rq move ID queue             (pause a running light job or still, move it to the end of the main queue)
rq keep ID                   (when the user says so: this light job may run longer than 5 minutes)
rq keep --match 'P/NAME*' --until 09:00   (the same for the matching jobs until then; --for 10h, --off)
rq estimate ID 90m [--why ".."]  (set or correct a job's expected duration; over 1h it needs a reason)
rq extend ID 30m --why "..." (a job past its deadline, or about to be: it may run that much longer)
rq overruns [--since 24h]    (reasons for long jobs, overruns, extensions and cancels, for review; --json)
rq estimates [--days 30] [--project P]   (estimates against running times, by project and kind of job; --json)
rq hold ID [--free 30G]      (a queued job keeps its place but doesn't start: until rq hold ID --off, or until
                             that much disk space is free; the jobs behind it go first)
rq run --mem 40G ...         (the job's memory peak, GiB: it starts only while that plus 10 GiB are available)
rq run --cores 1 --mem 8G [--gpu] ...   (the cores it keeps busy: it may run beside other jobs that declared theirs)
rq progress 37/120 [NOTE]    (from inside a job: how far it is; or write that line into $RQ_PROGRESS)
rq declare ID --cores 1 --mem 8G [--gpu]   (the same for a job already queued or running; a queued one's older
                             rq supervisor is woken to wait with this rq, so it can take the beside turn)
rq disk [PROJECT]            (free space, what each project's files take, private and apparent, the change in 24 h,
                             the folders that grew, and the disk alerts; from the dispatcher's hourly scan)
rq start [--port 8642]       (start the dispatcher and the status page detached, one per machine)
rq daemon [--port 8642]      (the same in the foreground)
```

IDs can be shortened to any part that matches only one job, finished jobs included (`rq status` lists the ids).

## Status page

http://localhost:8642 shows the cores each project uses (in total and per
project), the GPU utilization, the running job, light work and stills, the queues with expected start and end times, heavy
work outside rq, and recent jobs with how long they ran (without the time they were paused or waiting in the
queue; "-" when the job's owner was gone and nobody saw it end) and how many outputs they declared ("2 outputs",
"none" for `--no-output`, nothing for jobs queued before rq had `--output`). Recent shows the last 10 rows; jobs of
one project cancelled one after another (a session cancelling a batch) are one row there, "11 jobs cancelled", that
opens on click, so a batch of cancellations doesn't push the jobs that ran out of view (`rq status` lists the last 8
rows the same way). It listens on 127.0.0.1 only and shows no job
output and no command lines, only the program a job runs: rq works that out itself, so the page never gets a job's
command line or folder.

Tags say who sees a job (hover over one for more):

- **unwatched**: no task of the session that queued the job watches it, so that session gets no output or exit
  code when it ends (a terminal or another session following it doesn't count). It runs on all the same (stopping a task doesn't cancel a job; `rq cancel ID` does), and `rq wait ID` watches it
  again. **unwatched · session ended**: the session that queued it doesn't run any more (archived or closed); unless
  you still want the result, have the queue session cancel it.
- **unseen**: a job that ended in the last 24 hours whose result hasn't reached the session that queued it (no
  task of that session showed it). A job that session cancelled itself (`rq cancel` from it, or `--replace`) doesn't
  count. That session gets it with `rq mine` or `rq wait ID`.
- **supervisor gone**: the job runs on without its rq supervisor (killed or crashed); it keeps its turn until its
  processes end and is then recorded as lost.
- A lost, cancelled or failed job shows why under its name (the full reason is in its sheet), for example "the Mac
  restarted", "rq cancel" or "its rq supervisor ended while the job was queued".

The tab's icon, an old movie camera, is in color while a job runs (heavy or light) and gray while the queue is idle.

**Outputs** (http://localhost:8642/feed, linked next to the title) shows every picture, video and frame sequence the
jobs of the last 24 hours wrote, the newest first, one under the other at full width, to catch a bug early by looking.
A file shows once, under the job that ran when it was written (a declared folder also holds what earlier work wrote
there); a running job's files show as they are written. A file this browser can't show (or one that is gone) is left out. Under each: the session, the job, when, and a Copy button
that copies `<job name> - <path> (job <id>)` (for a sequence, the frame on screen) to tell that session about it.
A frame sequence has a scrubber, frame steps and ▶, which plays it at 24 fps, looping (one sequence at a time;
it first loads the next 48 frames, then plays while more load behind them, and holds on a frame that hasn't loaded
yet).

Click a job under "Recent" (or open `http://localhost:8642/#job=ID`) to see what is at the outputs it declared:

- First the outputs themselves, one line each: a file (or "not there"), a folder with what it holds, a frame
  pattern with its frames. A folder can be shown in the Finder.
- **Videos** play in the page, **pictures** show in a grid with a full-size view (arrow keys step through them), and
  **frame sequences** get a scrubber over their frames: a declared frame pattern is one sequence, and in a declared
  folder 24 or more numbered pictures in one folder are one. In a folder the sheet looks 4 folders deep, at up to
  20000 files and folders, and shows up to 500 single pictures and videos (it says when there is more); declared
  files and frame patterns always show, ahead of what declared folders hold.
- **EXR** pictures and frames show as JPEGs in sRGB, converted when the page first asks for one (with `sips`,
  as Preview shows them: linear light to sRGB, highlights above 1.0 clipped) and labelled "shown as JPEG". The
  JPEGs are kept in `state/previews/` (the 3000 shown most recently), by file, size and change time, so a
  rewritten EXR gets a new one; at most 2 conversions run at once, at nice 10.
- Other files the browser can't show (ProRes outside Safari, TIFF outside Safari, an EXR `sips` can't read) aren't
  converted: the page offers **Open on Mac** (opens the file in its usual app) and **Show in Finder** instead. A
  whole sequence opens as its folder; a folder that is a package (an `.app` or another bundle) is only shown in the
  Finder, never opened.
- The sheet shows what is at the declared paths when you open it: files written there after the job ended show up
  too, and files removed since don't. A job that never ran (cancelled before it started, or still queued) says
  that what shows was written by other work. A job queued with `--no-output` says it writes no pictures or videos;
  a job queued before rq had `--output` says no outputs were declared. A declared folder with nothing the page can
  show (DPX frames, say) still offers Show in Finder.

## How it works

- `state/` (not in git) holds one JSON file per job (with its declared outputs: their kind, absolute path and the
  path as given), the logs, the current turns, the dispatcher's heartbeat, an owner lock per job
  (`state/owners/`) and a file per watcher (`state/watch/`). The records of jobs that ended more than 7 days ago
  move into `state/jobs/old/` (the dispatcher moves them, a few thousand a minute): it reads every record in
  `state/jobs/` each tick, and the page each time it asks, so they mustn't pile up there (39,000 records cost it half
  a core). Looking a job up by its id (`rq log`, `rq wait`, the page's sheet) finds it in either; expected times
  without `--estimate` use the runs of the last 7 days. A record that hasn't changed (its inode in the folder
  listing: every change renames a new file over it) isn't read again, and open status pages share one view of the
  queue made at most 1.5 s before.
- The dispatcher checks every 2 s. When nothing is granted, it gives the turn to the first job in the queue (the
  oldest, unless one was moved first), once no heavy work at normal priority has been busy or paused outside the
  queue for 2 minutes (or since the dispatcher started).
- `rq run` forks its supervisor twice with a new session in between, so it runs with launchd as its parent, out of
  reach of a session's task kill (Claude Code stops a task by signalling its process group and every descendant).
  The supervisor starts the command in a new process group (with `caffeinate -i`), its output into the log, and
  records the result. Before the job's record exists, `rq run` takes an flock on `state/owners/ID.lock` and hands
  that open file to the supervisor, which holds it until it has recorded the end: the lock, not a pid, says that
  the job has an owner. While its job is queued, the supervisor execs a small Python loop (about 6 MB instead of
  26) in the same process, with the same environment, sandbox and lock, which checks the turn, the cancel flag and
  the record every second and execs back into `rq _supervise` when one changes or a signal comes, so hundreds of
  queued stills cost little memory. Notes for tasks that stopped watching a queued job are written once it starts.
- If a supervisor dies (`kill -9`), its job keeps the turn until its processes have ended; then the dispatcher
  records it as lost, or as cancelled if it was being cancelled, with the reason. Queued jobs whose supervisor is
  gone are cleaned up on every check, also while another job has the turn. A job from before the Mac restarted is
  recorded as lost ("the Mac restarted") without signalling anything, since its process ids belong to other
  processes by then. SIGTERM to a supervisor (a logout or shutdown) stops its job, recorded as failed
  ("interrupted"). Each change to a job's record re-reads it under `state/jobs.lock`, so a stale copy never
  overwrites a result.
- Jobs submitted by an older rq, still running at an update, run as before (their `rq run` runs the job itself)
  until they end. A new `rq run` refuses to submit while an older dispatcher runs: restart it first.
- rq never signals a process group that isn't a job's any more: before it pauses, continues, cancels or kills the
  processes of a job it doesn't own, it checks that the group's leader is still the process the job started (its
  pid and start time). A group whose id another process got since counts as ended.
- Every 5 s the dispatcher lists the Claude Code processes (their session ids, or the project folder of one started
  without `--resume`), so the page can tag an unwatched job whose session ended "session ended".
- Who watches a job: every `rq run` or `rq wait` that follows one holds an flock on its file in `state/watch/`,
  which also names the Claude Code session it reports to (`CLAUDE_CODE_SESSION_ID`, and `CLAUDE_PID` with that
  process's start time). A watcher counts while it holds the lock and that Claude process runs. Whether the session
  that queued a job has ended comes from its session id: the dispatcher looks for a Claude process that runs it
  (`--resume ID` on its command line). A resumed session keeps its id but gets a new process, so a process id alone
  never marks a session ended. When rq can't tell (a CLI session started without an id runs in that project, or the
  dispatcher isn't running), it shows no "session ended". A result is "unseen" until a task of the session that
  queued the job has shown it (`rq run` or `rq wait`, while that session runs); a job queued from a terminal counts
  as seen once any watcher showed it. A terminal or another session following the job doesn't count for the
  session that queued it.
- When a job is submitted, rq records which of Blender, Python and ffmpeg it runs: from the command and the scripts it
  starts (two levels deep). The status page shows them as logos in the Tool(s) column.
- Cores per project come from `ps` and each process's working directory (or a parent's) under the projects' root, or
  its Claude Code scratchpad.
- The page fetches a job's files by the job and a key, never by path: a declared output's key comes from its path,
  a file's in a declared folder from that folder and the file's place in it, so a link stays the same for the same
  path. On every request rq checks again, on disk with symlinks resolved, that the file is one the job declared (or
  one in a declared folder, and still inside it) and a regular picture or video file inside the project's folders.
  A file the sheet found in a declared folder is served only while the job still declares that folder. Opening one
  on the Mac needs a POST from the page itself. `/api/status` carries only how many outputs a job declared, never
  their paths, and neither it nor `/api/job` carries a job's command line or folder (they usually name those
  paths): only the program it runs.

## Configuration

| Variable | Default | Read by | What it is |
| --- | --- | --- | --- |
| `RQ_ROOT` | the folder that contains `render-queue` | the dispatcher, `rq run`, `rq light` | where the projects are |
| `RQ_STATE` | `render-queue/state` | every rq command | jobs, logs, the dispatcher's state, `sessions.json` |
| `RQ_LIGHT_CAP` | `300` | `rq light` | seconds a light job may run before it moves into the queue |
| `RQ_CANCEL_KILL` | `30` | `rq run`, `rq light` | seconds from `rq cancel` to SIGKILL of a job that still runs |
| `RQ_STOP_KILL` | `10` | `rq run`, `rq light` | the same after the job's supervisor got SIGTERM |
| `RQ_SCRATCH_GLOB` | `/private/tmp/claude-UID/` | the dispatcher, `rq run`, `rq light` | where Claude Code keeps this user's scratchpads (where `--output` may point besides the project folder) |

Set `RQ_ROOT`, `RQ_STATE` and (if you change it) `RQ_SCRATCH_GLOB` the same for the queue session, which starts the
dispatcher (it inherits the session's environment) and runs the queue commands, and for the render sessions: in the
`env` of `.claude/settings.json` in the `render-queue` folder and in each project folder. `rq run` checks an
`--output` against `RQ_ROOT` and `RQ_SCRATCH_GLOB` when it submits, and the dispatcher checks them again when it
serves a file, so both need the same values. The dispatcher reads its variables when it starts: to change them,
stop it (`kill` the pid that `rq start` prints, also in `state/dispatcher.json`) and run `rq start` again. Jobs keep
running meanwhile.

## Updating rq

Copy `rq`, `status.html`, `feed.html` and `render-session-rules.md` together (the rules describe what that `rq` does), then have
the queue session restart the dispatcher (`kill` the pid in `state/dispatcher.json`, then `rq start`): jobs keep
running meanwhile. `rq run` refuses to queue while an older dispatcher runs. Jobs whose `rq run` is older run as
before until they end. Then tell the render sessions that the render-queue rules changed. Since rq has
`--output`, every `rq run` and `rq light` needs `--output` or `--no-output`: a session that still uses the old form
gets exit 64 and a message that says what to pass. The dispatcher removes `state/artifacts/`, where an older rq kept
what it guessed jobs produced; those jobs' sheets say no outputs were declared.

Open status and Outputs pages reload themselves when their `.html` file changes (the status page not while a
picture is shown full size, the Outputs page once it is scrolled back to the top).

## License

MIT
