# About this fork

Reality Adventures' copy of the UE LLM Toolkit, with the fixes we made while using it in our projects (UE 5.7, 5.8 and 5.9 on macOS).

- **Upstream:** [ColtonWilley/ue-llm-toolkit](https://github.com/ColtonWilley/ue-llm-toolkit), which is itself forked from [Natfii/UnrealClaude](https://github.com/Natfii/UnrealClaude) by Natali Caggiano.
- **Base:** upstream `main` at `9f6a0f7` (2026-04-02, "restore UE 5.6 support"), the last upstream commit as of 2026-11-25. Upstream's own history is kept unchanged below our commits. Open upstream PRs are only in here when listed below.
- **Licence:** MIT. Keep `LICENSE` and `Plugin/UELLMToolkit/LICENSE` with their copyright lines when copying the plugin anywhere.
- **Mac setup:** [docs/mac-setup.md](docs/mac-setup.md).

## Our changes

One commit each, on top of `9f6a0f7`.

| Change | Files | Tested |
|---|---|---|
| Plugin allows Mac; `EngineVersion` is 5.7.0 | `UELLMToolkit.uplugin` | Built and running in the Mac editor since April 2026 |
| Upstream PR [#14](https://github.com/ColtonWilley/ue-llm-toolkit/pull/14) by Torsten Raudssus, still open upstream: drop `EngineVersion`, so no "designed for build ..." prompt on other engine versions and no silent skip under `-unattended`. Cherry-picked with its author; it conflicted with the row above and keeps our Mac entries | `UELLMToolkit.uplugin` | JSON checked; the engine treats an empty `EngineVersion` as compatible (`FPluginManager::IsPluginCompatible`). Not yet loaded in an editor. On 5.7.x launcher builds `"5.7.0"` gave no prompt either |
| Skip MCP server startup in commandlets (cook, resave), which failed on the editor's port and made UAT report a good cook as failed | `UnrealClaudeModule.cpp` | In our builds since August 2026 |
| `blueprint_modify` finds collapsed graphs by name (falls back to `GetAllGraphs`; refuses duplicate names) | `BlueprintGraphEditor.cpp` | Used on a collapsed graph. The duplicate-name error and macro graphs untried |
| `blueprint_modify` can add a Get node for a component added in the Blueprint | `BlueprintGraphEditor.cpp` | Used in a project |
| `ue-tool.sh save` reports a failed or timed-out request, so `close` stops instead of shutting down unsaved | `Scripts/ue-tool.sh` | Tested on a Mac against fake processes and a stub plugin |
| `ue-tool.sh` `status`, `close`, `restart`, `launch` work on macOS; Windows unchanged | `Scripts/ue-tool.sh` | Same. A real editor shutdown and relaunch through the script hasn't been run |
| MCP bridge: `package-lock.json` matches `package.json`, so `npm ci` works; the unused vitest dev deps are gone | `Resources/mcp-bridge/package*.json` | `npm ci` in an empty folder installs the same 90 packages as a working install |
| Mac clipboard image paste: read PNG or TIFF from `NSPasteboard` (there was no Mac branch) | `ClipboardImageUtils.cpp` | Used with UE 5.8 in a project since July 2026; built with 5.9 |
| `ue-tool.sh` finds the editor for the `.uproject`'s `EngineAssociation` (then 5.7), not only 5.7 | `Scripts/ue-tool.sh` | `find_editor` run with macOS bash 3.2 against 5.8 and 5.9 projects |
| UE 5.9 build: format arguments match their specifiers (`GFrameNumber` as `uint64` for `%llu`, `RoundToInt` as `int32` for `%d`); 5.9 checks these at compile time | `PIESequenceRunner.cpp`, `MCPTool_GameplayDebug.cpp`, `MCPTool_Niagara.cpp` | Built with UE 5.9.0 on macOS (Xcode 26.3). Remaining warnings are deprecations |
| This file, the Mac setup guide and a pointer at the top of `README.md` | docs | |

Tried and dropped: a `Comment` node type for `blueprint_modify`. The tool stores each node's ID in that node's comment as `MCP_ID:<id>`, so a comment box would lose its text.

## Updating from upstream

A fresh clone has no `upstream` remote yet:

```bash
git remote add upstream https://github.com/ColtonWilley/ue-llm-toolkit.git
git fetch upstream
git merge upstream/main
```

Expect conflicts in `UELLMToolkit.uplugin` (engine version and platform lists) and in the bridge's `package.json` / `package-lock.json`. After a merge, rebuild the plugin in a project and check `curl -s http://127.0.0.1:3000/mcp/status` before using it on a live project.

## Using it in a project

Add the whole repo as a git submodule in the project's `Plugins/` folder:

```bash
git submodule add https://github.com/reality-adventures-as/ue-llm-toolkit.git Plugins/UELLMToolkit
git config -f .gitmodules submodule.Plugins/UELLMToolkit.branch main
cd Plugins/UELLMToolkit/Plugin/UELLMToolkit/Resources/mcp-bridge && npm ci
```

- **Where the plugin ends up:** `Plugins/UELLMToolkit/Plugin/UELLMToolkit/`. UE and UBT search `Plugins/` recursively and stop at the first `.uplugin`, so the extra level is fine.
- **Ignored files:** this repo's `.gitignore` covers the plugin's `Binaries/` and `Intermediate/` and the bridge's `node_modules/`, so the submodule stays clean after a build.
- **`ue-tool.sh`:** it can run from `Plugins/UELLMToolkit/Scripts/`. For `Scripts/ue-tool.sh` in the project, use a small wrapper that `exec`s it.
- **Editing the plugin from the project:** the submodule's HEAD is detached after `git submodule update`, so `git switch main` before editing. Commit and push here first, then commit the new submodule pointer in the project. A pointer to an unpushed commit breaks other clones.
- **Other clones of the project:** after the pull that turns a plain copy into the submodule, delete the leftover plugin folder (old `Binaries`/`Intermediate` block the checkout), then `git submodule update --init`, `npm ci` and rebuild.
