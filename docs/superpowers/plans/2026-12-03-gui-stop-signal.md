# GUI Stop Signal Without a Kill File: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove `.kill_RAMSES` from the platform and let the GUI stop a running engine through its standard input, with Ctrl-C and SIGTERM ending a run cleanly.

**Architecture:** One new C file in stepss-ramses holds the two things Fortran cannot do safely: a listener thread on standard input and a signal handler. Both only call the existing `set_end_simul()`. `ramses()` starts them on the executable route. In stepss-java-ui one new class owns the pipe to the engine and watches its output for a marker line; the Stop handler uses it and a watchdog on the process it launched.

**Tech Stack:** Fortran 2008 with OpenMP (gfortran), C99 (POSIX threads, Win32 threads), Java with Commons Exec 1.3, Astro/MDX docs.

**Spec:** `docs/superpowers/specs/2026-12-03-gui-stop-signal-design.md`. Read it before any task.

## Global Constraints

- **No permanent tests.** Every check in this plan is run once, by hand or with a throwaway script kept outside the repositories (use `$TMPDIR`). No test file, CI step or `*Check` class is added. Paste each check's output into the task report.
- The string `.kill_RAMSES` appears nowhere in sources, comments, docs or built binaries after the work.
- No call per time step may be added. The time loops only test `end_simul`, as today.
- stepss-python-ui and the C interface (`set_end_simul`, `get_end_simul`) are not changed.
- The `.lock_RAMSES` code in the engine and the `filesToDelete` entry in the GUI are left alone.
- Flag: `--stop-on-stdin`. Stop line: `stop`. Marker line, exact: `RAMSES: stop listener active`.
- Release asset names and the contents contract of the kits must not change, except that `libramses.a` and `libramses.lib` gain one object.
- The module `simul_interrupt_mod` and its file are removed everywhere, kits included. The one allowed remaining mention of `.kill_RAMSES` is the sentence about the hand-built Intel kit in Task 6.
- Work in each component on a branch named `stop-signal`, cut from that component's default branch tip. In this worktree the component directories are empty: run `git submodule update --init stepss-ramses stepss-java-ui stepss-uramses stepss-docs stepss-userguide` first, then check out the default branch tip in each.
- Git: one command per call, never chained with `&&` or `;`. `cd` in its own call. No attribution lines in commit messages. Never commit `.claude/`.
- Do not push, open a pull request, tag or release. Stop after the local commits and report; those steps need the owner's word.
- No em-dashes in any text. Markdown paragraphs on one line.
- Each component has its own `CLAUDE.md`; it applies inside that component.

## Review Focus

Conditions the spec implies and a user will meet, most likely first. Each has a one-off check in the task named.

1. **A run that ends normally while the listener is still blocked on standard input** must exit at once, not hang. (Task 1, check E)
2. **`stop` sent from Windows arrives as `stop\r\n`**, and may arrive split over two reads. Both must stop the run. (Task 1, check C)
3. **The flag without `-t`**, where the engine itself reads file names from standard input: the flag is ignored with a warning and the run proceeds. (Task 2, check C)
4. **Stop pressed when the engine has already exited**, so the pipe is broken: no exception reaches the user, no dialog. (Task 4, check D)
5. **`stop` sent before the time loop starts**, during initialisation: the run still ends cleanly at the first step. (Task 2, check B)

---

### Task 1: Stop control in C (stepss-ramses)

**Files:**
- Create: `stepss-ramses/src/utils/stop_control.c`
- Modify: `stepss-ramses/build/Makefile.gfortran` (compile C, add the object to `OBJS`)
- Modify: `stepss-ramses/build/Makefile.ifort`, `build/msvc/*.vfproj`, `build/codeblocks/*.cbp` (list the new source; untested route)

**Interfaces:**
- Consumes: `int set_end_simul(void);` and `int get_end_simul(void);` from `src/api/c_interface.f90` (existing, `bind(C)`).
- Produces: `void ramses_start_stop_listener(void);` and `void ramses_install_stop_signals(void);`, both plain C linkage, both safe to call once.

