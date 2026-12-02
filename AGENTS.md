# PartySharkBingo development

Use the installed Retail client's BlizzardInterfaceCode and BlizzardInterfaceArt
exports for WoW API and UI research. Follow the `wow-blizzard-ref` skill. If an
export is missing, stale or of unknown build, ask in plain chat for a refresh
before drawing build-dependent conclusions. Compare remote UI sources only on
explicit request and identify both builds.

## Lua style

Use StyLua 2.5.2 and Selene 0.31.0. Write Lua 5.1 with four spaces, UTF-8, LF,
and a final newline. Use the 80-column wrapping guide and separate logical
blocks with blank lines. Keep nonempty functions, loops and multi-branch
conditionals multiline. Short, single-branch conditionals may stay on one line.
Review any new `wow.yml` global against the client or the addon that defines it.

Run these checks from the addon root. Use `stylua --verify .` to apply formatting.

```powershell
stylua --check .
selene .
git diff --check
```

LibStub and CallbackHandler are vendored. LibPopupSlider has its own Selene
environment. Initialize it with `git submodule update --init` and run its checks
from `libs/LibPopupSlider-1.0` when updating the pin.

```powershell
stylua --check .
selene .
lua tests/test_lib_popup_slider.lua
```

Keep the submodule commit and `.pkgmeta` tag on the same upstream release. Run
the library's `tests/test_mixed_versions.lua` against the previous embed when
updating it. Check Lua 5.1 syntax and resolve the TOC and XML includes before
testing in game.
