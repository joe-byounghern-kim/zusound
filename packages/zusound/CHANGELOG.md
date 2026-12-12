# zusound

## 0.4.0

### Minor Changes

- [#151](https://github.com/joe-byounghern-kim/zusound/pull/151) [`ebf6d05`](https://github.com/joe-byounghern-kim/zusound/commit/ebf6d051e654f0e11b452139265cfeb95521d7b6) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Split the diffing and Web Audio engine into the new framework-agnostic `@zusound/core` package. `createSonifier()` returns a sonifier with `update(current, prev)`, `play(changes)`, and `dispose()`, and `detectChanges()` exposes the top-level change detector. `zusound` now depends on `@zusound/core` and keeps its existing middleware and subscriber API, options, and types. Subscriber-mode instances now read their options once, on the first enabled update, matching middleware mode; mutating the options object passed to `createZusound()` afterwards no longer changes playback. Enablement is still re-resolved on every subscriber call.

### Patch Changes

- [#132](https://github.com/joe-byounghern-kim/zusound/pull/132) [`c10f325`](https://github.com/joe-byounghern-kim/zusound/commit/c10f325bc7d0b2b9d5415fe68416532e559765ce) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Drop cues while browser audio is suspended and share one in-flight resume attempt per context, preventing stale updates from playing as a burst after activation.

- [#133](https://github.com/joe-byounghern-kim/zusound/pull/133) [`a18d548`](https://github.com/joe-byounghern-kim/zusound/commit/a18d5483a1b8935ba84d3e44c2fe996442737e76) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Sanitize non-finite state modulation and audio overrides, clamp global volume to 0..1, and bound both oscillator frequencies to 20 Hz through the context's Nyquist frequency.

- [#135](https://github.com/joe-byounghern-kim/zusound/pull/135) [`d21726b`](https://github.com/joe-byounghern-kim/zusound/commit/d21726b0780f9b2c7b180b80aea1bf3de6e9966c) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Keep function-first calls in middleware mode even when options contain unknown keys, preventing accidental subscriber audio engine retention. Warn about unknown base and per-call option keys in development without warning in production or changing ordinary object-state subscriber behavior.

- [#134](https://github.com/joe-byounghern-kim/zusound/pull/134) [`cb0457c`](https://github.com/joe-byounghern-kim/zusound/commit/cb0457cd3987040638bc6ca2e61a51ed66530a10) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Honor bundler-replaced `process.env.NODE_ENV` when choosing default audio enablement, even in browsers without a `process` global. Preserve safe fallback detection when no replacement is available.
- Updated dependencies [[`ebf6d05`](https://github.com/joe-byounghern-kim/zusound/commit/ebf6d051e654f0e11b452139265cfeb95521d7b6)]:
  - @zusound/core@0.4.0

## 0.3.2

### Patch Changes

- Fix installable agent skills: self-contained links, Claude Code bridge layout, Zustand 4.1–4.4 guidance, React/Next.js recipes, and stronger skill validation. No runtime API changes.

## 0.3.1

### Patch Changes

- Simplify onboarding with shorter READMEs and one current API reference. Remove migration guides and replace the demo with immediate, opt-in sound, focused Zustand examples, accurate change history, and copyable current settings. Add real-browser acceptance checks before demo deployment. No public runtime API changes.

## 0.3.0

### Minor Changes

- [`d85f014`](https://github.com/joe-byounghern-kim/zusound/commit/d85f014f483b0228a604f626d6d3d82f5e02501e) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Improve typed Zustand middleware composition and cleanup, bound debounced change retention, and isolate diagnostic callback failures. Refresh integration documentation and agent Skills with validated examples and explicit lifecycle guidance.

  TypeScript migration: use curried `create<State>()(...)` or `createStore<State>()(...)` when specifying the state type, and infer the return type of `zusound(initializer)` instead of annotating it as `StateCreator<State, [], []>`. The wrapped initializer now carries the output mutator for the existing `zusoundCleanup()` method. Runtime exports, options, defaults, and the Zustand `>=4 <6` peer range are unchanged.

  Zustand 4.0 consumers should follow the documented default-factory imports and outermost-`zusound` composition examples. Its older declaration metadata differs from Zustand 4.5 and 5. The compatibility matrix checks genuine version-specific factories and both package declaration entry points without disabling strict declaration checking.

## 0.2.5

### Patch Changes

- [#70](https://github.com/joe-byounghern-kim/zusound/pull/70) [`dcda2f0`](https://github.com/joe-byounghern-kim/zusound/commit/dcda2f0179b0b75bd49cee5776b1f668bb789c0e) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Modernize package export metadata, compatibility validation, and demo and release infrastructure while preserving the public API and supported Zustand range.

## 0.2.4

### Patch Changes

- Automated release from main merge (f6bdf79).

## 0.2.3

### Patch Changes

- Restore direct `store.subscribe(zusound)` compatibility while keeping safer queued playback cleanup behavior.

## 0.2.2

### Patch Changes

- [#61](https://github.com/joe-byounghern-kim/zusound/pull/61) [`241243f`](https://github.com/joe-byounghern-kim/zusound/commit/241243f4f38bedf7b3eb915c445fbe56070daee5) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - update docs

## 0.2.1

### Patch Changes

- updated docs

## 0.2.0

### Minor Changes

- Add first-class subscriber support with `store.subscribe(zusound)` and `createZusound(options?)`, including lifecycle-safe cleanup via `instance.cleanup()`.

  Improve release and reliability ergonomics by forwarding middleware `onError`, consolidating change emission paths, tightening value-type handling in diffing, and adding coverage-gated CI/release automation.
