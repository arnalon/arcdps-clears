# arcdps clears — continued

**This is a modified copy of someone else's work.**

The addon is [**gw2scratch/arcdps-clears**](https://github.com/gw2scratch/arcdps-clears) by
[Sejsel / GW2 Scratch](https://github.com/gw2scratch). All design and essentially all of the code
is theirs. This repository is an unofficial fork that exists for one reason: to rebuild it against
the Dear ImGui version current arcdps requires. It is **not affiliated with or endorsed by the
original authors**.

Original project: https://github.com/gw2scratch/arcdps-clears
Original license: MIT, Copyright (c) 2021 GW2 Scratch — retained unchanged in [LICENSE](LICENSE).

If upstream ever resumes, use theirs instead of this.

## Why this fork exists

On **2026-05-07** arcdps updated its bundled Dear ImGui from 1.80 to 1.92.7. arcdps ignores the UI
callbacks of any addon reporting a different ImGui version, so the original 1.0.0 still loads but
never draws its window:

```
warning: ignoring ui callbacks for "arcdps_clears.dll", imgui version mismatch: 18000 != 19270
```

Upstream has had no commits since January 2023. **Prebuilt DLL: [Releases](../../releases)** — no
need to build anything.

## What was changed

- Rebuilt against Dear ImGui 1.92.7 (via forks of [imgui-rs](https://github.com/arnalon/imgui-rs)
  and [Zerthox/arcdps-rs](https://github.com/arnalon/arcdps-rs)); the UI code was migrated to the
  current imgui-rs API.
- Reports the ImGui version it was actually compiled with, instead of a hardcoded one.
- Friend-state requests back off when the backend is unreachable, instead of retrying every 10
  seconds forever.
- No features were added or removed.

## What does not work

- **The Friends feature.** It needs `clears.gw2scratch.com`, which now serves a certificate for an
  unrelated host, so every request fails. This fork cannot fix that without a replacement backend.
- **The built-in update checker**, which points at the original release feed and will never offer
  anything newer than 1.0.0. Watch this repository for releases instead.

---

*Everything below this line is the original README. Only the CI badge has been
repointed at this fork; the text is untouched.*

[![Build and test](https://img.shields.io/github/actions/workflow/status/arnalon/arcdps-clears-continued/build-and-test.yml?logo=github)](https://github.com/arnalon/arcdps-clears-continued/actions/workflows/build-and-test.yml)
[![Website](https://img.shields.io/website?down_message=gw2scratch.com&up_message=gw2scratch.com&url=https%3A%2F%2Fgw2scratch.com)](https://gw2scratch.com/tools/arcdps-clears)
[![Discord](https://img.shields.io/discord/543804828808249374?label=discord&logo=discord&logoColor=white&)](https://discord.gg/rNXRS6ZkYe)

# arcdps clears
A plugin for arcdps which adds a window for quickly checking your current weekly clears in the game.

This plugin uses the official Guild Wars 2 API to get the clear data, you will need an [API key](https://wiki.guildwars2.com/wiki/API:API_key) (with access to *account* and *progression*).

The plugin uses no actual arcdps combat data, so it is the same as your typical overlay program – no need to worry about breaking any rules.

## Screenshots
[![Ingame screenshot](https://i.imgur.com/mLdc74W.png)](https://gw2scratch.com/tools/arcdps-clears)
[![Friends](https://i.imgur.com/2X3XWZs.png)](https://gw2scratch.com/tools/arcdps-clears)


## Features

- Shows raid clears for your account(s) within the game.
- Shows raid clears of friends if they also use the addon.
- Offers multiple table styles and many other configuration options

### Currently not supported

- non-raid content (sorry, no dungeons or world bosses yet!)
- weekly CM achievement – currently impossible due to [API limitations](https://github.com/gw2-api/issues/issues/2)

## Usage

An [user guide](https://guides.gw2scratch.com/clears/) is available,
with installation steps and descriptions of how to use the plugin.

## Translations

You can make a custom translation for the text and the short boss names, should they not be to your liking.

To do so, create an `arcdps_lang_clears.json` file in the `addons/arcdps` directory (next to `arcdps.log`, `settings_clears.json` and others).
You should use the [default translation](translations/arcdps_lang_clears.json) as a base.

If you make a translation to a different language, let us know, we will feature it here.

## Contributing

Please let me know before considering contributing any changes. I have plans for certain features that
are pretty complex and may be completely incompatible with what you want to change.

Feature requests and bug reports are welcome!