- [ ] **Step 1: Write `stop_control.c`**

  `ramses_start_stop_listener` starts one detached thread and returns. The thread:
  - reads raw bytes from standard input: `read(0, ...)` on POSIX, `ReadFile(GetStdHandle(STD_INPUT_HANDLE), ...)` under `_WIN32`. Never `stdio` (`fgets`, `getchar`) and never Fortran I/O: both take a stream lock that the process's own exit path also takes, which is Review Focus 1;
  - assembles lines across reads, strips spaces, tabs and `\r`, compares to `stop` ignoring case;
  - on a match calls `set_end_simul()` and returns;
  - ignores any other line, and bounds the line buffer (discard a line longer than 64 bytes);
  - on end of input or a read error returns without calling anything.

  Thread creation: `pthread_create` plus `pthread_detach` on POSIX, `CreateThread` plus `CloseHandle` under `_WIN32` (this covers both MINGW64 and MSVC with no pthread dependency).

  `ramses_install_stop_signals` installs one handler for `SIGINT` and `SIGTERM` with C `signal()`. The handler keeps a `static volatile sig_atomic_t` count. First signal: `set_end_simul()`. Second signal: `_exit(128 + signum)`. Nothing else in the handler: no output, no allocation. Under `_WIN32` re-install the handler inside itself, because the C runtime resets it after each delivery.

- [ ] **Step 2: Build it into the gfortran route**

  In `build/Makefile.gfortran`: add `CC = gcc`, `CFLAGS = -O2 -fPIC`, a `C_SRCS = src/utils/stop_control.c` list, a `vpath %.c src/utils`, a pattern rule `$(OBJ_DIR)/%.o: %.c | $(OBJ_DIR)`, and append the C object to `OBJS` so the shared library, `libramses`, and the executable all contain it. Add no linker flag unless the build asks for one (`-fopenmp` already brings the thread library on POSIX).

  Run: `make -f build/Makefile.gfortran all`
  Expected: builds with no new warning from `stop_control.c`; `nm build/Release_gnu_m/libramses.a | grep ramses_start_stop_listener` prints a `T` symbol.

- [ ] **Step 3: Kit guard still passes**

  Run: `bash tools/check_kit_no_proprietary.sh build/Release_gnu_m/libramses.a`
  Expected: exit 0. If it rejects the new object by name, stop and report; do not edit the guard.

- [ ] **Step 4: List the source in the untested routes**

  Add `stop_control.c` to `build/Makefile.ifort` and to the project files under `build/msvc` and `build/codeblocks`, next to where other sources are listed. These are not built here. Say so in the report.

- [ ] **Step 5: One-off checks with a throwaway driver**

  In `$TMPDIR`, write a 30-line C `main` that defines its own `set_end_simul` (sets a global, prints `SET`), calls `ramses_start_stop_listener()` and `ramses_install_stop_signals()`, then sleeps 3 seconds in a loop and returns 0. Link it with `stop_control.c` only.
  - Check A: `printf 'hello\nstop\n' | ./driver` prints `SET` once.
  - Check B: `./driver < /dev/null` never prints `SET` and exits 0.
  - Check C: `printf 'STOP\r\n' | ./driver` prints `SET`; `(printf 'st'; sleep 1; printf 'op\n') | ./driver` prints `SET`.
  - Check D: `./driver & kill -TERM $!` prints `SET`, exit 0 after the sleep; two `kill -INT` in a row give exit code 130.
  - Check E: `(sleep 10) | ./driver` returns after 3 seconds, not 10: the process exits while the listener is still blocked.

- [ ] **Step 6: Commit**

  `git add src/utils/stop_control.c build` then `git commit -m "Add stop listener and signal handler in C"`.

---

### Task 2: Wire the engine and remove the file and the menu (stepss-ramses)

**Files:**
- Modify: `stepss-ramses/src/core/ramses.f90` (`parse_arguments`, the executable branch of `ramses()`, `init_gui_interconnection`, `final_gui_interconnection`)
- Modify: `stepss-ramses/src/core/simul_integr.f90` (lines near 209-214, 506-507, 1361-1378)
- Modify: `stepss-ramses/src/core/simul_decomp.f90` (lines near 300-310, 635-636, 2679-2712)
- Delete: `stepss-ramses/src/core/simul_interrupt.f90`
- Modify: `stepss-ramses/src/io/disturb.f90` (receives `dump_LF`)
- Modify: `stepss-ramses/build/Makefile.gfortran`, `build/Makefile.ifort`, `build/msvc/*.vfproj`, `build/codeblocks/*.cbp` (drop the deleted file)
- Modify: `stepss-ramses/docs/*.md` and `stepss-ramses/CLAUDE.md`

