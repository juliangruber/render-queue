# Render queue: rules for render sessions

This machine is shared with other sessions through one render queue: heavy jobs run one at a time. In the commands
below, `rq` stands for the full path of the rq script, and "the queue session" for the session that runs the queue:
the CLAUDE.md that imports this file names both. When the queue session says these rules changed, read this file again.

- Submit every heavy job (anything over 5 minutes: renders, encodes, bakes, simulations) with `rq run`, as a
  background task, from the project folder:
  `rq run --name NAME --estimate 45m --output renders/final.mp4 -- COMMAND`
  It waits for its turn, runs the command in this folder and environment, streams its output into the task output
  and exits with the job's exit code. A single command argument runs through `/bin/zsh -c`.
- Every `rq run`, `rq light` and `rq still` needs `--output PATH` (or `-o`) for each file, folder or frame sequence the
  job writes, or `--no-output` if it writes no pictures or videos at all, in any format. Without one of them (or
  with both) rq refuses the job: exit 64, nothing queued. rq's own options go before `--` and the command (an `-o`
  after it is the command's). PATH is
  - a picture or video file: `--output renders/final.mp4`
  - a folder, ending in `/`: `--output renders/stills/` (also an existing folder without the `/`)
  - a frame pattern, quoted, with the frame number in the file name as a run of `#` or as `%04d` / `%d`, with the
    same zero padding as the files the job writes: `####` or `%04d` for 0001, 0002 (longer numbers like 12345 match
    too), `#` or `%d` for unpadded 1, 2, 3. Use the pattern you pass to Blender or ffmpeg (Blender pads to the
    number of `#`, and to 4 digits if its output path has none):
    `--output 'renders/frames/####.png'`, `--output 'out/frame_%04d.exr'`, `--output 'shots/f%d.jpg'`.
    A `#` in a file name is always the frame number. rq refuses `%4d` (write `%04d`) and a frame number in a
    folder's name (declare the folder above it).
- A relative PATH is from the folder you submit from, not Blender's `//` (relative to the .blend file): for
  `blender -b shot.blend -o //renders/####` run from the .blend's folder, pass `--output 'renders/####.png'`. PATH
  must be inside the project folder or its Claude Code scratchpad. rq follows symlinks: a folder that is a symlink
  to another disk counts as outside, so declare (and write to) a real folder in the project or its scratchpad.
- rq takes only the pictures and videos the status page can show: png, jpg, jpeg, webp, gif, avif, bmp, tif, tiff,
  heic, exr, mp4, mov, m4v, webm, mkv, avi. For another format (DPX or TGA frames, MXF, a PDF contact sheet),
  declare the folder the job writes it into, ending in `/` (`--output renders/dpx/`): its sheet then offers Show in
  Finder. `--no-output` is only for a job that writes none of these files.
- The status page shows what is at these paths when the user opens the job, so declare everything the job writes
  that the user may want to see, and only what this job writes: its own files, its frame pattern, or a folder only
  it writes into, never the project folder or a folder other jobs write to as well (rq refuses the project folder
  itself). For example
  `rq run --name final --estimate 2h -o 'renders/final/####.png' -o renders/final.mp4 -- ./render.sh`, or
  `rq run --name tests --estimate 2m --cores 2 --mem 4G --no-output -- python3 -m pytest`.
- The background task only watches the job: live output and the job's exit code. Stopping it (TaskStop, the stop
  button, a timeout), a subagent ending, a session restart, an app restart or an account switch do not stop the
  job. To cancel a job on purpose: `rq cancel ID`. To replace one: `rq run --replace ...` (it cancels this
  project's jobs with the same name first, and takes a queued one's place in the queue), or `rq cancel ID` and then
  submit (that goes to the end of the queue).
- If you wait for a job but have no rq task running for it (after a restart or account switch, or for a job a
  subagent queued), run `rq mine --unwatched` and start `rq wait ID` as a background task for the jobs it lists.
  It shows the output from there and exits with the job's exit code; for a finished job it reports the result at
  once.
