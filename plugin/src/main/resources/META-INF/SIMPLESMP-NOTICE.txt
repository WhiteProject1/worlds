# Modified build of Worlds: 4.6.0-simplesmp.1

This is **not an upstream release** of Worlds. It is a modified copy of Worlds 4.6.0 made by Simple Project for the EconomySMP
server package, to run on Paper **26.4.1**, which upstream's newest release (4.6.0) does not accept.

| | |
|---|---|
| Upstream | Worlds by TheNextLvl, <https://github.com/TheNextLvl-net/worlds> |
| Based on | tag `4.6.0`, commit `f64b9786f798ed71b382f0c721b5e3bb32c2af75` (13 December 2026) |
| License | GNU General Public License, version 3 only (`LICENSE`); this build is under the same license |
| This build | `4.6.0-simplesmp.1`, modified on 20 December 2026 |

## What was changed (every change, nothing else)

1. **Minecraft 26.4.1.** `WorldsPlugin#selectImplementation` also selects the `v26_4` implementation when the server reports `26.4.1`
   (upstream throws `No implementation found for version: 26.4.1`). `gradle.properties` lists 26.4.1 as a target version.
   The `v26_4` module itself is unchanged. This is a separate commit (`Paper 26.4.1 support`) so it can be offered upstream as it is.
2. **Version string** `4.6.0-simplesmp.1` (plugin version shown by `/plugins` and `/version Worlds`; the jar is named `worlds-4.6.0-simplesmp.1-all.jar`).
3. **No update check.** The check against upstream's Modrinth project is removed: it would tell servers running this build that a "new" version
   (upstream 4.6.0, which does not start on 26.4.1) is available, or that no release is compatible with their server.
4. **No usage statistics.** The FastStats and bStats reporting that upstream's builds do is removed from this build, so a modified
   build does not report to upstream's projects as if it were the original.
5. This notice (`SIMPLESMP-NOTICE.md`, also in the jar as `META-INF/SIMPLESMP-NOTICE.txt`), a line in the README and one line in the server log at start-up.

The build is made with the upstream build scripts (`./gradlew shadowJar`, Java 25) and an empty FastStats token (upstream's release token is a CI secret).

## Support and source

- Upstream's authors did not make, test or support this build. Report problems with it to the party that gave it to you (the EconomySMP package), not to upstream.
- Complete corresponding source of this exact jar: the source archive shipped next to it (`worlds-4.6.0-simplesmp.1-source.tar.gz`) and the repository named in the
  package's `MC-26/WORLDS-SOURCE.md`. The changes are the commits after `f64b9786` in git history (`git log 4.6.0..`).
