# B4 — Before Effects

Before Effects is a motion graphics editor for Apple silicon Macs. Animate a layer, stack effects and render a section of the timeline as an MP4 or PNG sequence. The **0.7.0 developer alpha** uses C++20 and Qt.

[Download the macOS alpha](https://github.com/edwin0912-00/b4/releases/tag/v0.7.0-alpha.1) · [Build from source](docs/public/BUILD.md) · [Contribute](CONTRIBUTING.md)

**Apple silicon · macOS 26.0 or later** · [![macOS build and tests](https://github.com/edwin0912-00/b4/actions/workflows/macos.yml/badge.svg)](https://github.com/edwin0912-00/b4/actions/workflows/macos.yml)

| Arrange layers | Adjust effects | Render the composition |
| --- | --- | --- |
| ![Native editor](docs/images/before-effects-workspace.png) | ![Motion and effect controls](docs/images/before-effects-effects-motion.png) | ![Three-second motion example](docs/images/work-area.gif) |

The first two views show the original scene ([`fixtures/original-scene.json`](fixtures/original-scene.json)) and the effects example ([`fixtures/effects-motion-demo.json`](fixtures/effects-motion-demo.json)). The animation samples the 90-frame composition at 15 fps. The shorter export below uses only the selected range.

## From a full composition to a short loop

Set the first frame with **B**, move the playhead, then press **N** to include the final frame. Drag the middle of the band to try another section without changing its duration.

![Native Before Effects workspace with editable effects and Work Area](docs/images/before-effects-work-area.png)

Open [`fixtures/work-area-demo.json`](fixtures/work-area-demo.json), shown above. The blue handles select frames **30 through 74** of a three-second composition. Export the Work Area as a PNG sequence and you get **45 frames** at 30 fps. Double-click the band to restore the full range.

**Measured export** · One 1920 × 1080 PNG sequence took **18.502 seconds** on an Apple M2 Max. A temporary offscreen Qt harness (`bench`, separate from the shipped executable) selected Work Area in the release build and timed the call to `exportTo` through `outputFinished`. [The result](docs/public/work-area-run.json) records the timing output and 45 frames starting at frame 30. This is a single run.

The [timeline](src/timeline.cpp) edits the range. The [renderer](src/render.cpp) applies the [effect stack](src/effects.cpp) to the layers. [Viewer exposure](src/display_transform.cpp) changes what you see while inspecting the image and leaves the export alone.

The application bundle is named **Before Effects.app**. It is ad-hoc signed and not notarized; macOS may require its standard user approval before opening the downloaded app. Windows, Intel Mac, and Linux builds are not supported in this release.

## What works in 0.7

- Editable 2D compositions with text, solids, PNG images, video, and audio.
- Transform and opacity keyframes, easing, value/speed graphs, parenting, precompositions, and rectangular/elliptical masks.
- An ordered stack of four native effects: Linear Color, RGB Split, Exposure, and Gaussian Blur.
- Viewer channel inspection, independent viewing exposure, transform-only motion blur, and a saved Work Area for preview and render ranges.
- PNG sequence and H.264/AAC MP4 export.

See [Effects, viewing and motion](docs/effects-motion.md) and [Work Area](docs/work-area.md) for exact controls, defaults, and limits. [Features](docs/public/FEATURES.md) lists what is and is not implemented.

## Open the examples

The repository includes three editable native JSON projects:

- `fixtures/original-scene.json` — animated title and image in a short composition.
- `fixtures/effects-motion-demo.json` — effect stack and transform motion blur.
- `fixtures/work-area-demo.json` — a three-second composition with an editable Work Area.

After building, open the app with:

```sh
open "build/Before Effects.app"
```

The `.b4p` code-to-Timeline project format is a proposal and is not implemented. The current native project format is JSON.

## Build and test

Install the pinned Qt 6.12.0 SDK and build tools using [Build](docs/public/BUILD.md), then run from the repository root:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH="$PWD/.qt/6.12.0/macos" \
  -DCMAKE_OSX_SYSROOT="$(xcrun --sdk macosx --show-sdk-path)" \
  -DCMAKE_OSX_ARCHITECTURES=arm64 -DCMAKE_OSX_DEPLOYMENT_TARGET=26.0
cmake --build build --parallel 3
ctest --test-dir build --output-on-failure
```

This runs the 14 registered CTest checks. See [Build](docs/public/BUILD.md) for the full environment and release details.

## Credits

The editor and renderer are distributed under **MPL-2.0**. Thanks to the teams behind the components that draw the interface, shape text and read images.

| Component | Role | Terms |
| --- | --- | --- |
| [Qt Project](https://www.qt.io/) · QtBase 6.12.0 | Widgets, windows, Cocoa integration | LGPL-3.0-only for this build · [source and relinking](THIRD-PARTY-NOTICES.md) |
| [Noto Project](fixtures/font/PROVENANCE.txt) | The typeface used in the example projects | [OFL-1.1](fixtures/font/OFL.txt) |
| [HarfBuzz](https://harfbuzz.github.io/) and [FreeType](https://freetype.org/) | Text shaping and font rendering inside Qt | MIT and FTL or GPL-2.0-only respectively |
| [PNG Reference Library](https://libpng.org/pub/png/libpng.html) | PNG support inside Qt | libpng terms |

[Full upstream notices](docs/third-party/notices/) · [Runtime inventory](docs/third-party/public-runtime.json)

## Project status

B4's original code is licensed under [MPL-2.0](LICENSE). Third-party libraries and fonts retain their own licenses; see [third-party notices](THIRD-PARTY-NOTICES.md). Read the [Roadmap](docs/public/ROADMAP.md), [contribution guide](CONTRIBUTING.md), [security policy](SECURITY.md), and [code of conduct](CODE_OF_CONDUCT.md) before participating.

General `.aep` import/export, native After Effects plug-in hosting, the wider AE feature set, HDR/color management, 3D, tracking, rotoscoping, and other operating systems remain unsupported or future work. The isolated plug-in experiment is not part of the application.

**Project maintainer** · [Edwin Novak](https://github.com/edwin0912-00) · [MPL-2.0](LICENSE). Existing contributor and third-party notices remain in effect.
