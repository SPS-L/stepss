# Stop signal from the GUI to RAMSES without a kill file

Date: 2026-12-03. Status: draft for approval. Components: stepss-ramses, stepss-java-ui, stepss-uramses (kit cleanup only), stepss-docs (and stepss-userguide by regeneration). stepss-python-ui is not changed.

## Intent and why

RAMSES asks the file system whether `.kill_RAMSES` exists at every time step. The file is the only way the Java GUI can ask a running engine to stop. A user reported on 2026-12-02 that this makes RAMSES unusable on a cluster: on a network home each look costs about 4 ms, one 24-core node issues roughly 5000 file-server requests per second, and the administrators flag and kill the jobs. The `strace` excerpt shows one `newfstatat` and one `access` on `.kill_RAMSES` per step.

The file is needed by nobody but the GUI. The Python interface stops a run through `set_end_simul()` and never touches it. The decision is therefore to remove the file completely and give the GUI another channel, one that costs nothing while nobody presses Stop.

## How it works today

Verified in stepss-ramses at `20d3ec83` and stepss-java-ui at `84d4542` (v3.85).

- `inquire(file=".kill_RAMSES", exist=ex)` runs once per time step in both solvers: `src/core/simul_integr.f90:506` and `src/core/simul_decomp.f90:635`. Neither line is inside a `DLL` guard, so the Python library polls as well as the executable.
- When the file exists the engine sets `end_simul = .true.`. The time loop already tests that variable, leaves through its normal exit and the run ends cleanly.
- `init_gui_interconnection` and `final_gui_interconnection` in `src/core/ramses.f90` delete a leftover `.kill_RAMSES` at start and at end. Both bodies are inside `#ifndef DLL`, and `build/Makefile.gfortran` compiles everything with `-DDLL`, so in the gfortran builds this cleanup and the `.lock_RAMSES` handling are compiled out.
- `set_end_simul()` in `src/api/c_interface.f90:1487` sets the same variable with an atomic write. `endSim()` in stepss-python-ui calls it.
- The GUI starts the engine as `dynsim -t<dir>/cmd.txt` through Commons Exec 1.3 with a `PumpStreamHandler` for output and error only (`StepssUI.java`, about line 4936). With `-t` the engine reads its file names from the command file, so standard input is unused during a GUI run.
- The first press of Stop creates `.kill_RAMSES` in the working directory. The second press deletes it and runs `killall -9 dynsim` or `taskkill /F /IM dynsim.exe` (`PlatformLauncher.killByName`), which ends every process of that name on the machine, not only the one the GUI started.
- Ctrl-C opens an interactive menu (`src/core/simul_interrupt.f90`) that reads its answer from standard input: `q` to stop, `df` to dump the operating point, Enter to continue. The integrated solver registers it under both compilers and with no guard for the executable route (`simul_integr.f90:209-214`), so under gfortran the library already takes Ctrl-C away from a Python session while that solver runs. The decomposed solver registers it under Intel only, together with a SIGTERM handler; its gfortran lines are commented out (`simul_decomp.f90:308`), for a reason that is not recorded.
- `parse_arguments` in `ramses.f90` silently ignores arguments it does not know. It runs only when `ramses()` is called without a command name, which is the executable route.

## Goals

- No file-system call per time step, in the executable and in the library.
- No `.kill_RAMSES` anywhere: not read by the engine, not written by the GUI, not named in the documentation.
- The first press of Stop still ends the run cleanly: the engine finishes the step, closes its trajectory files and exits 0, so the curves up to that point stay readable.
- The second press of Stop ends the one process the GUI started and no other.
- The same behaviour on Linux, macOS and Windows.
- Ctrl-C and SIGTERM end a run cleanly instead of opening a menu.

## Non-goals

- Any change to stepss-python-ui or to the C interface. `set_end_simul()`, `get_end_simul()` and `endSim()` stay as they are.
- The `.lock_RAMSES` code. It is dead in the gfortran builds and the GUI no longer waits on it; removing it is separate work.
- Pause and resume from the GUI, or any command other than stop.
- Loading the engine as a library inside the GUI.

## Anti-goals

- A run on a cluster must never stop because of this mechanism. A batch job has an empty or closed standard input, and that must not read as a stop request.
- The library must not take over the host's signal handling. Ctrl-C in a Python session stays Python's.
- No replacement that polls anything per step: no throttled file check, no socket poll.

