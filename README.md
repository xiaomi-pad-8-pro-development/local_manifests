# Local manifests for the Xiaomi Pad 8 Pro (piano)

| | |
| --- | --- |
| Path | `.repo/local_manifests` |
| Android | 17 |

```
git clone https://github.com/xiaomi-pad-8-pro-development/local_manifests -b seventeen .repo/local_manifests
repo sync
```

Keep both top-level XML files. `piano.xml` provides the device trees and
`piano-patches.xml` provides the PAL extensions used by the Global audio HAL.
If you previously copied the optional patches manifest, keep only one
top-level copy. Source `build/envsetup.sh` again after syncing.

Copy any desired extras from `optional/` alongside the two manifests.

| File | Adds |
| --- | --- |
| `piano-xiaomi-parts.xml` | Pen, keyboard, display |
| `piano-alxp-parts.xml` | AirPods, iPhone, Mac |
| `piano-xiaomi-camera.xml` | Xiaomi camera |
| `piano-xiaomi-notes.xml` | Xiaomi Notes |
| `piano-aosp-notes.xml` | AOSP Notes |
| `piano-xiaomi-mi-canvas.xml` | Mi Canvas |
