#### Ready:
- The technical risks are verified: the JPEG export pipeline (spike 001), Photo Picker and gallery save (spike 002), and background rendering (spike 003).
- ADR-0001 to 0006, 0010 and 0011 are Accepted, except that 0006 only becomes Accepted when PR #13 merges.
- The monorepo scaffold and CI exist: app/, packages/sheet_engine, and GitHub Actions.

#### Not ready, in order of importance:
1. PR #13 is open. It's what flips ADR-0006 to Accepted, so merge it first.
2. ADR-0007, ADR-0008 and ADR-0009 are still Proposed.
   - ADR-0007 (tooling, Flutter pinning, codegen): the CI pipeline has already run, since ADR-0011 was verified end to end with the v0.0.2 dry run. Its "no pipeline has run" status looks stale.
   - ADR-0008 (state machine) declares a dependency on ADR-0006, which is now resolved.
   - ADR-0009 (data model) has never been accepted.
   - These cover the state machine and schema that the code will implement, so I'd review and accept them before writing the data layer.
3. The app is still the skeleton. app/lib/main.dart and sheet_engine.dart are the only source files, so there is no code to conflict with.
4. docs/requirements.md has an "Open questions" section (§6) and "Gaps noted in the source" (§7). I haven't read them in this session. Any unresolved item there could change scope, so I should check them first.

#### Proposed order:
- First, merge #13 and tidy ADR-0007 and ADR-0008's statuses.
- Second, go through requirements §6 and §7 and ADR-0009 with you.
- Third, build sheet_engine (the pure Dart layout and packing logic) with TDD. It has no dependency on the device, so it's the safest start.
- The data layer, the generation controller and the UI come after that, and the S25 system tests come once the MVP runs.