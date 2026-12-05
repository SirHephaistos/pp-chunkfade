# pp-chunkfade

Fork of [Chunks Fade In](https://github.com/kerudion/chunksfadein) by kerudion (koteinik), GPL-3.0 (see LICENSE).
All credit for the mod goes to the upstream author.

Changes in this fork (branch `pp-1.21.1`, Fabric 1.21.1 only):
- DH compat retargeted to Distant Horizons 3.3 (our fork): classes lost their `_fabric` suffix,
  `RenderParams` -> `RenderParam`, `LodRenderer.metaRenderer` is now read from the render definition,
  `glClearDepth` goes through `ILWJGLService`, `LodBufferContainer` corner is a `DhApiVec3i`,
  per-buffer hook uses the `IDhApiTerrainBufferContainer` local.
- NeoForge module and NeoForge DH mixins dropped.
- Update notifier off by default.
- pp.2: DH 3.3 SSAO shaders use `texCoord`; ao.frag fade applied before the final write.

Build: put the DH fork jar in `libs/DistantHorizons-pp-40b193a5.jar`, then `./gradlew :fabric:build`.
- pp.3: fade 0.25 s LINEAR by default (config v6 resets saved fade-time/curve); the fading terrain fragment
  screen-door discards instead of mixing toward the LOD-less sky texture, so the DH LOD (unmasked until the
  fade completes) shows through. Cost: a discard in the Iris terrain fragment (early-Z off for that program).
