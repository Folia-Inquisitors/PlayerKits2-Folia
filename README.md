# PlayerKits2

> [!NOTE]
> This is a patch-based fork of [Ajneb97/PlayerKits2](https://github.com/Ajneb97/PlayerKits2).
> The plugin sources are upstream's; the fork only adds the patches in [`patches/`](./patches),
> pinned to the upstream commit in [`upstream.ref`](./upstream.ref).
> The patch set mirrors [PlayerKits2-Folia](https://github.com/Folia-Inquisitors/PlayerKits2-Folia):
> Folia support through [minelib-scheduler](https://github.com/ProjectUnified/MineLib).

## Patch-based build

No upstream `src/` tree is checked in. Sources are generated from the pinned upstream commit and
patched with [GitFile](https://github.com/ProjectUnified/GitFile): one patch per file under
`patches/`, mirroring the source tree (no series, no apply order). The pristine baseline is
`.vanilla/` and the pinned upstream checkout is `.upstream/` (both gitignored).

Prereqs: `git`, JDK 21+, Maven, and `gitfile` (on Arch Linux build the package from the GitFile
repository, `cd packaging/arch/gitfile && makepkg -si`; elsewhere
`pipx install git+https://github.com/ProjectUnified/GitFile.git`).

```sh
gitfile sync && mvn clean package
```

The shaded jar lands in `target/PlayerKits2-<version>.jar`.

| Task | Command |
|---|---|
| Edit code | `gitfile sync`, edit under `src/` or `pom.xml`, then `gitfile update` |
| Add a file | create it under `src/`, then `gitfile update` (writes a `/dev/null` patch) |
| Delete a file | `rm` it, then `gitfile update` (writes a deletion patch) |
| Drop a change | `gitfile revert <file-or-dir>` (restores from `.vanilla/` and removes its patch) |
| Verify from scratch | `gitfile sync && mvn clean package` |
| Export a combined patch for upstream | `gitfile export` (`playerkits2-fork.patch`) |
| Upgrade upstream | write the new commit into `upstream.ref`, then `gitfile sync`; conflicting files get merge markers/`.rej`, resolve and run `gitfile update` |

Rules: edit the working tree, never the `.vanilla` baseline. `gitfile update` requires a successful
`gitfile sync` (the `.vanilla/.gitfile-applied` marker). `gitfile sync` is the reset hatch and
discards unrecorded working-tree edits.

## Patches

| Patch | Change |
|---|---|
| `pom.xml` | minelib-scheduler dependencies, shaded under `pk.ajneb97.libs.minelib`; placeholderapi repo/version and shade plugin bumps |
| `src/main/resources/plugin.yml` | `folia-supported: true` |
| `MySQLConnection`, `PlayerDataSaveTask`, `InventoryUpdateTaskManager`, `InventoryEditPositionManager`, `PlayersConfigManager`, `MigrationManager`, `PlayerDataManager`, `ActionUtils`, `ActionBarAPI`, `InventoryEditListener`, `KitsManager` | `BukkitRunnable`/`Bukkit.getScheduler()` replaced with `AsyncScheduler`/`GlobalScheduler`/`EntityScheduler` from minelib, including the 1.24.x async database write worker |

The patches are the Folia fork's diff rebased onto the pinned upstream commit.

## Credits

[<img src="https://github.com/Folia-Inquisitors.png" width=80 alt="Folia-Inquisitors">](https://github.com/orgs/Folia-Inquisitors/repositories)
[<img src="https://github.com/KaspianDev.png" width=80 alt="KaspianDev">](https://github.com/KaspianDev)
[<img src="https://github.com/HSGamer.png" width=80 alt="HSGamer">](https://github.com/HSGamer)

Upstream download links: [SpigotMC](https://www.spigotmc.org/resources/playerkits-2-fully-configurable-kits-1-8-26-2.112616/) ·
[Modrinth](https://modrinth.com/plugin/playerkits-2) · [Wiki](https://ajneb97.gitbook.io/playerkits-2)