- To wait for several jobs (a batch queued with `--detach`), start one background task `rq wait ID1 ID2 ...`, never
  a loop of `rq wait`s: every job counts as watched from the start (a loop watches only the current one, so the
  others show "unwatched"). It follows them one at a time, shows a job that ends meanwhile at once, ends with a line
  of all results and exits with the first non-zero code in the order given (0 if all are done). Don't resubmit a job that is queued, running or done (check `rq mine` first). rq refuses a resubmit with
  the same name, folder and command while the old one is still queued or running and no task of yours watches it
  (exit 65; if you resubmitted it to correct its `--output`s, the queued job takes them), and warns about one from
  another folder; it never refuses a finished one.
- As a subagent: report every job id you queued and whether it was still running when you finished. If you won't
  wait for it, submit with `--detach`.
- Don't pipe `rq run`, `rq light` or `rq still` (no `| tail`). Submit from a stable folder or a snapshot, not a workflow
  worktree that is deleted while the job may still run.
- Always pass `--estimate` (e.g. `45m`, `2h30m`): `rq run` refuses a job without one (exit 64). The status page's
  times and the job's deadline come from it. An estimate over 1h needs a one-line reason, `--why "..."`: what the
  job does and why it takes this long (a full render needs none). Film reviews the reasons.
- A job's deadline is its estimate plus half of it (at least 10 min, at most 1 h) of running time; pauses don't
  count (the user's rule, 2026-12-28, in place of his manual reviews of jobs that ran over). When a job passes it,
  it keeps running and your `rq run` or `rq wait` prints the overrun and exits 76. Then either
  `rq extend ID 30m --why "..."` (why it needs longer) or `rq cancel ID`, and `rq wait ID` again. With neither
  within 30 min, rq cancels it. A job nobody watches can't wake you: watch your jobs. `rq estimate` doesn't move a
  running job's deadline. Every reason, extension and cancel is in `rq overruns`, which film reviews each round;
  `rq estimates` shows where your estimates run short.
- Freeze what a queued job runs: commit first and run it from a snapshot of that commit (e.g. `git worktree add`),
  so later edits don't change a queued job. From a snapshot outside the project folder, pass `--project NAME` (the
  project's folder name), and have the job write its pictures and videos into the project folder or its
  scratchpad, declared by their absolute paths.
- A still job renders one picture, and goes through `rq still`, also as a background task:
  `rq still --name NAME --output stills/shot.png -- COMMAND`
  For a look page, one still job may render everything the page needs for one new combination of knobs: the
  rendered frame, its 2 charts and, if necessary, the Blender render it starts from. Several pictures (or several
  knob combinations) are several still jobs (queue them with `--detach` and follow them with one `rq wait`); a job
  that renders more than that in one go, or runs checks and tests around its renders (a gate check, a proof
  run), goes through `rq run` as a heavy job, however short.
  Stills have their own queue, one at a time next to the main queue (more at a time while the main queue is
  empty), at nice 10. At most 3 jobs run at a time in both queues together, and up to 5 with main queue jobs that
  declared `--cores` and `--mem` (see below). Stills
  have no time limit (one frame may take long). A still needs `--output` for the pictures it writes (a file, a
  frame pattern or a folder); rq refuses `--no-output` and video files (exit 64): those go through `rq run`.
- There is no light queue any more (the user's rule, 2027-01-01): short work (tests that render, previews, short
  encodes, analyses of pictures) goes through `rq run` like everything else, with `--cores`, `--mem` and an honest
  `--estimate`. A short job doesn't wait behind a longer one that can't start yet: a job further back in line starts
  at once if its cores and memory fit now and its estimate says it ends before the first job in line could start
  (backfill). So a good estimate gets a short job going sooner, and one that runs past its estimate stops others
  from passing the first job until it ends. `rq light` still works, as `rq run` with the estimate defaulting to the
  median of the project's earlier runs of the job (or 5m); it needs `--cores` and `--mem` too.
- A measurement that needs the machine to itself (render timing, GPU load) and a full render (a whole film or cut,
  not a section, a shot or a test; the user's rule, 2026-11-24) go through
  `rq run --exclusive --name NAME --estimate 40m ... -- COMMAND` (a full render: `rq run --full-render`, which is
  exclusive and never cancelled for running over time). It starts once nothing else and no still runs, and
  none starts beside it until it ends: it holds up everyone else, so use it only for the measuring runs themselves
  (not the renders around them) and for full renders.
- Work that renders nothing and isn't computationally heavy runs off the queue, directly, at low priority
  (`nice -n 10 COMMAND`), however long it takes: key, status and table checks, git and file comparisons, unit and
  page tests that render nothing, reading logs and job states, docstring checks, watchers. Everything else stays in
  rq, however short: any render (Blender, Metal or the CPU film chain), encodes, decoding or measuring pictures or
  video, GPU work, bakes and simulations, and numeric work that keeps several cores busy. When unsure, use
  `rq run`. (Work outside rq holds up no queue job, but it slows the jobs that run and uses cores the queue counts
  on, so keep it at nice 10.)
- Never run renders, Blender, ffmpeg or other heavy work outside rq: rq doesn't wait for it, so it runs into the
  queue's jobs and skews their timings.
- Tell the user the job id when you queue a job. `rq status` shows its position and expected times; the status page
  is http://localhost:8642.
- Don't wait for other sessions, read their transcripts or check their processes: the queue does that.
- Don't reorder the queue yourself. If the user says "go" for a job, ask the queue session to move it first (or tell
  the user to). You may also always ask the queue session to move your own jobs, without a "go" (the user's rule,
  2026-11-18): say which jobs go where (first, or right before or after which job) and why. Never ask about other
  sessions' jobs. Since 2026-12-27 a move may also pass other sessions' earlier jobs without the user's "go" (his
  standing go): ask the queue session, say what waits on the job, and it makes the move and tells the sessions it
  costs. The queue session can also hold one of your queued jobs in its place, for example until there is
  enough free disk space for it (`rq hold ID --free 30G`); ask it to.
