# hive-kit

Release files for the Overcy Hive lane kit. Each release holds two files:

- `overcy-hive-vX.Y.Z.tgz`, the kit: the lane scripts, installers, hooks and rules a Hive box runs.
- `hive-kit.manifest.json`, with the kit's version, download URL and sha256, plus the sha256 of the scripts the CLI checks after it unpacks.

Nothing else lives here. The `npx @overcy/hive` CLI downloads the release it pins, checks the sha256 and installs it. The source is in a private repo, and changes reach a box only through a new release.
