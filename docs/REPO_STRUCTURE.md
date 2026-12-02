# Mod repository structure

The contract for a TavernLauncher mod source: the files it serves, and what the two installers (the launcher in Python, TavernLib in C#) write to disk and say to each other. Both implement it byte for byte. A source is plain static JSON, generated however you like; how this repo does it is in [SUBMITTING.md](SUBMITTING.md).

## Files

A source is one base URL, the raw-content root a user pastes into **Add source**, e.g. `https://raw.githubusercontent.com/<user>/<repo>/<branch>`.

**Official sources.** Installers always use two sources of the Modding Tavern's own, highest priority first: `https://mods.townshiptale.dev`, then this repo (`https://raw.githubusercontent.com/ModdingTavern/TavernMods/main`). They can't be removed, and come before any source a user adds. Where two sources list the same mod and major, an official source beats any other and the site beats this repo, whatever the versions; between other sources the higher version wins, and on a tie the first source. A manifest is fetched from the source whose listing was used, then from the others in order.

| Path under the base | Content |
| --- | --- |
| `repository.json` | The index. Required. The only file read while browsing; holds no install data. |
| `manifests/<author>/<repo>/<version>.json` | One manifest per release. Immutable, kept forever. Fetched (by id and version) only to install. |
| `manifests/<author>/<repo>/latest.json` | Copy of the highest version. |
| `manifests/<author>/<repo>/latest.<major>.json` | Copy of the highest version in that major. Installers don't read it. |

`<author>` and `<repo>` are the two halves of the mod's id.

## Targets

A target is the build a process runs, not a game scene.

| Target | Runs on |
| --- | --- |
| `client_windows` | The game on Windows as a player: SteamVR, a Quest over Link, or flycam. |
| `server` | A game server, launcher-run or headless (Windows). |
| `client_android` | The standalone Quest headset. Validated, but nothing installs it yet. |

## repository.json

```jsonc
{
  "index_version": 2,
  "mods": {
    "ExampleDev.ExampleMod": {           // id
      "1": {                             // major version, as a string; one entry per major
        "name": "Example Mod",
        "author": "ExampleDev",
        "description": "Does something useful.",
        "icons": [{ "size": 128, "url": "https://..." }],  // only when set
        "parity_required": true,
        "targets": ["client_windows", "server"],
        "scenes": ["normal", "quest"],   // only when set
        "changelog": "Fixed dye vats.",  // only when set
        "versions": ["1.0.0", "1.2.0"]   // every release in this major that isn't withdrawn
      }
    }
  },
  "replaced": {                          // optional; see Replaced mods
    "OldDev.ExampleMod": {
      "by": "ExampleDev.ExampleMod",
      "note": "Moved to ExampleDev."
    }
  },
  "incompatible": [                      // optional; see Incompatible mods
    {
      "mods": {
        "ExampleDev.ExampleMod": {},
        "SomeDev.DyeKit": { "below": "2.0.0" }
      },
      "note": "Both patch dye vats."
    }
  ],
  "withdrawn": {                         // optional; see Withdrawn versions
    "ExampleDev.ExampleMod": { "1.1.0": "Corrupts saves." }
  }
}
```

- A reader skips the whole file unless `index_version` is `2`. It is versioned separately from `manifest_version`.
- Every field but `versions` comes from the highest release in that major, in the key order shown. `targets` is the sorted union of that release's artifact targets. `icons` is sorted by size.
- The default install is `max(versions)`. A major whose versions are all withdrawn has no entry, and a mod with none left has none at all.
- A reader ignores a `replaced` entry that isn't an object with a string `by` naming a different id. `note` is optional text.
- A reader ignores an `incompatible` entry whose `mods` isn't an object of exactly two different ids, each mapping to an object, or whose `note` isn't a string, and a `below` that isn't a valid version. It ignores a `withdrawn` entry that isn't an object of version to string.

## Manifest

The `<version>.json` and `latest*.json` files.

```jsonc
{
  "manifest_version": 2,
  "id": "ExampleDev.ExampleMod",
  "name": "Example Mod",
  "version": "1.2.0",
  "author": "ExampleDev",
  "description": "Does something useful.",
  "changelog": "Fixed dye vats.",
  "icons": [
    { "size": 128, "url": "https://raw.githubusercontent.com/ExampleDev/ExampleMod/<commit sha>/icon-128.png" },
    { "size": 256, "url": "https://raw.githubusercontent.com/ExampleDev/ExampleMod/<commit sha>/icon-256.png" }
  ],
  "parity_required": true,
  "scenes": ["normal", "quest"],
  "dependencies": { "SomeDev.UtilKit": "1.2.0" },
  "incompatible_with": {
    "SomeDev.DyeKit": { "note": "Both patch dye vats.", "below": "2.0.0" }
  },
  "artifacts": [
    {
      "targets": ["client_windows", "server"],
      "download_url": "https://github.com/ExampleDev/ExampleMod/releases/download/v1.2.0/ExampleMod.dll",
      "sha256": "<64 lowercase hex>",
      "package": "dll",
      "library_dependencies": [
        {
          "name": "ExampleLib",
          "download_url": "https://github.com/SomeVendor/ExampleLib/releases/download/v2.0.0/ExampleLib.dll",
          "sha256": "<64 lowercase hex>",
          "filename": "ExampleLib.dll"
        }
      ]
    },
    {
      "targets": ["client_android"],
      "download_url": "https://github.com/ExampleDev/ExampleMod/releases/download/v1.2.0/ExampleMod-android.zip",
      "sha256": "<64 lowercase hex>",
      "package": "zip",
      "library_dependencies": []
    }
  ]
}
```

Compiled key order: `manifest_version`, `id`, `name`, `version`, `author`, `description`, `changelog`, `icons`, `screenshots`, `parity_required`, `scenes`, `dependencies`, `incompatible_with`, `artifacts`. Artifact: `targets`, `download_url`, `sha256`, `package`, `library_dependencies`. Library: `name`, `download_url`, `sha256`, `filename`. Icon: `size`, `url`.

| Field | Rule |
| --- | --- |
| `manifest_version` | Integer `2`. A reader skips a manifest with any other major. |
| `id` | `<github-user>.<github-repo>`. The text before the first dot is the author. No path separators, no `.` or `..` segment, and no trailing dot or space. |
| `name` | Defaults to `id`. |
| `version` | `MAJOR.MINOR.PATCH`: three segments of ASCII digits, each at most 2147483647. No suffix. |
| `author` | Defaults to the text before the first dot in `id`. |
| `description` | Free text. |
| `changelog` | Optional text, at most 2000 characters: what changed in this version. Launchers show it when offering the update. |
| `icons` | Optional non-empty list of `{"size", "url"}`, one per size, sizes out of `128`, `256` and `512`. Each `url` is a square PNG of that size, at most 1 MB, under the same rules as `screenshots`. Launchers and pages pick the size that suits; the index carries them for browsing. |
| `screenshots` | Optional list of image URLs for this repo's page. Installers ignore it. |
| `parity_required` | Required boolean: whether a player needs this mod, at the server's exact version, to join a server running it. It compares versions, not files, so separate client and server artifacts don't affect it. Readers refuse a missing or non-boolean value. See [Joining a server](#joining-a-server). |
| `scenes` | Optional non-empty list of distinct scenes the mod works in, out of `normal`, `quest`, `tutorial`. Absent or `null` means all. |
| `dependencies` | Always present. `{}` or `{"<mod id>": "<minimum version>"}`, versions as strings. |
| `incompatible_with` | Optional. `{"<mod id>": {"note": "<why, at most 300 characters>", "below": "<first version of that mod that works>"}}`, `below` optional. Each id must be in this repository, under its current id, and not one the mod depends on. Read by this repo's tooling, not by installers: they read `incompatible` in `repository.json`. See [Incompatible mods](#incompatible-mods). |
| `artifacts` | Required, non-empty. One entry per build. |
| `artifacts[].targets` | Non-empty list. A target may appear in only one artifact; a duplicate refuses the manifest. A target no artifact lists is unsupported. |
| `artifacts[].download_url` | `https://` URL of one `.dll` or one `.zip`. |
| `artifacts[].sha256` | 64 hex characters, lowercase when compiled (readers lowercase it). Anything else refuses the manifest. Installers hash the download and refuse a mismatch. Zip members aren't hashed separately. |
| `artifacts[].package` | `"dll"` or `"zip"`, set by the tooling from the file's bytes (`PK` = zip), never by the author. Matched exactly: any other value, or none, and the artifact is ignored. |
| `artifacts[].library_dependencies` | Always present. `[]` or a list of libraries (fields above). |

There is no mod-level `filename`. `name`, `author`, `description` and the library fields are strings; readers refuse a manifest with another type there rather than convert it. This repo refuses a submission with a field not listed here, at any level, so a misspelt optional field isn't silently dropped.

**Unknown names.** Readers ignore unknown target names (and an artifact left with no known target) and keep unknown scene names, so later additions don't break old builds.

**Dependencies** are other mods, each in its own `Mods/<id>/`, resolved with conflict detection. The candidates are the versions in the minimum's major at or above it; the highest wins. A dependency with no artifact for the install's target is left out, along with anything only it needed, and the installer logs it. A mod being installed alongside is never swapped for another version: a dependency it doesn't satisfy is a conflict. TavernLib's reconcile resolves each modlist entry on its own, so two entries needing different majors of one dependency end with the later one's.

**Libraries** install flat to `UserLibs/<filename>`, pinned by `filename` and `sha256`: no version resolution, no ownership check, any `https://` host. The same `filename` with the same `sha256` installs once, whatever the URLs. The same `filename` with a different `sha256` anywhere in the game folder, for any target, is a conflict, and the install is refused.

**Packaging.** A zip holds the build's own code and asset bundles, with at least one `.dll` at its root. Third-party or shared files go in `library_dependencies`. A native DLL must be a library: MelonLoader only searches `UserLibs/` for native DLLs.

## Install layout

```
<game>/Mods/<id>/manifest.json          install record (manifest.disabled.json when disabled)
<game>/Mods/<id>/.client_windows/       client_windows build
<game>/Mods/<id>/.server/               server build
<game>/UserLibs/<filename>              library
<game>/UserLibs/<filename>.meta.json    library sidecar: { filename, sha256, download_url }
```

- The client launcher installs only `client_windows`; the server launcher and TavernLib only `server`. Both folders can exist at once, and neither side touches the other's: a client never disables a mod this folder's server runs. Installers put nothing else directly in `Mods/<id>/`, and an install replaces only the record and the `.<target>/` folders, so data a mod keeps beside them survives an update (a pre-v2 layout's files are replaced too).
- A *bare basename* is a name other than empty, `.` or `..`, with no `/`, `\` or `:`, that doesn't end in a dot or space.
- `dll`: saved into the target folder under the `download_url`'s percent-decoded basename if that is a bare basename ending in `.dll`, else as `<id>.dll`.
- `zip`: extracted into the target folder. A member with an absolute path, a colon, a `..` that escapes, a name ending in a dot or space, or a symlink refuses the whole install. A member that resolves (case-insensitively, after `.` and `..`) to `manifest.json` or `manifest.disabled.json` at the root is skipped.
- A library `filename` must be a bare basename.

**Which build loads.** MelonLoader 0.7 loads a `Mods/<name>/` folder holding a `manifest.json`, and its subfolders except those starting with `.` or `~`, so it loads neither build folder. TavernLib adds one back, with its subfolders: `.server/` in a server process (started with `/start_server`), `.client_windows/` otherwise, only for mods whose record is enabled, ours, and lists that target in `installed`. Without TavernLib, managed mods don't load; a process never loads two builds.

## Install record

`Mods/<id>/manifest.json`. Never written by hand. Both installers write it, and each library sidecar, byte for byte identically for the same state.

```jsonc
{
  "manifest_version": 2,
  "id": "ExampleDev.ExampleMod",
  "name": "Example Mod",
  "version": "1.2.0",
  "author": "ExampleDev",
  "description": "Does something useful.",
  "parity_required": true,
  "scenes": ["normal", "quest"],
  "dependencies": { "SomeDev.UtilKit": "1.2.0" },
  "artifacts": [ ... ],
  "source_repo": "https://raw.githubusercontent.com/.../main",
  "installed": {
    "client_windows": {
      "sha256": "<the installed artifact's sha256>",
      "libraries": ["ExampleLib.dll"],
      "files": { "ExampleMod.dll": "<sha256>" }
    },
    "server": { ... }
  }
}
```

- **Keys** in exactly this order. `scenes` only when set. `artifacts` is the manifest's, verbatim and in order, with compiled key order. `icons` and `screenshots` are never copied.
- **`installed`** has one entry per installed target, keys sorted. Each holds the artifact's `sha256`; `libraries`, its library `filename`s in manifest order (used to reference-count `UserLibs/`); and `files`, `{path: sha256}` for every file in the target folder, paths relative with `/`, hashes lowercase, keys sorted by ordinal (code-unit) order.
- **Formatting:** two-space indent, `": "` after keys, non-ASCII escaped as lowercase `\uXXXX`, CRLF line endings, no trailing newline.
- **Install** of target T:
  - leaves the mod enabled: the record ends as `manifest.json` and any `manifest.disabled.json` is gone, which re-enables every target;
  - at the record's version, replaces only `.T/` and `installed.T`;
  - at any other version, or when the record has no `installed`, replaces the whole mod: other targets' entries are dropped and their folders removed;
  - moves what it replaces aside before placing the new folder, and if any of it is in use (a running game or server), fails with nothing changed;
  - writes the record last, after the target folder is in place.
- **Ours:** the record is the first of `manifest.json`, `manifest.disabled.json` that is strict UTF-8 (no BOM) holding a JSON object whose `id` is the folder's name. The folder is ours only if that record's `parity_required` is a JSON boolean. Anything else is untracked, and never deleted. A record file that exists but can't be read (it is locked, say) is listed untracked, and an install there fails rather than displacing it.
- **Damaged:** a target whose `files` don't all match the disk. An installer repairs it the next time it would otherwise call it current.
- **Disable:** rename `manifest.json` to `manifest.disabled.json`. Files stay; MelonLoader skips the folder, so no target loads. One switch for the whole mod. **Enable** renames it back.
- **Uninstall:** delete `Mods/<id>/`. A library is deleted only when no remaining record's `installed` lists it.

## Joining a server

A mod is **running** on a server when its record is enabled, ours, and lists `server` in `installed`.

**What the server says.** Its auth port answers `ping` with `mods_hash` and `mods_count` (running mods only), and `mods_list` with `mods` (running mods) and `untracked` (enabled untracked mods, as `{name, kind}`). A `mods` entry:

```jsonc
{
  "id": "ExampleDev.ExampleMod",
  "version": "1.2.0",
  "parity_required": true,
  "source_repo": "https://raw.githubusercontent.com/.../main",   // a hint, never a pull source
  "targets": ["client_windows", "server"],                        // known targets of the record's usable artifacts, sorted
  "target_sha256": { "client_windows": "<sha>", "server": "<sha>" }, // per target, from the record's artifacts
  "scenes": ["normal"]                                            // only when set
}
```

`mods_hash` is the sha256 of these lines joined with `\n`: `<id>@<version>@req` (or `@opt` when `parity_required` is false) for each running mod, sorted by id; then `untracked:<name>@<mtime>` for each enabled untracked mod, sorted by lowercased name. Nothing else (`targets`, hashes, `scenes`) goes in it.

**What a Windows client does.** It always installs the `client_windows` artifact, whatever the server runs or its scene. Of the server's `mods`, it considers only those whose `targets` include `client_windows`:

- `parity_required: true`: installed at that exact version, or the launch is refused.
- `parity_required: false`: offered, ticked by default; the player can decline.

It leaves out its own pinned mods that don't support the server's scene, and never second-guesses the server's. If its installed `client_windows` sha256 differs from `target_sha256.client_windows`, it notes the mismatch without blocking. Once its mods are installed it sends the auth port `set_mods`, with its `username`, `token` and `mods`: `{id: version}` for every enabled mod installed for `client_windows`. The server saves the list with the player's account; a join handshake clears it first. The list doesn't go in the join token, which has to fit the game's 1100-byte join message. TavernEssentials' in-game board sends it the same way.

**What the server enforces** (TavernLib, at join):

- A player who sent a mod list must hold the exact version of every running mod with `parity_required: true` whose `targets` include `client_windows`.
- A player who sent none (the standalone Quest app, a direct connect) is refused if any running mod has `parity_required: true` and `targets` including `client_windows` or `client_android`, and admitted otherwise.
- Untracked mods are ignored both ways. The list is self-reported.

**Scenes on a server.** A headless server skips a mod whose `scenes` exclude the scene it launches into, and disables an installed copy. The server launcher asks before installing such a mod and warns at start.

## Untracked mods

Anything MelonLoader would load from `Mods/` that isn't ours:

- a loose `Mods/<name>.dll`;
- a `Mods/<name>/` folder with a `manifest.json` or `manifest.disabled.json` that isn't ours. The file only has to exist, not parse.

A folder with neither file isn't reported. Folders starting with `.` or `~` are always skipped.

| | Managed | Untracked |
| --- | --- | --- |
| Install, update | yes | no |
| Enable, disable | yes | yes |
| Uninstall | yes | no |
| Join handshake | in `mods`, enforced | in `untracked`, advisory, never blocks |
| Exported modlist | in `mods` | in `untracked`, listed, never installed |

- **Toggling** a folder renames `manifest.json` to `manifest.disabled.json` and back, and the file is never read or rewritten. A loose dll is renamed `X.dll` to `X.dll.disabled` and back, and always named by `X.dll`; if both names exist, the toggle is refused. Either takes effect at the next game or server start.
- **Nothing automatic enables or disables an untracked mod**, with one exception: a loose `Mods/<name>.dll` with the same filename as a DLL an install just placed is disabled by the same rename, so MelonLoader doesn't load the mod twice.
- **Exported modlist:** each `mods` entry is `id` (its latest) or `id@version`. Enabled untracked mods go under a top-level `untracked` key as `{name, kind}`, never in `mods`. An importer shows them and installs nothing from them, and importing never disables the importer's own untracked mods.

## Replaced mods

A source can retire a mod in favour of another, for example when it moves to a new owner, by listing it under `replaced` in `repository.json`. The old mod leaves `mods`, but its manifests stay, so a server still running it can be joined.

- **Whose word counts.** An installed mod is replaced only by an entry from the source its record's `source_repo` names, where the two official sources count as one (the site's entry first), so the site can retire a mod installed from this repo. An id named without a source (a dependency, a pin, a modlist entry) uses the official sources' entry (the site's, else this repo's), else the first configured source's, and only when no source lists that id and some source lists its replacement.
- **Launcher, installed mods.** The Mod Manager marks a replaced mod and offers to switch. Switching installs the replacement and its dependencies, then uninstalls the old mod once the replacement is installed and enabled for every target the old one is. Installing the replacement any other way from the Mod Manager or Get Mods does the same. Nothing switches on its own.
- **Dependencies** on a replaced id resolve to the replacement, at its newest major's highest version, and an installed replacement meets them.
- **Pins and modlists.** An entry for a replaced id means the replacement at its latest; an exact version is dropped. Importing a modlist disables the old mod, as it does anything else the list leaves out.
- **Joining.** A server running the old mod is joined as before. A pinned replacement is left out of that join, so the two don't both load.
- **Headless servers.** TavernLib's reconcile reads a modlist entry for a replaced id as the replacement, and disables the old mod as no longer listed.

## Incompatible mods

A pair of mods that don't work together, listed under `incompatible` in `repository.json`. Each side's `below`, when set, is the first version of that mod that works with the other; the pair applies while both installed versions are below their `below`. The pair is symmetric: either mod's author can declare it, and nothing about it depends on which.

- **Where pairs come from.** This repo keeps them in `incompatibilities.json`, the same shape as `incompatible`. Maintainers edit it. When a submission is merged, its `incompatible_with` adds a pair for each mod it names (or updates its note and the other side's `below`), and if it is its mod's new highest version, a pair its previous highest version named and it doesn't gets this mod's `below` set to its version: dropping the entry is how an author says the clash is fixed. Naming it again clears that `below`. A pair a maintainer removed comes back only if a later release names it again.
- **Whose word counts.** Pairs are read from every configured source and used together.
- **Launcher, installs.** An install, or enabling a mod, that would leave a pair enabled for the same target asks first, naming the other mod and the note; going ahead disables the other mod. A pair inside one install set (the mod and its dependencies) refuses the install.
- **Launcher, installed mods.** The Mod Manager marks both mods of an enabled pair, with the note, and offers to disable the other.
- **Joining.** The server's mods are its own choice. A mod the player chose (pinned or recommended) that clashes with one the server runs is left out of that join. Two of the server's own mods that clash only get a warning.
- **Modlists.** Importing a modlist with a pair in it warns, and imports.
- **Headless servers.** TavernLib's reconcile warns about an enabled pair, and changes nothing.

## Withdrawn versions

A release pulled after publishing, because it is harmful (malware, corrupted saves) or badly broken, listed under `withdrawn` in `repository.json` with a reason. Its manifest stays, so a record or a server still on it can be named, but it leaves `versions` and the `latest*.json` pointers, so nothing resolves to it.

- **Where they come from.** This repo keeps them in `withdrawn.json`, `{id: {version: reason}}`. Maintainers only; to ask for one, open an issue.
- **Whose word counts.** As for replaced mods: an installed record's own `source_repo`, else the official sources (the site, else this repo), else the first configured source listing it.
- **Launcher, installed mods.** The Mod Manager marks a withdrawn version with its reason, and offers the highest version that isn't withdrawn (in its major, else any), or to disable it if there's none. Nothing changes on its own.
- **Pins and modlists.** An entry for an exact withdrawn version means that major's latest, else the mod's latest; the launcher says so.
- **Joining.** A join to a server running a withdrawn version of a mod the player would need is refused, with the reason, so no player installs it. The host needs to update it.
- **Headless servers.** TavernLib's reconcile reads a modlist entry for an exact withdrawn version as that major's latest, else the mod's latest, and logs why. An entry for the mod at its latest never resolves to one.

## Displaced folders

Installing a mod whose `Mods/<id>/` exists but isn't ours moves that folder to `Mods/.displaced/<id>/` (suffixed `.2`, `.3` and so on if taken), logs the move, and installs. This applies to every install, including the launcher restoring a cached version. Nothing loads or lists `.displaced/`; clearing it is up to you.
