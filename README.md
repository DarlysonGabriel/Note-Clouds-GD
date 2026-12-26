![Note Clouds GD](githubstuff/Logo.png)

# Note Clouds GD

A Godot 4.8 compatibility-focused fork of **Sunshine Clouds 2**, the procedural volumetric cloud system originally created by [Bonkahe (David House)](https://github.com/Bonkahe).

This repository is a **fork**, not an original implementation. It retains the upstream project's code, assets, design, and MIT license while providing a separate place to review and maintain compatibility with newer Godot versions.

- **Upstream project:** [Bonkahe/SunshineClouds2](https://github.com/Bonkahe/SunshineClouds2)
- **Original Godot Asset Library entry:** [Sunshine Clouds 2 — Asset #4079](https://godotengine.org/asset-library/asset/4079)
- **Upstream version baseline:** 2.7
- **Target engine:** Godot 4.8
- **License:** MIT (see [LICENSE](LICENSE))

> The repository's GitHub fork relationship also points to the original upstream repository. The plugin's internal folder and plugin identifier remain `SunshineClouds2` to preserve existing resource paths and installation compatibility.

## Compatibility status

**Godot 4.8 source/API review: completed. Runtime verification: pending.**

The source was reviewed against the Godot 4.8 class reference and rendering documentation. The APIs used by the plugin—such as `CompositorEffect`, `RenderingDevice`, `RenderSceneBuffersRD`, `RenderSceneData.get_cam_transform()`, `RenderSceneData.get_cam_projection()`, and `RDShaderFile.get_spirv()`—are present in the 4.8 documentation.

This is a static compatibility review, not a claim that every feature has already been tested in a running Godot 4.8 project. The editor plugin, compute shaders, MSAA paths, cloud painting tools, and exported builds still need runtime testing on real hardware.

### Renderer requirements

The cloud system relies on the Compositor and RenderingDevice compute shaders.

- **Forward+:** recommended for desktop testing.
- **Mobile:** the Godot Compositor is supported, but performance and GPU feature support depend on the device.
- **Compatibility:** not supported by the Compositor; do not use this renderer for this plugin.

See the official Godot 4.8 documentation:
- [Compositor](https://docs.godotengine.org/en/4.8/tutorials/rendering/compositor.html)
- [CompositorEffect](https://docs.godotengine.org/en/4.8/classes/class_compositoreffect.html)
- [RenderingDevice](https://docs.godotengine.org/en/4.8/classes/class_renderingdevice.html)
- [RenderSceneData](https://docs.godotengine.org/en/4.8/classes/class_renderscenedata.html)
- [RDShaderFile](https://docs.godotengine.org/en/4.8/classes/class_rdshaderfile.html)

### Known compatibility notes

- `CompositorEffect` is still marked **experimental** by Godot. Its rendering integration may change in future engine versions.
- The effect defaults to `EFFECT_CALLBACK_TYPE_PRE_TRANSPARENT`. This is callback stage `3` in Godot 4.8.
- The upstream repository has an open report about `POST_TRANSPARENT` being reset at runtime in **Godot .NET 4.8 Dev 6** ([upstream issue #38](https://github.com/Bonkahe/SunshineClouds2/issues/38)). This fork has not reproduced or resolved that report; it does not establish that the same behavior occurs in the stable Godot 4.8 release.
- The shader include `CloudsInc.comp` contains version-dependent definitions. On first editor startup, the plugin checks the engine version, updates those definitions when needed, and requests shader reimports. Allow the editor to finish importing before testing the effect.
- The editor dock currently uses Godot's legacy `add_control_to_dock()` / `remove_control_from_docks()` API. These methods are deprecated in Godot 4.8 but remain part of the documented API. Replacing this dock implementation requires a separate migration and has intentionally not been mixed into this compatibility pass.

## Features

The upstream system provides:

- Fully volumetric clouds, with configurable rendering distance.
- Procedural cloud generation.
- Editable cloud density and color masks.
- Editor painting tools for shaping clouds and tinting regions.
- Resolution scaling and depth-aware rendering options.
- Visual controls for soft or more stylized cloud appearances.
- Directional and point-light data integration.
- MSAA-specific shader paths.

These are inherited upstream capabilities. Their operation in Godot 4.8 remains subject to the runtime verification described above.

## Installation

1. Clone or download this repository into a Godot project, or copy the `addons/SunshineClouds2` directory into your project's `res://addons/` directory.
2. Open the project with **Godot 4.8** and select the **Forward+** renderer for desktop testing.
3. Enable **SunshineClouds2** under **Project → Project Settings → Plugins**.
4. Add a `SunshineCloudsDriverGD` node to your scene.
5. Ensure the scene contains a `WorldEnvironment` node.
6. Select the driver and press **Generate Clouds Resource**.
7. Add at least one `DirectionalLight3D` to the driver's **Tracked Directional Lights** array.
8. Allow the editor to complete the first-run shader version check and reimport process.

The editor dock also provides controls for cloud mask configuration and painting.

## Previews

The screenshots and preview captures below are inherited from the upstream project.

![Cloud environment preview](githubstuff/PreviewGif_Environment.gif)

![Cloud editor tools preview](githubstuff/PreviewGif_Tools.gif)

![Cloud preview 1](githubstuff/ScreenShot1.png)

![Cloud preview 2](githubstuff/ScreenShot2.png)

## Tutorials

- [Beginner tutorial](https://www.youtube.com/watch?v=aEDDkGIfwDY)
- [30-minute deep dive](https://www.youtube.com/watch?v=hqhWR0CxZHA)

## Generative AI disclosure

A substantial part of the ongoing maintenance and compatibility work in this fork is developed with the assistance of **generative AI tools**. This includes compatibility research, source-code review, debugging assistance, proposed code changes, and documentation.

The maintainer reviews the suggestions and decides which changes are committed. AI-assisted output is not assumed to be correct: compatibility statements are checked against documentation, and runtime claims are only made after actual testing.

This disclosure refers to work on **this fork**. It is not a claim that the original Sunshine Clouds 2 implementation was created with generative AI.

## Credits and upstream project

All original implementation, design, and assets belong to the upstream project and its contributors.

- **Original author:** [Bonkahe (David House)](https://github.com/Bonkahe)
- **Original repository:** [Bonkahe/SunshineClouds2](https://github.com/Bonkahe/SunshineClouds2)
- **Original asset listing:** [Godot Asset Library #4079](https://godotengine.org/asset-library/asset/4079)

Please consult the upstream repository for its contribution history, acknowledgements, and original project updates. This fork preserves the upstream [MIT License](LICENSE), including its original copyright notice.

## Contributing

Bug reports and compatibility findings specific to this fork are welcome. When reporting an issue, include:

- Godot version and renderer (Forward+ or Mobile).
- Operating system and GPU.
- Whether the issue occurs in the editor, during gameplay, or both.
- Relevant error messages from the Godot Output panel.

For issues in the original implementation that are unrelated to this fork's changes, consider reporting them to the [upstream project](https://github.com/Bonkahe/SunshineClouds2/issues).

## License

This fork is distributed under the [MIT License](LICENSE). The original upstream copyright and license notice are retained.