**Interfaces:**
- Consumes: `ramses_start_stop_listener()`, `ramses_install_stop_signals()` from Task 1.
- Produces: an executable that accepts `--stop-on-stdin`, writes the marker line `RAMSES: stop listener active`, and no longer reads `.kill_RAMSES`.

- [ ] **Step 1: Remove the polling and the cleanup**

  Delete the two `inquire(file=".kill_RAMSES", ...)` lines and the `if(ex)end_simul=.true.` that follows each, keeping the `if(end_simul) go to 101` lines. Delete the `.kill_RAMSES` blocks in `init_gui_interconnection` and `final_gui_interconnection`, the `killfile` variable, and the mentions in their doc comments. Leave every `.lock_RAMSES` line.

- [ ] **Step 2: Remove the menu and the Fortran signal registration**

  Delete the `h_int` and `h_quit` functions in both solvers, the `SIGNAL(...)` registrations and their `i4ret*` declarations, including the commented-out gfortran lines, and every `use simul_interrupt_mod`.

  Delete `src/core/simul_interrupt.f90` and the module `simul_interrupt_mod` with it. Move `dump_LF` unchanged to the end of `src/io/disturb.f90`, the file of its only caller (line 237). Remove every build reference to the deleted file: the `simul_interrupt.o` prerequisites and its own rule in `build/Makefile.gfortran` (near lines 196-201) and `build/Makefile.ifort` (near 137-142), and the entries in `build/msvc/libramses.vfproj`, `dllramses.vfproj`, `exeramses.vfproj`, `build/codeblocks/libramses.cbp` and `ramses.cbp`.

  Expected after the build of Step 4: `grep -rIn "simul_interrupt" . --exclude-dir=.git --exclude-dir='Release_gnu_*'` prints nothing, and no `simul_interrupt_mod.mod` is written to `build/Release_gnu_m/obj`.

- [ ] **Step 3: Parse the flag and start the controls**

  In `parse_arguments` recognise an argument equal to `--stop-on-stdin` and record it in a module-level logical `stop_on_stdin`. In the executable branch of `ramses()` (`if(.not. present(ccmdname))`), after the arguments are parsed:
  - always call `ramses_install_stop_signals()`;
  - if `stop_on_stdin` and a `-t` command file was given: call `ramses_start_stop_listener()`, then write the marker line to `log` and `flush(log)`;
  - if `stop_on_stdin` without `-t`: write `Ignoring --stop-on-stdin: standard input is used for file names` to `ERROR_UNIT` and start no listener.

  Declare both C routines with `bind(C)` interfaces. Nothing is called on the library route.

- [ ] **Step 4: Build**

  Run: `make -f build/Makefile.gfortran all`
  Expected: clean build. `grep -rn "kill_RAMSES" src docs CLAUDE.md` prints nothing. `strings build/Release_gnu_m/ramses | grep kill_RAMSES` prints nothing; same for `ramses.so`.

- [ ] **Step 5: One-off checks on a real case**

  Use the Nordic example from stepss-test-systems; take the `cmd.txt` that the GUI writes for it (run the example once in the installed GUI and copy its working directory to `$TMPDIR`), with a horizon long enough to run at least 20 seconds of wall time. Run each check for both solvers if the case's solver settings allow switching.
  - Check A (clean stop): `(sleep 5; echo stop; sleep 60) | ./ramses -tcmd.txt --stop-on-stdin`. Expected: first output line is the marker; exit code 0 within a second or two of the `stop`; trajectory file ends before the horizon and is readable.
  - Check B (early stop): `(echo stop; sleep 60) | ./ramses -tcmd.txt --stop-on-stdin`. Expected: exit 0, ends at the first step.
  - Check C (flag without `-t`): feed the file names on standard input with the flag. Expected: the warning on standard error, no marker, run reaches the horizon.
  - Check D (cluster safety): `./ramses -tcmd.txt --stop-on-stdin < /dev/null` and `./ramses -tcmd.txt < /dev/null` both reach the horizon; the second prints no marker.
  - Check E (signals): one `kill -TERM` and, separately, one `kill -INT`: exit 0 with complete files. Two in a row: exit 143 or 130.
  - Check F (no hang at the end): `(sleep 600) | ./ramses -tcmd.txt --stop-on-stdin` returns when the run reaches its horizon.
  - Check G (library): in the stepss-python-ui environment with `ramses.so` replaced by the new build, start a long `execSim`, press Ctrl-C: `KeyboardInterrupt` with both solvers. `endSim()` still returns 0.