## Approaches considered

**A. Stop command on standard input, behind a flag (chosen for the GUI).** The GUI passes a flag at launch. The executable then starts a small listener thread that sleeps on standard input and sets `end_simul` when the line `stop` arrives. No cost per step, identical on all three platforms. It adds one thread to the engine and must be opt-in because of the cluster case above.

**B. Signals (chosen for the terminal and the scheduler, not for the GUI).** A handler sets `end_simul`. Java can only terminate a child process on Windows and cannot send it a signal, so signals alone leave the GUI without a graceful stop there.

**C. Keep the file, opt-in and checked at most once per second.** The smallest change, no thread, and no file-system calls on a cluster. Rejected because it keeps the file, which the decision is to remove, and Stop would react up to one second late.

Dropped earlier: a local socket or named pipe (the same thread as A with more machinery).

Decision, taken in the conversation of 2026-12-03: A and B together, and the interactive Ctrl-C menu is removed.

## Design

### Engine (stepss-ramses)

1. **Remove the file.** Delete both per-step `inquire` lines and the `.kill_RAMSES` cleanup in `init_gui_interconnection` and `final_gui_interconnection`. After the change the string `.kill_RAMSES` appears nowhere in the sources or in the built binaries.

2. **Listener on standard input.** A new command-line flag, proposed name `--stop-on-stdin`, is recognised by `parse_arguments`. Because that routine runs only on the executable route, the library can never start a listener. With the flag present the engine starts one detached thread before the time loop. The thread blocks reading lines from standard input:
   - a line equal to `stop` after trimming, in any letter case, sets `end_simul` in the same way `set_end_simul()` does, and the thread ends;
   - any other line is ignored;
   - end of input ends the thread silently and does **not** stop the run.

   When the listener has started, the engine writes one fixed marker line to its output, before any simulation output. The GUI uses that line, not a version number, to know that this engine can stop cleanly. *The marker is my call; it removes the need to reserve a version number before the engine release exists.*

   Without the flag nothing reads standard input, no marker is written, and behaviour is as today minus the file check.

3. **Plain signal handler.** SIGINT and SIGTERM set `end_simul` and return. A second signal ends the process at once with a non-zero exit code, as the second `q` did. The handler does no input or output. It is registered on the executable route only, in both solvers and under both compilers. On Windows only SIGINT applies.

4. **Remove the menu.** `simul_interrupt.f90` and the module `simul_interrupt_mod` are deleted, from the build files too, and the leftover `simul_interrupt_mod.mod` is removed from the four kits in stepss-uramses (decided 2026-12-03). `dump_LF` stays, because the `LFRESV` disturbance calls it (`src/io/disturb.f90:237`), and moves next to that caller. The Intel kit `modules_wi` is built by hand; its library keeps the old behaviour until someone rebuilds it, and stepss-uramses says so. The `df` choice is lost on purpose: a mid-run dump is scheduled with `LFRESV` in the disturbance file.

5. **Exit code.** A run ended by the stop line or by one signal exits as a run ended by the kill file does today.

### GUI (stepss-java-ui)

1. Launch the engine with the flag and with a writable stream connected to its standard input.
2. First press of Stop: write `stop` and a line end to that stream and flush it. No file is created.
3. Second press of Stop: destroy the process this run started, through the handle the GUI holds. The `killByName(platform, "dynsim")` call goes.
4. Everything that names `.kill_RAMSES` goes, comments included.
5. `userStoppedRun` and `RamsesOutcome` keep their meaning: either press is the user's stop, not the engine's failure.
6. Engines without the listener ignore the flag, write no marker and never read the line. The GUI does not fall back to the file for them. The two presses keep their meaning for every engine: the first press always writes `stop`, which is harmless to an engine that does not read it, and never terminates anything. If the marker was not seen in this run's output, the first press also tells the user that this engine cannot stop cleanly and that a second press will terminate it. The second press terminates. No version constant is involved, so an unreadable version banner does not matter. *This rule is my call, not something decided in the conversation.*

### Documentation

