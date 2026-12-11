# VisionFlow Studio 2.9.3

Repeated scrolling now honors pause before the next request. New scroll actions include the requested waits in the timeout. Existing deadlines stay unchanged. Find-only mode blocks saving when additional actions remain. Choose the sequence-only option to retain them. Action logs omit the configured key text.

For an image-triggered chain, enter W S D A and split the keys into steps. Edit the delay before each key. Use key capture for chords such as Ctrl+C. [Examples and design (Korean)](docs/IMAGE_INPUT_DESIGN_2.9.2.md)

[Download for Windows x64](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.3/VisionFlow-Studio-v2.9.3-win-x64.zip) · [Checksum](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.3/VisionFlow-Studio-v2.9.3-win-x64.zip.sha256) · [Korean manual](docs/USER_MANUAL_2.9.3.md) · [Release notes](docs/VISIONFLOW_STUDIO_2.9.3.md)

Install .NET 8 Desktop Runtime x64. Extract the entire ZIP into a new directory and run VisionFlowStudio.exe. Settings and drafts are isolated. Copy existing projects with their images and try observation mode first.

In Actions → Add Scroll, set direction, ticks, repeat count and interval separately. For five downward steps use 1 tick, 5 repeats and 0.5 seconds. Legacy actions default to one request.

The app also fixes rotation matching on tiny images, releases template file locks, preserves the selected overwrite path and reports why a run stopped. Automatic analysis requires at least 8×8 pixels and rotation matching requires 17×17. Use the step editor for wheel direction, repeat count and branches.

Windows capture only. External memory reads and DLL injection are unsupported. Keep your previous installation for projects that rely on these options. Extended use and foreground switching still need field testing. Manual installation only, without code signing or automatic updates.

SHA-256 `68f7185bd22537f6052cc85a89d3fe76ed570983799788b4297a415351696262`

[Previous releases](https://github.com/ko9ma7/YoloMacro-Distribution/releases) · [Activation](docs/UNIFIED_WEB_ACTIVATION.md) · [한국어](README.md)
