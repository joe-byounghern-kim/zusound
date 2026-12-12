# @zusound/core

## 0.4.0

### Minor Changes

- [#151](https://github.com/joe-byounghern-kim/zusound/pull/151) [`ebf6d05`](https://github.com/joe-byounghern-kim/zusound/commit/ebf6d051e654f0e11b452139265cfeb95521d7b6) Thanks [@joe-byounghern-kim](https://github.com/joe-byounghern-kim)! - Split the diffing and Web Audio engine into the new framework-agnostic `@zusound/core` package. `createSonifier()` returns a sonifier with `update(current, prev)`, `play(changes)`, and `dispose()`, and `detectChanges()` exposes the top-level change detector. `zusound` now depends on `@zusound/core` and keeps its existing middleware and subscriber API, options, and types. Subscriber-mode instances now read their options once, on the first enabled update, matching middleware mode; mutating the options object passed to `createZusound()` afterwards no longer changes playback. Enablement is still re-resolved on every subscriber call.