- [ ] **Step 6: No per-step file calls (Linux only)**

  On a Linux build: `strace -f -e trace=file -o trace.txt ./ramses -tcmd.txt`, then count lines per second of simulated time in `trace.txt`. Expected: file calls at start and end only, none repeating per step. This needs a Linux machine; if none is reachable, report the check as not run.

- [ ] **Step 7: Documentation in the component**

  Where `docs/` describes the command line, add `--stop-on-stdin`, the stop line, the marker line and the signal behaviour (first signal ends the run cleanly, second exits at once). Remove any description of the Ctrl-C menu and say that a mid-run operating-point dump is scheduled with the `LFRESV` disturbance. Add to `CLAUDE.md` a short section: the kill file is gone and must not come back; no per-step system call in the time loops; standard input and signals are handled in `stop_control.c` only, on the executable route only, with raw reads for the reason in Review Focus 1.

- [ ] **Step 8: Commit**

  `git add src docs CLAUDE.md` then `git commit -m "Stop over standard input and signals; remove the kill file and the Ctrl-C menu"`.

---

### Task 3: `StopChannel` (stepss-java-ui)

**Files:**
- Create: `stepss-java-ui/src/my/stepss/StopChannel.java`

**Interfaces:**
- Produces:
  ```java
  /** Stream handler that keeps the engine's standard input and watches its output for the listener marker. */
  final class StopChannel extends org.apache.commons.exec.PumpStreamHandler {
      static final String FLAG = "--stop-on-stdin";
      static final String MARKER = "RAMSES: stop listener active";
      StopChannel(java.io.OutputStream out, java.io.OutputStream err);
      boolean listening();     // true once MARKER has passed through the output stream
      boolean requestStop();   // writes "stop\n" and flushes; false if the pipe is gone; never throws
  }
  ```

- [ ] **Step 1: Write the class**

  - The constructor passes to `super` a wrapper around `out` that forwards every byte unchanged and sets a `volatile boolean` once the bytes of `MARKER` have passed, also when the marker is split across two writes.
  - Override `setProcessInputStream(OutputStream os)` to keep `os` and start no pump. Commons Exec 1.3's own input pump writes into a buffered stream without flushing, so the line would not reach the engine.
  - `requestStop()` writes `stop\n` in US-ASCII, flushes, and returns `false` on any `IOException` or when no stream was set.
  - Override `stop()` to close the kept stream quietly, then call `super.stop()`.

- [ ] **Step 2: One-off check**

  With a throwaway `main` in `$TMPDIR` compiled against `build/classes` and `lib/commons-exec-1.3.jar`: launch `cat` (or `findstr "^"` on Windows) through a `DefaultExecutor` with a `StopChannel`, call `requestStop()`, and confirm `stop` comes back on the output stream within a second; feed `MARKER` split in two writes through the wrapper and confirm `listening()` turns true; call `requestStop()` after the process ended and confirm it returns `false` without throwing.

- [ ] **Step 3: Commit**

  `git add src/my/stepss/StopChannel.java` then `git commit -m "Add StopChannel: the engine's standard input and its listener marker"`.

---

### Task 4: Stop button on the new channel (stepss-java-ui)

**Files:**
- Modify: `stepss-java-ui/src/my/stepss/StepssUI.java` (launch near 4936-4967, `stopSimulationButtonActionPerformed` near 4724, the comment near 5041)
- Modify: `stepss-java-ui/src/my/stepss/platform/PlatformLauncher.java` (remove `killByName` if nothing else calls it)
- Modify: `stepss-java-ui/src/my/stepss/RamsesOutcome.java`, `RamsesOutcomeCheck.java` (comments only, if they name the file)
- Modify: `stepss-java-ui/CLAUDE.md`

