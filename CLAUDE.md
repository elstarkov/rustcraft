# rustcraft

- Block IDs and chunk indexing `(y*16+z)*16+x` exist twice, in `server/src/world.rs` and `client/src/blocks.js`; change both together.
- Verify end to end in a browser through the `window.__rustcraft` debug handle (world, player, meshes).
- Small milestone commits on `main`.
