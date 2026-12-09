# PlayerKits2-Folia

Folia support for [PlayerKits2](https://github.com/Ajneb97/PlayerKits2): the scheduling calls are
routed through [minelib-scheduler](https://github.com/ProjectUnified/MineLib) and the plugin is
marked `folia-supported`.

This is a patch-based fork maintained with [GitFile](https://github.com/ProjectUnified/GitFile).
The repository holds no upstream sources — they are generated from the commit in
[`upstream.ref`](./upstream.ref) and the per-file patches in [`patches/`](./patches) are applied on
top of them:

```sh
gitfile sync && mvn clean package
```

The shaded jar lands in `target/PlayerKits2-<version>.jar`.

## Credits

[<img src="https://github.com/Folia-Inquisitors.png" width=80 alt="Folia-Inquisitors">](https://github.com/orgs/Folia-Inquisitors/repositories)
[<img src="https://github.com/KaspianDev.png" width=80 alt="KaspianDev">](https://github.com/KaspianDev)
[<img src="https://github.com/HSGamer.png" width=80 alt="HSGamer">](https://github.com/HSGamer)

Upstream links: [SpigotMC](https://www.spigotmc.org/resources/playerkits-2-fully-configurable-kits-1-8-26-2.112616/) ·
[Modrinth](https://modrinth.com/plugin/playerkits-2) · [Wiki](https://ajneb97.gitbook.io/playerkits-2)
