# Codex task: make UnhobbleX work in Alice: Madness Returns on Bazzite

## THE ONLY GOAL

Successfully implement and verify UnhobbleX in the user's installed **Alice: Madness Returns** game on **Bazzite Linux**, running the Windows game through Steam Proton or the existing Wine/Lutris/EA prefix. Do not spend effort on unrelated games, tuning, UI redesign, performance tweaks, packaging, generic cleanup, or new features.

## Repository baseline

This branch is based on upstream `darknetcs/UnhobbleX` branch `linux-panel` at commit `7b83da0e68a6dd1433e693f1604d89f1f240e284`. Preserve its Linux port and existing safeguards.

Relevant files:
- `tools/linux/unhobblex_linux/installer.py`: supported-game table, discovery, supported PhysX build checks, install/remove and Alice effects configuration.
- `tools/linux/unhobblex_linux/steam.py`: Steam library, app manifest, Proton prefix discovery, process detection.
- `tools/linux/unhobblex_linux/prefix.py`: Wine prefix path mapping.
- `tools/linux/unhobblex_linux/paths.py`: loader and bundle lookup.
- `tools/linux/unhobblex_linux/app.py`: CLI `--list`, `--plan`, `--install`, `--remove`, `--effects`, `--threads`.
- `tools/linux/tests/test_discovery.py`: existing synthetic discovery tests.
- `loader/physx_loader.c`, `loader/par_ctl.h`: loader and Linux/Proton shared-memory live-control protocol.
- `README.md`, `DEVELOPMENT.md`: public support statement and implementation notes.

## Existing Alice support — do not reinvent it

The Linux branch already contains this Alice definition in `installer.py`:

```python
GameDef(
    "Alice: Madness Returns",
    "Alice Madness Returns",
    "Game/Alice2/Binaries/Win32/PhysXLocal",
    "AliceMadnessReturns.exe",
    19680,
    local_core=True,
    below=True,
    effects="ink and shards"
)
```

The expected Alice PhysX core identity is:
- `CORE_ALICE = 3567104`
- `CORE_ALICE_CRC = 0xC5BC4653`

The game has its loader in `Game/Alice2/Binaries/Win32/PhysXLocal`, while the game executable and PhysX DLL search location may be in the parent `Win32` directory. The `below=True` behavior exists for this layout. Inspect its actual use in `_candidates`, `_root_of`, `_is_game_dir`, `GameDef.exe_dir`, `install_plan`, `install`, `remove`, and runtime loader path logic before changing anything.

The README currently says Alice: Madness Returns (EA app / Lutris) works under Proton after manual loader copying, but explicitly says Steam install is not tested. Do not upgrade this claim until the user-relevant Steam/Proton setup has been tested.

## Work sequence — focused, no broad exploration

1. Read the Alice-specific paths in the files above and trace the complete actual install and remove flow. Check the original upstream code and recent branch commits where useful. Do not reread unrelated game implementations.
2. Write focused regression tests using temporary fixture directories only. Cover:
   - discovery of Steam app ID 19680 with its Proton prefix;
   - discovery of the actual Alice executable and nested `PhysXLocal` folder;
   - validation of the expected PhysXCore DLL size/CRC and safe rejection of unknown builds;
   - dry-run plan paths and exact target directories;
   - backup of the original loader and preservation of other PhysX files/mods;
   - install of the correct 32-bit Windows `PhysXLoader.dll` in the exact directory the game resolves first;
   - remove restoring the original loader byte-for-byte, or removing only the loader UnhobbleX itself added;
   - no writes while Alice is running;
   - idempotent install/update/remove;
   - settings path mapping for `Documents/My Games/Alice Madness Returns/AliceGame/Config/AliceEngine.ini` and backup behavior before changing effects.
3. Fix only defects that prevent the above flow from working. Do not change loader protocol offsets unless you prove a defect and update every matching definition in sync.
4. Ensure the loader supplied to the Linux panel is the actual x86 Windows DLL built from this repo, includes the expected marker, and is found by `loader_path()`. The Linux panel is native Python/GTK; the game-side loader must remain a Windows PE DLL executed by Proton/Wine. Do not try to build a native Linux .so.
5. Check the built DLL architecture and marker; check the PhysXCore recognized identity. If the required binary cannot be built in this environment, explicitly report that blocker and provide the exact Bazzite build command, not a fictional successful build.
6. Run targeted Linux unit tests: from `tools/linux`, `python3 -B -m unittest discover -s tests`. Run relevant loader build/static checks if toolchain is present.
7. Update README support wording only to distinguish proven support from untested cases. Do not claim real game runtime verification unless it was performed.

## Runtime verification — the acceptance test

On the user's actual Bazzite installation and actual Alice prefix:
- `tools/linux/unhobblex --list` identifies exactly the correct Alice copy, its store, game folder, Proton/Wine prefix and recognized PhysX core.
- `tools/linux/unhobblex --plan 19680` reports the precise files and paths it will touch, with no unrelated edits.
- The install completes while Alice is closed, backs up the stock loader, leaves PhysXCore and other game/mod files intact, and sets up the expected loader.
- Start Alice normally through its launcher/Steam. The UnhobbleX live monitor detects the process and connects to the game-side control block.
- In an ink/shard-heavy scene, select UnhobbleX mode. The monitor must report the hook recognized and at least one confirmed parallel physics step (not merely a connected panel or a loader file present). Confirm the mode persists and that the game remains playable.
- Close Alice and verify cleanup/rollback. Remove must restore the original state.

**Success means the actual Alice process reports recognized UnhobbleX hooks and confirmed parallel PhysX work in a real ink/shard scene under Proton.** A passing unit test, opening the panel, copying a DLL, or detecting the process alone is not success.

## Hard constraints

- One goal only: working Alice: Madness Returns integration on Bazzite/Proton.
- No speculative patching of unknown PhysX builds. Unknown signatures must remain untouched.
- Never overwrite an existing user mod or unrelated DLL silently. Back up before any file mutation; fail closed if backup state is ambiguous.
- Do not require root or system-wide PhysX installation.
- Preserve an exact reversible removal path.
- Do not invent the user's install path. Discover it from Steam libraries / appmanifest / Proton prefix, and only ask the user to provide the missing actual path if discovery genuinely fails.
- Keep the implementation focused and low-dependency. No unrelated GPU tuning, frame generation, overlays beyond existing UnhobbleX behavior, or changes to Bazzite itself.

## Final report

Report only:
1. exact changed files and what Alice-specific defect each fixes;
2. tests/build checks actually run and their outcomes;
3. exact install/launch/verification commands for the user's detected copy;
4. what remains unverified, especially Steam versus EA/Lutris path;
5. the precise real-game evidence required to call the task successful.

Do not state “working” until the runtime acceptance test above passes.