- stepss-docs, `getting-started/quickstart.mdx`, line 63: remove the kill file from the sentence on process management. Regenerate stepss-userguide from it; its chapters are never edited by hand.
- Document the flag and the signal behaviour where the engine's command line is described, and remove any description of the Ctrl-C menu.
- Component `CLAUDE.md` files: add a short note in stepss-ramses and stepss-java-ui stating that the kill file is gone and must not come back.

## Constraints

- All release binaries are built with gfortran, on Ubuntu 24.04, macOS 15 (arm64) and Windows under MSYS2 MINGW64. Those three routes must build and pass the verification list. `build/Makefile.ifort` and the project files under `build/msvc` and `build/codeblocks` also list sources and get the same additions, with a Windows-thread variant of the listener behind a compiler guard, but nothing in CI builds them and the `modules_wi` kit in stepss-uramses is refreshed by hand, so that route is delivered untested and said to be so. *My call.*
- `dynsim` is linked by users and by the GUI from the kits that stepss-uramses publishes. Whatever object or library carries the listener must be inside what those kits link, or `dynsim` will not build. The asset names (`ramses-libs-{linux,windows,macos-arm64}-<ver>.zip`) are a contract and must not change.
- The engine runs OpenMP threads. A signal can arrive on any of them, and the listener is one more thread; the only shared state is `end_simul`.
- Order of release: merge the stepss-java-ui change first, version gate included, so it works with the engine it currently pins. Then release RAMSES. The RAMSES release dispatches java-ui, which re-pins and cuts the STEPSS release carrying both halves. The other order would ship a GUI whose first press does nothing. The java-ui change is merged early and is not held on a branch (decided 2026-12-03). java-ui also cuts a release on a dispatch from Helios, DYNGRAPH or CODEGEN, so a STEPSS release may appear between the two steps with the new GUI and an engine that does not listen. In that release Stop can only terminate the engine, with the message of GUI design point 6. This gap is accepted as minor.

## Verification

These checks are run once, by hand or with throwaway scripts, and the change is accepted if they pass (decided 2026-12-03). No permanent tests are added for this work: no new test files, no new CI steps, no new `*Check` class in java-ui. The results are reported with the change; the scripts are not committed.

- **No polling.** On Linux, `strace -f -e trace=file` over a short run shows no per-step file call, and `strings` on the binaries finds no `.kill_RAMSES`.
- **Clean stop over standard input.** Start `dynsim` with the flag, send `stop` during the run: exit code 0, trajectory files complete and ending before the horizon. On all three platforms.
- **Cluster safety.** With the flag and standard input from `/dev/null`, and without the flag, a run reaches its horizon.
- **Signals.** On Linux and macOS one SIGTERM and one SIGINT each give a clean end; two give an immediate exit. With the decomposed solver under gfortran in particular, since that registration was commented out before.
- **Library leaves signals alone.** In a Python session, Ctrl-C during a run raises `KeyboardInterrupt` with both solvers, and `endSim()` works. For the integrated solver this is a change: today the library opens the menu there.
- **Marker.** With the flag the marker line is the first thing the engine writes; without it the line is absent.
- **GUI.** First press ends the Nordic example cleanly with its run-time curves complete; second press ends a run that does not react; a second `dynsim` started outside the GUI survives both. Checked on a real Windows run, since the pipe and the process handle behave differently there.

## Left to the builder

- How the listener thread is created. The proposal is a few lines of C (POSIX threads, available under MINGW64 as well), which would be the first C source under `src/`; the bundled libraries already build C. Another mechanism is acceptable if it makes no call per step and meets the verification list.
- How the GUI feeds standard input through Commons Exec 1.3, or around it. The three-stream `PumpStreamHandler` copies input on its own thread; whether the line reaches the engine promptly has to be measured, not assumed.
- The exact flag name, the text of the marker line and the exit code of the second signal.
- Why the gfortran signal registration in the decomposed solver was commented out. Find out by testing before enabling it.

## Risks

- The reason for the commented-out registration is unknown. If gfortran's handler misbehaves inside the decomposed solver's parallel region, signals may have to stay limited to the integrated solver until that is understood. The GUI path does not depend on it.
- A handler that only sets a flag is safe; anything more inside it is not.
- An old saved `dynsim` used with a new GUI loses the graceful stop (design point 6 of the GUI). This is accepted, and stated to the user at the moment it matters.
