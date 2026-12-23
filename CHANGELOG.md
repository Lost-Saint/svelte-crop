# svelte-crop

## 0.2.0

### Changed

- `mediaProps` can now override `alt` on images, and `autoplay`, `loop`, `muted`, `playsinline`, `controls`, and `preload` on videos. These values were previously ignored.
- `oncropcomplete` now also fires after `aspect` or `cropSize` changes.
- Only the primary mouse button starts a drag.

### Fixed

- Load the new source when `video` changes.
- Keep the media over the crop area when `zoom`, `rotation`, or `aspect` is changed from outside.
- Prevent an infinite loop when `oncropareachange` updates state that it also reads.
- Size the crop area correctly inside a scaled parent, such as an animated dialog.
- Call `onMediaLoaded` for media that loaded while its container was hidden.
- Preserve a zoom below 1 when the container is resized.

### Performance

- Avoid re-serializing large data URLs on every interaction.

For earlier versions, see the [commit history](https://github.com/Lost-Saint/svelte-crop/commits/v0.1.0).
