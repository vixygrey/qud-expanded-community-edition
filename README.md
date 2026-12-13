# Qud Expanded Community Edition

A community-maintained fork of **[Caves of Qud Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=1134036260)** by **Mura**.

## Development of new features or reworks on pause while we see how the Diaspora DLC expands and what it adds. Bugs will still be addressed so please feel free to submit Issues!

**On the Steam Workshop:** [Qud Expanded Community Edition](https://steamcommunity.com/sharedfiles/filedetails/?id=3785441196) ·
**Not on Steam?** [Download the latest release](https://github.com/vixygrey/qud-expanded-community-edition/releases/latest)

I publish this as a **separate mod**. It doesn't replace, modify, or take over the original, which
is still Mura's and still available.

> **Development note:** I, VixyGrey, do use AI to help me with development and documentation
> tasks.

---

## Credits

This mod exists because of other people's work, so I'd rather you saw that before anything else.

| Who | What |
|---|---|
| **Mura** (`@mura_raven`) | Created Caves of Qud Expanded and spent years on it. This fork is their mod, continued. |
| **Noble Lark** (a.k.a. **chirps**) | All 18 psionic subtype sprites. |
| **Scrolldier** (a.k.a. Parzival) | Taught Mura to mod Caves of Qud. |
| **Arendeth** | Population table fixes. |
| **Tyrir** | Bug reports, including the 2.2 typo batch. |
| **Crow** | Helped with bug fixes on the original. |

### Contributors to this fork

| Who | What |
|---|---|
| **[Jah-yee](https://github.com/Jah-yee)** | Fixed the `<stag>` typos that stopped the advanced hoversled floating and the sphere of negative weight registering as a trinket. This project's first outside contribution. |

Mura opened the mod to the community with one condition: *give credit where due, which includes
Noble Lark for the subclass sprites*. I treat that as permanent, and the build fails if
`manifest.json` stops naming Mura. Provenance and the full grant are in
[`docs/PERMISSION.md`](docs/PERMISSION.md).

---

## What it does

- **Psionic Adept**, a third genotype for players who would rather find their build than plan it.
  It has no mutations and the fewest stat points in the game, and the most skill points per level of
  anyone; its power comes from uncraftable psionic chips recovered from ancient mnemonic caskets,
  chest special contents and loose artifact loot. A True Kin saves up for the implant it wants.
  An Adept wears what it finds. 18 subtypes,
  split between casters and martial guardians.
- **144 psionic chips**, implantable chips granting real, working mutations to genotypes that
  cannot mutate. Every one of them can be found.
- **Complete weapon and armor families**, bronze through zetachrome, one- and two-handed, with
  consistent stats, tiers and prices.
- **New weapon classes**: katanas, rapiers, halberds, greataxes, greatswords, war hammers,
  wristblades, and the two-handed finesse lines: glaives, spears and quarterstaves.
- **Skill and economy retuning**, and a home base building in Joppa.

**Two places to read more, and they don't overlap.** The
[wiki](https://github.com/vixygrey/qud-expanded-community-edition/wiki) covers how the mod *plays*:
builds, synergies, opening strategy, what each system is for. [`docs/FEATURES.md`](docs/FEATURES.md)
is the complete reference and the authoritative source for every figure: tiers, weights, prices, drop
rates, stat modifiers, option defaults.

### You can turn most of it off

Thirty-eight options, in Qud's own options menu under **Mods**. If you want the weapons and armor but not
the chip economy, or vanilla's skill requirements back, or the Joppa building left alone, you can
have that. Nobody should need to swallow the whole mod to get one part of it.

**When a change takes effect varies, and it's the part people get caught by:**

- **Immediately**: psionic chips leave or rejoin artifact loot, and skill point costs change.
  Ancient mnemonic caskets follow the chip option only when a qualifying ruin is first generated;
  existing caskets stay and old zones are not backfilled. Hit points and skill points per level
  apply from your next level.
- **On restart**: the eased skill requirements. Qud builds each power's requirement list once per
  session.
- **On a new character**: mutation points, starting skills, starting reputation, both Chip
  Interface options, the Joppa building. These are read at character creation or baked into the
  save.

[`docs/FEATURES.md`](docs/FEATURES.md) §13 lists every option, its default and its scope. That
document is also the complete reference for the mod itself: every system, all 529 new blueprints and
285 vanilla merges.

## Requires a new character

Some identifiers changed during the fork, and Qud writes those into save files, so **start a new
character with this mod enabled.** Saves from the original mod won't work.

---

## Compatibility with the other Expanded mods

> ⚠️ **Do not enable this and the original *Caves of Qud Expanded* at the same time.** Pick one.

This fork is a continuation of Mura's mod, so it defines the same things the original does: **36 C#
types with the same names in the same namespace**, one per psionic chip part. Qud reports that as
`==== TYPE CONFLICTS DETECTED ====` and the result is undefined: whichever loads first wins, and you
may get either mod's version of any given part. It isn't a bug in either mod, it's what a fork *is*.
Saves don't carry across either, as above.

The other two mods in the family:

| Mod | | |
|---|---|---|
| **Caves of Qud Expanded** (Mura's original) | ❌ | Same 36 types in `XRL.World.Parts`, so enable one or the other |
| **Caves of Qud Expanded — The Grand Bazaar** | ❌ | Its content is in this fork now, so enable one or the other |
| **Caves of Qud Expanded — Experience Curve Beta** | ✅ | No shared record or type, and its own script cannot run at all |

**The Bazaar's tick went red, and it is this fork's doing.** Its two merchants, their tents and its
merchant retuning are part of this mod now, behind the *Six Day Stilt* option, so running both
declares `Raven_Smithy` and `Raven_WaterMerchant` twice and merges the same merchant tables twice
over. That is not a defect in Mura's mod; it is what absorbing content means, and the honest thing is
to say so on the page rather than leave a tick that was true last release. Pick one.

Its tent-layout script is a separate matter and was never running for anybody. See
`docs/FEATURES.md` §53.1.

**The Experience Curve needs a longer answer than it used to.** It ships no XML at all, and its one
class is called `XRL.World.Parts.Experience`, vanilla's own name. That is why it does nothing: type
resolution reaches vanilla's type first, so the sub-mod's C# has been inert since the day it shipped,
for everyone, whatever else is installed. #775 has the measurement. This fork now has its own
experience curve, off by default, in a separately named part, so the two still share no type and no
record and the tick stands, but enabling the sub-mod alongside adds nothing, because it adds nothing
on its own either.

That is a record-level comparison rather than a play-test of every combination, which is the honest
limit of the claim. If you hit something anyway, please [file an
issue](https://github.com/vixygrey/qud-expanded-community-edition/issues). That's the compatibility
promise this fork is built on, and I'd want to know.

---

## Installing

**On Steam.** [subscribe on the Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3785441196)
and enable the mod in Qud's mod menu. Updates arrive on their own.

**On GOG, itch, or Linux without Steam.** The Workshop isn't available to you, so take the zip
from the [latest release](https://github.com/vixygrey/qud-expanded-community-edition/releases/latest).
It contains the mod and nothing else, no development tooling, and unzips to a single
`QudExpandedCommunityEdition/` folder. Drop that folder into Qud's Mods directory:

| Platform | Path |
|---|---|
| macOS | `~/Library/Application Support/com.FreeholdGames.CavesOfQud/Mods/` |
| Windows | `%USERPROFILE%\AppData\LocalLow\Freehold Games\CavesOfQud\Mods\` |
| Linux | `~/.config/unity3d/Freehold Games/CavesOfQud/Mods/` |

The folder is right when `Mods/QudExpandedCommunityEdition/manifest.json` exists. Then enable the
mod in Qud's mod menu. Updating means replacing the folder, so watch the releases page, or the
[changelog](CHANGELOG.md), which says what changed and why.

**From a clone.** Copy this repository's `mod/` directory in as above. Only `mod/` is the mod;
everything else here is development tooling and never reaches subscribers.

---

## Contributing

I'd be glad of the help, and I credit every outside contribution by name in the pull request that
merges it. You shouldn't have to ask. [`CONTRIBUTING.md`](CONTRIBUTING.md) is the full guide, and
[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) applies to me as much as to anyone.

The rules I maintain this fork under are in [`docs/CHARTER.md`](docs/CHARTER.md). Six of them,
covering compatibility, causality, credit, developer experience, safety, and configurability. I mean
them as constraints rather than aspirations, and most are mechanically enforced.

[`docs/LESSONS.md`](docs/LESSONS.md) collects the traps I've hit, mostly about Qud itself. Worth a
skim before a first change.

[`docs/STYLEGUIDE.md`](docs/STYLEGUIDE.md) covers naming, layout, and formatting. **Read §1 before
renaming anything**, because several conventions look like mess and are load-bearing identifiers, and
breaking one fails silently with no error anywhere.

### There is no build step

Qud loads the XML in `mod/` directly. You need no toolchain to contribute.

### Validation

One command, and nothing to install beyond Python 3:

```bash
python3 tools/validate_mod.py
```

It checks XML and JSON well-formedness, blueprint reachability, `Load="Merge"` discipline on every
vanilla record, C# part resolution, part attributes against the members that back them, the
Workshop upload target, and the manifest's credit field.
It also enforces charter rule 5 against `mod/Scripting/`: no file I/O, network, reflection,
shelling out, external assemblies or Harmony. It also flags any instance field on a `[Serializable]`
type, since that layout is written into every player save.
The same checks run in CI on every pull request.

After a Caves of Qud update, run these two as well:

```bash
python3 tools/check_vanilla_drift.py
```

It compares the mod against your installed copy of the game and catches the two failure modes that
are otherwise completely silent: a `Load="Merge"` whose vanilla target no longer exists, and the
custom anatomies drifting from vanilla's `Humanoid`.

```bash
python3 tools/snapshot_qud_api.py
```

It regenerates `tools/qud-api.json`, the committed list of the part and blueprint names the game
uses. That snapshot is what lets `validate_mod.py` check part names and blueprint references **in
CI**, where there is no game to read, so the answer is committed rather than computed on demand.

Most of it comes from the plain-text XML the game ships. The exception is the `members` map,
which member names each part class will actually accept, because that exists only inside
`Assembly-CSharp.dll`. `tools/dump_part_members.cs` reads it out of the assembly's *metadata*
using the in-box `System.Reflection.Metadata`: nothing is decompiled, nothing is executed, no
package is restored, and what comes back is identifiers. That step needs the .NET SDK, the same
one the C# pre-commit hook uses. The part list comes from that assembly too, via `--assembly`,
which needs [`ilspycmd`](https://github.com/icsharpcode/ILSpy). That is 1605 names against the 949 vanilla's
own XML happens to use, because vanilla declares far more parts than it uses. **That flag is not
optional**: the committed snapshot is built with it, so it is what reproduces it. Regenerating
without it is refused rather than silently narrowing the file.

The snapshot records the Steam build it came from, and `--check` compares it against what is
installed without writing anything. It runs as a pre-commit hook, on every commit rather than on a
file pattern, because what it catches is a Qud update, which correlates with nothing in a diff.
Where the game, the SDK or `ilspycmd` is missing it skips loudly and passes, so a contributor
without them is not blocked by a hook they cannot satisfy; a stale snapshot always fails. A stale
one otherwise surfaces as a false positive on a newly added vanilla name, which is loud; that is the
intended failure direction, since silence is the thing these checks exist to catch.

After changing which checks are required to merge, run:

```bash
python3 tools/check_docs.py --ruleset
```

It compares `tools/required-checks.json` against what GitHub actually enforces. That file is the
in-repository copy of the ruleset, so the intent is reviewable in a pull request rather than
visible only to whoever can open the settings page, and `check_docs.py` uses it in CI to verify
both the documented count and that every CI job is either required or deliberately not. The one
thing it cannot check on its own is whether GitHub still agrees, which is what this command is
for. It needs `gh` and a network, so it is deliberately not part of the normal run.

### Installing it to play, and to publish

The directory Qud loads a mod from is the same one the Workshop uploader publishes from, which
puts testing and releasing in direct conflict. `tools/sync_mod.py` resolves it by making the two
builds tell themselves apart rather than asking you to remember which is which:

```bash
python3 tools/sync_mod.py --dev       # whatever branch you're on
python3 tools/sync_mod.py --publish   # main only, validated first
```

**A dev build has its `WorkshopId` removed**, and that key is the only thing binding an upload to
the published item. Without it the uploader treats the mod as unpublished and offers *"Create
Workshop Id for Mod…"* rather than overwriting anything. So experimental content **cannot** reach
the live page, whatever branch it came from. Its `manifest.json` title also gains a `(dev)` suffix,
so the in-game mod list says which build is loaded.

`--publish` refuses unless you're on `main`, the tree is clean, and local `main` is level with
`origin/main`. Publishing an unpulled `main` ships a state you haven't seen. It runs
`validate_mod.py` first and copies nothing if that fails. Both modes refuse a destination that
isn't empty and doesn't carry this mod's own `manifest.json` id, so a mistyped `--dest` can't
delete somebody else's mod.

Restart Qud after either: it reads the XML at load, so a running session still holds the previous
blueprints. And note the failure mode this exists to prevent: a wish for a blueprint that isn't
loaded doesn't fail, it hands you the nearest one that does.

### Regenerating the Workshop preview image

`mod/preview.png` is committed, so you only need this if you're changing it:

```bash
python3 tools/build_preview.py
```

The image is **original work**, a stratigraphic cross-section in Caves of Qud's own eighteen fixed
colours, on its own 16×24 character cell. It is not derived from Mura's logo, which the preview used
to composite onto; Mura is credited in the image itself, in `manifest.json`, and here. The reasoning
behind the design is in [`docs/PREVIEW_DESIGN.md`](docs/PREVIEW_DESIGN.md), so the next person to
change it inherits the intent rather than guessing at it.

Unlike the validators it needs Pillow, so it stays out of the validation gate and doesn't run in CI.
`tools/validate_mod.py` is Python-stdlib-only precisely so every contributor can run it. It also
needs GeistMono; set `QUD_PREVIEW_FONTS` if it isn't where the script looks. Every size and interval
lives in the script rather than in someone's image editor. To inspect the size the mod manager
actually displays without placing a disposable file in the Workshop upload root, request a proof
outside `mod/`:

```bash
python3 tools/build_preview.py --proof /tmp/qud-expanded-preview-128.png
```

### Local hooks, worth installing

```bash
pre-commit install --install-hooks
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

The hooks overlap with CI and add Qud-aware local gates, so most failures arrive before a round trip.
CI alone also runs the Python type check and complete tooling suite. One hook CI **cannot** run,
`no-commit-to-main`, refuses a commit on `main` before it exists. By the time CI sees such a commit
it has already been made, and the server-side ruleset can only reject the push afterwards. It runs
at `pre-commit` only, because pushes are the ruleset's business, and asking this question at
`pre-push` refused release tags, which belong on `main` (#469).

I know that one matters because I skipped installing these and then committed to `main` (#120).

**If you get `Cowardly refusing to install hooks with core.hooksPath set`,** something in your git
config, usually a dotfile manager wiring in global hooks, has set `core.hooksPath`, and
`pre-commit` won't write `.git/hooks/` while it is. If your global hook delegates to the per-repo
one, which is the common arrangement, unset it for the length of the install:

```bash
saved=$(git config --global --get core.hooksPath)
git config --global --unset core.hooksPath
pre-commit install --install-hooks
git config --global core.hooksPath "$saved"
```

Then check it took, by trying to commit on `main` and being told no.

### Workflow

[`CONTRIBUTING.md`](CONTRIBUTING.md) has it in full: issue first, short-lived branch, small PR,
squash merge, and what each pull request needs before I can take it.

What's actually in flight is on the [**Qud Expanded CE project board**](https://github.com/users/vixygrey/projects/1),
which is public. Issues are grouped there by track (Ammo, Content, Systems, Sub-mod merges,
Upstream, Tooling & docs), and nothing reaches **Done** until it is live on the Workshop *and* a
release is cut for players who don't use Steam. Two columns sit in between: **QA** is a change that
is written and being tested, and **Staging** is everything merged since the last release, whether it
needed testing or never did.

---

## Licence

My contributions are **Apache-2.0** for code ([`LICENSE`](LICENSE)) and **CC BY 4.0** for content
and documentation ([`LICENSE-CONTENT`](LICENSE-CONTENT)).

The inherited work is Mura's and the subtype sprites are Noble Lark's, and neither is mine to license,
so neither is covered. [`COPYING.md`](COPYING.md) says exactly what you may reuse and from whom, and
[`NOTICE`](NOTICE) carries the credit that has to travel with any redistribution.

## Layout

```
mod/     the shipped mod, the only directory uploaded to the Workshop
docs/    CHARTER, FEATURES, LESSONS, PERMISSION, STYLEGUIDE, and Mura's original documents
tools/   validation, drift checking, and the preview-image generator
```

`git diff upstream-2.2` shows what I've changed since Mura's 2.2 release:

```bash
git diff -M --ignore-cr-at-eol upstream-2.2 HEAD
```

**Since #78 that diff is dominated by formatting**, because I reformatted the XML wholesale and long
elements now put one attribute per line. `-w` does *not* help: it ignores whitespace within a line,
and the reformat splits single lines into many, which git sees as genuinely different lines. Read
the raw diff as "what files changed", not "what changed in them".

Two things still work, and they're the ones that matter:

- **Retrieving Mura's originals.** `git show upstream-2.2:<path>` reproduces any file byte-for-byte
  exactly as they wrote it. The tag is immutable and I never move it, so that stays true permanently
  regardless of any future reformat.
- **`git blame`.** The reformat commit is listed in [`.git-blame-ignore-revs`](.git-blame-ignore-revs),
  so blame attributes lines to whoever actually wrote them. Enable it once per clone:
  `git config blame.ignoreRevsFile .git-blame-ignore-revs`.
