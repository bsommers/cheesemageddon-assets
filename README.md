# cheesemageddon-assets

Assets for the game Cheesemageddon in the game-factory asset-library format: GLB character models, Poly Haven PBR texture sets and HDRI skies, and procedural sfx/ambience/music.
Browse [INDEX.md](INDEX.md) (human, with previews) or [INDEX.json](INDEX.json) (machine).

## Contents

| Type | What |
|---|---|
| `model` | `super_colby`, `perring_parkway_pete`, `jesse`, `fatniss_colberdeen` (.glb; Fatniss has 8 reference renders) |
| `texture` | PBR sets (color, normal, roughness; 1k jpg) per biome: desert, bunker, city. Id `cheesemageddon.tex-<biome>-<name>` |
| `hdri` | 1k Radiance `.hdr` skies: wasteland_sunset, overcast_city, dim_indoor |
| `sfx` / `song` | WAV sound effects, ambience loops and the music loop, with waveform previews |

Note: `perring_parkway_pete.glb` (45 MB) and `super_colby.glb` (28 MB) are large; this library raises the validator's per-file cap to 95 MB. Models other than Fatniss have no preview image.

## Layout

```
library.json            manifest (name, version, license, tags, asset types)
assets/<id>/asset.json  descriptor: id, type, version, tags, license, author, files + sha256, preview, hash
assets/<id>/...         asset files and preview
INDEX.json, INDEX.md    generated; never edit by hand
tools/library/          standalone validator and indexer (zero dependencies, Node 22+)
```

This copy of the tooling adds the asset types `model`, `texture`, `hdri` and raises file/library size limits (`tools/library/safe.mjs`).

## Use

```sh
node tools/library/validate-cli.mjs validate .       # schema, hashes, paths
node tools/library/validate-cli.mjs index .          # regenerate INDEX.json / INDEX.md
node tools/library/validate-cli.mjs index . --check  # fail when the index is stale (CI)
```

Use in a game: clone this repo (or add it to a factory registry with `factory registry add bsommers/cheesemageddon-assets@main`),
then copy the files named in an asset's `asset.json` into your game, or install with `factory library install`, which records sha256 hashes in `assets.lock.json`.
Verify any file against the `sha256` in its descriptor. Assets are data only.

## License

Models and audio: CC0-1.0, by the Cheesemageddon team. Textures and HDRIs: CC0 from [Poly Haven](https://polyhaven.com) (source URL in each `asset.json` `provenance.source`); attribution is not required but is kept.