- A job that needs a lot of disk space (a film check, a long frame sequence) can wait for it from the start: with
  `--free 25G` on `rq run` or `rq still` it keeps its place in the queue but starts only once 25 GB are
  free (jobs behind it may go first meanwhile). `rq status` shows it as "HELD until 25 GB are free".
- A job that takes a lot of memory (a render, a big proof or suite) says so: `--mem 30G` on `rq run` or
  `rq still`, its measured peak in GiB. No job starts while less than 10 GiB of memory would stay available after it
  (the user's rule, 2026-12-27: on 2026-12-21 the Mac ran out with jobs paused beside a big one, stopped answering its
  watchdog and restarted, and every running job was lost). A paused job keeps its memory. `rq status` shows the
  memory available and any job waiting for it.
- Every job reports its progress, so the page shows a real bar and forecasts from it: write `DONE/TOTAL note` (e.g.
  `37/120 frame 37` or `3/8 part q22`) into `$RQ_PROGRESS` whenever a unit of work ends, or run
  `rq progress 37/120 "frame 37"` from a shell script. Count what actually takes the time (frames, suite parts
  weighted by their usual times), so that 50% means half the running time.
- Every `rq run` declares its cores and memory, `rq run --cores 4 --mem 16G ...`: its busiest cores and its
  measured memory peak (both are needed; the user's rule, 2027-01-01), or says `--exclusive` if it must run alone.
  rq refuses one with neither and lists the last runs of the same kind of job with what they used. It then runs
  beside the next job in line that declared both, while their cores fit in 16 and their memory in what is available
  (the user's rule, 2026-12-29), up to 4 main queue jobs at once (2026-12-30). rq status shows what each job used
  ("used 1.0 cores, peak 1.2, memory peak 3.1 GiB"): declare from that. Add `--gpu` if it loads the GPU: a second `--gpu` job starts beside one only while the GPU is under 50% busy. A job queued before
  2027-01-01 without `--cores` holds the whole machine. Declare honestly: a job that keeps more than its cores plus 2 busy for 10 minutes, or holds more than its
  `--mem`, stops others from starting beside it, and below 5 GiB available rq pauses it. Timing measurements stay
  `--exclusive`. Inside the job, `$RQ_CORES` and `$RQ_MEM_GIB` hold what it declared (unset if it did not): size its
  parallelism from them (a runner's width, Blender's `-t`).
- Each step cleans up after itself (the user's rule, 2026-12-27, for every project; free disk went from 350 GiB to
  95 in five days):
  - Every job or step names its scratch (the folders it writes only for itself).
  - When it ends with success, it keeps only its record (logs, verdicts, checksums, whatever a later step reads)
    and deletes the rest of its scratch.
  - When it fails, its scratch stays until that step's next pass succeeds.
  - It never touches another job's cwd or outputs, or a project's live or protected trees.
  - A cleaner that keeps the disk above its floor stays as each project's backstop.
  - The queue session manages the disk (the user's rule, 2026-12-27). It watches free space, keeps a tally of what
    each project writes (`rq disk`, an hourly scan by folder, with dates and private bytes, since APFS clones make
    file sizes overcount), and holds jobs at a project's floor (`--free`). It tells a project's session when its
    share grows fast, or when its cleanup or floor cleaner frees nothing. It never deletes anything: each project
    deletes only its own files, through stepclean and its own floor cleaner.
  - The shared helper is the postchain package's tools/stepclean/stepclean.py (one stage, stdlib only; on
    postchain's main since 8ab8add, with stepclean.example.conf beside it). Each project keeps its own config and
    calls the package's copy, never a copy of its own. This file holds the rule; film's PROTOCOL.md ("Each step
    cleans up after itself") and techniques/step-cleans-up.md hold the details: it fails closed (it deletes only inside the step's root, and refuses symlinks or `..` out of it), the
    record lists what it deleted, and the floor cleaner's roots are checked at install.
  - Start rq watchers and shells from the project root or the job's snapshot, never from a folder above a step's
    scratch. A watcher's cwd counts as a live tree, so stepclean refuses every step under it.
- Pause or stop only your own processes, by exact PID, and leave no processes behind when a job is done. rq's
  processes (`rq _supervise ID` and the job under it) belong to rq even after your session restarts. Never kill
  them; use `rq cancel ID`.
- If rq says the dispatcher isn't running, tell the user; don't start it yourself, the queue session does.
- Questions for the user go to the session named "questions" (~/dev/juliangruber/questions; the user's rule,
  2027-01-02). Never open the question dialog (AskUserQuestion) yourself: it stops your whole session until he
  answers, and messages that arrive meanwhile sit unread. Send the question with SendMessage instead. The questions
  session asks him one at a time in the dialog and sends his answer back to you.
  - The first line reads: QUESTION from SESSION about ITEM.
  - The question must stand on its own, because he sees only the dialog.
  - Give 2 to 4 options, the recommended one first and marked (Recommended), each with what it means.
  - Keep working while you wait for the answer.
- A job reads only its own snapshot and its declared inputs (2027-01-02; film's PROTOCOL.md carries it too, film
  53734ef). On 01-01 and 01-02, 15 of 226 failed jobs failed on a missing file.
  - Anything from another round is cloned into the job's snapshot at submit (APFS clones cost no space), or named
    as an input that round keeps until the job ends. A round released for disk space takes its files with it.
  - New modules are committed into the snapshot's commit before submitting, and new files go on any reads or
    sandbox list in the same change.
  - A step that reads an earlier step's output checks that step's result first, and refuses in words if it failed.