**Interfaces:**
- Consumes: `StopChannel` from Task 3, exactly as declared there.

- [ ] **Step 1: Launch with the channel and a watchdog**

  In the method that launches the engine: add `StopChannel.FLAG` as an argument; build the stream handler as `new StopChannel(out, err)` with the same two sinks chosen today for a time-domain or a small-signal run; set `new ExecuteWatchdog(ExecuteWatchdog.INFINITE_TIMEOUT)` on the executor. Keep both in fields `runStop` and `runWatchdog`, and reset a new field `stopRequested` to `false` beside `userStoppedRun = false`.

- [ ] **Step 2: Rewrite the Stop handler**

  - First press (`stopRequested` false): set `userStoppedRun` and `stopRequested`, call `runStop.requestStop()`. If `runStop.listening()` is false, show in the status bar, using its existing message method: `This engine cannot stop cleanly. Press Stop again to terminate it.` Create no file. Terminate nothing.
  - Second press: `runWatchdog.destroyProcess()`, then the existing follow-up kept as it is (re-enable Run, finish and clear `liveCurves`).
  - Null `runStop` or `runWatchdog` (no run launched yet, or the window-closing path): do nothing.
  - Remove the `.kill_RAMSES` and `.lock_RAMSES` file handling from this handler and the `killByName` call. If `PlatformLauncher.killByName` then has no caller, delete the method and its mention in the class comment.

- [ ] **Step 3: Sweep**

  `grep -rn "kill_RAMSES\|killByName" src` prints nothing. Rewrite the comment near line 5041 so it no longer names the file. Check that the watchdog's kill reaches the watcher thread as before: `myHandler.waitFor()` returns and `RamsesOutcome.of(..., true, ...)` yields `STOPPED`.

- [ ] **Step 4: Build and existing checks**

  Run the component's normal build and its existing `*Check` classes as its `CLAUDE.md` describes.
  Expected: all pass. `RamsesOutcomeCheck` is not extended.

