# This fork

This repository is a fork of [agentjido/jido_action](https://github.com/agentjido/jido_action). It has two long-lived branches:

- `main` mirrors upstream's `main` untouched. It carries no commit of ours and is only ever fast-forwarded from agentjido/jido_action, by `.github/workflows/svge-sync-upstream-main.yml` (daily, or by hand). Upstream's workflows are disabled on this fork; only the sync runs.
- `svge-main`, the default branch, is upstream's release tag `v2.4.0` (the jido_action that Jido 2.4.0 resolves with) plus the change below, as small commits on top. Projects that use this fork pin a commit on `svge-main`.

A change offered upstream goes in a pull request from a topic branch cut from upstream's `main`.

## The changes

Four commits on `Jido.Tools.LuaEval`, for running Lua that someone else wrote:

- **feat(lua_eval): add max_instructions and sandboxed_paths options.** `max_instructions` caps the VM instructions a single evaluation executes (Lua.ex 1.0.0-rc.3 or later), so a runaway script stops with "instruction budget exceeded" independently of the wall-clock timeout. `sandboxed_paths` sandboxes further paths on top of Lua.ex's defaults, which leave `os.time`, `os.date`, `os.clock`, the `debug` table and `collectgarbage` reachable.
- **fix(lua_eval): count large strings in the heap limit.** Large strings live outside the process heap, so `max_heap_bytes` did not see them; the heap limit now sets `include_shared_binaries` where the runtime supports it.
- **feat(lua_eval): add a max_string_bytes option.** Caps any single string the VM builds (`string.rep`, `..`) before it is allocated.
- **feat(lua_eval): continue a run in a returned state.** `return_state: true` returns the Lua state after the run, under `state`; passing it back as `state` continues in it, so a caller can keep a session whose globals carry from one run to the next. Everything earlier runs set or injected carries over. Every `max_*` limit of the run is put on the given state, `globals` are injected again, and the heap and timeout limits hold as for any run. A state records the sandbox it was made with: a run whose sandbox is narrower (unsafe libs off where the state had them on, or a sandboxed path the state's did not have) refuses it, since what an earlier run reached cannot be taken back; a state this action did not return is refused too. For code that embeds the action, never a parameter offered to a model.

All three are offered upstream from the topic branch `feat/lua-eval-limits`. Once upstream takes them, the fork can drop them and follow upstream.

## Moving to a later upstream point

```sh
git remote add upstream https://github.com/agentjido/jido_action.git   # once
git fetch upstream --tags
git switch svge-main
git rebase <new upstream release tag or commit>
mix deps.get
mix test test/jido_tools/lua_eval_test.exs
mix test
```

The rebased `svge-main` is force-pushed once its tests pass. Before that, tag the old head (for example `svge-2026-12-02`), so a project that pins it can still fetch it until the project moves its pin.