- [ ] **Step 5: One-off checks in the running GUI**

  Point the GUI at a `dynsim` built from Task 2 (the component's `CLAUDE.md` says how the engine is located), then at the released 3.85 engine.
  - Check A (new engine, first press): Nordic example with run-time curves on; press Stop once. Expected: "Simulation stopped", curves complete up to the stop, no `.kill_RAMSES` in the working directory.
  - Check B (new engine, second press): press Stop twice quickly on a long run. Expected: the engine process is gone; a second `dynsim` started by hand in a terminal beforehand is still running.
  - Check C (old engine): first press shows the status-bar message and the run continues; second press terminates it.
  - Check D (broken pipe): press Stop in the instant after a short run finishes, and once more. Expected: no exception in the log, no dialog.
  - Check E: a small-signal run from the Analysis tab still starts, reports and finishes as before.

- [ ] **Step 6: `CLAUDE.md` and commit**

  Add a short note: Stop talks to the engine through `StopChannel`; the kill file and the kill-by-name are gone and must not come back; the two presses mean the same for every engine. Then `git add src CLAUDE.md` and `git commit -m "Stop through the engine's standard input; terminate only the launched process"`.

---

### Task 5: Documentation (stepss-docs, stepss-userguide)

**Files:**
- Modify: `stepss-docs/src/content/docs/getting-started/quickstart.mdx:63`
- Modify: any other page found by `grep -rn "kill_RAMSES\|Ctrl-C\|Ctrl+C" stepss-docs/src`
- Regenerate: stepss-userguide chapters, by the procedure in its `CLAUDE.md`; never edit a generated `.tex`

- [ ] **Step 1:** Rewrite the quickstart sentence so it no longer names lock or kill files: the GUI starts RAMSES as a child process, asks it to stop through its standard input, and terminates it on a second press. Fix any other page the grep finds, and document `--stop-on-stdin` and the signal behaviour on the page that describes running RAMSES from the command line.
- [ ] **Step 2:** Build the docs site as its `CLAUDE.md` describes. Expected: build passes; `grep -rn "kill_RAMSES" src` prints nothing.
- [ ] **Step 3:** Regenerate the user guide chapters and confirm `grep -rn "kill_RAMSES" .` in stepss-userguide prints nothing.
- [ ] **Step 4:** Commit in each of the two components: `Describe the stop channel; remove the kill file`.

---

### Task 6: Kit cleanup (stepss-uramses)

**Files:**
- Delete: `stepss-uramses/modules_l/simul_interrupt_mod.mod`, `modules_m/simul_interrupt_mod.mod`, `modules_wg/simul_interrupt_mod.mod`, `modules_wi/simul_interrupt_mod.mod`
- Modify: `stepss-uramses/modules_wi/BUILDINFO.txt` or the README section on the Intel kit, whichever already describes that kit's age

Facts: nothing in stepss-uramses refers to `simul_interrupt` except these four files. `tools/refresh_kit.sh` empties each gfortran kit directory before refilling it, so the three gfortran copies would also disappear at the next RAMSES release sync; `modules_wi` is maintained by hand and would keep its copy for ever.

- [ ] **Step 1:** `git rm` the four files. Run `grep -rIn "simul_interrupt" . --exclude-dir=.git` and `git ls-files | grep simul_interrupt`; both print nothing.
- [ ] **Step 2:** Build `dynsim` from the macOS kit with the component's normal command (see its `CLAUDE.md`) to confirm no model needed the module. Expected: links and runs `-v`.
- [ ] **Step 3:** In the place that describes the Intel kit, add one sentence: the library in `modules_wi` predates the stop-channel change, still polls `.kill_RAMSES` and still opens the Ctrl-C menu, until it is rebuilt by hand with Intel Fortran. This is the one place where the file name may still appear; say so in the report.
- [ ] **Step 4:** Commit: `Remove the interrupt module from the kits`.

---

### Task 7: Windows check and hand-back

**Files:** none in the repositories.

The owner has approved installing what the check needs on the Windows PC used for such checks. How to reach it, and the paths of Python and `winget` there, are in the owner's own instructions and are not repeated here. Put working files in one folder in the user profile on the PC and delete it afterwards; leave the toolchain installed and say so.

- [ ] **Step 1: Toolchain.** Install MSYS2 with `winget` (full path `%LOCALAPPDATA%\Microsoft\WindowsApps\winget.exe`), then in the MINGW64 environment `pacman -S --needed mingw-w64-x86_64-gcc-fortran mingw-w64-x86_64-openblas make zip`. Use the same package set as the `windows-latest` job of `stepss-ramses/.github/workflows/release.yml`; read it and match it.
- [ ] **Step 2: Build.** Copy the `stop-signal` branch of stepss-ramses and the Nordic case into one working folder under the user profile on the PC. Build with `make -f build/Makefile.gfortran all`, with the `LDFLAGS` the release job passes for Windows.
- [ ] **Step 3: Engine checks.** Repeat Task 2 checks A, B, D, E (SIGINT only; Windows has no SIGTERM delivery) and F with `ramses.exe`. For A, feed the line from `cmd` so that it arrives as `stop\r\n`.
- [ ] **Step 4: Pipe and terminate from Java.** If a JDK is on the PC, run the throwaway `main` of Task 3 Step 2 against `ramses.exe`: `requestStop()` ends the run with exit 0, and `ExecuteWatchdog.destroyProcess()` ends a second run while a `ramses.exe` started separately survives. If no JDK is present, install none; report this step as not run.
- [ ] **Step 5: Not covered.** The full GUI checks of Task 4 need a desktop session on Windows and cannot be driven over SSH. Report them as not run on Windows.
- [ ] **Step 6: Clean up the PC.** The PC may be used by students and RAMSES is proprietary. Delete the working folder with the sources, the build, the case and any licence file. Leave MSYS2 installed and say so in the report. Confirm with `dir` that the folder is gone.
- [ ] **Step 7: Report.** List every check with its result, the checks not run and why, the untested Intel and MSVC route, and the branch name and commits in each component. State that nothing is pushed, that the umbrella pointers are not bumped, and the release order from the spec: java-ui merges first, then the RAMSES release.
