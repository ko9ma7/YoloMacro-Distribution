# VisionFlow Studio 2.9.5

## Capture a fixed rectangle with one click

In **Settings → 새 이미지 작업 기본값 → 고정 크기 클릭**, set the width and height in pixels and select **기본값 저장**. Dragging is the default. Fixed capture starts at 32×32 px and accepts 8–8192 px per side. Click the center of an icon, adjust with the arrow keys, then press Enter. Enable **클릭 즉시 저장** to save on click. Near an edge the rectangle shifts inside the frame. Reduce the dimensions if the rectangle exceeds the frame.

New search images require at least 8×8 px. For small targets, capture distinct shapes at the same size they appear on screen. Recapture after a zoom change. Rotation and scale search require at least 17×17 px.

## Defaults for new image steps

In Settings → 새 이미지 작업 기본값, choose where to insert each new step, the mouse action, movement style and speed, hold time, post-action delay and repeat count. For a wheel action, choose the direction and ticks per request. Select 기본값 저장 to save. To restore the original values, select 초기값 복원 and then 기본값 저장.

Select an image step without key input, then choose **선택 작업에서 가져오기 → 기본값 저장** in Settings. This keeps your insertion preference and skips extra actions.

Insert below the selected step or append to the end of the root list. In selection mode, selecting a folder appends inside it. Quick image steps and new blank steps use these defaults. You can override the action in the visual target wizard. Existing steps keep their settings when you recapture an image. Version 2.9.5 keeps a separate settings profile.

Repeated scrolling now honors pause before the next request. New scroll actions include the requested waits in the timeout. Existing deadlines stay unchanged. Find-only mode blocks saving when additional actions remain. Choose the sequence-only option to retain them. Action logs omit the configured key text.

For an image-triggered chain, enter W S D A and split the keys into steps. Edit the delay before each key. Use key capture for chords such as Ctrl+C. [Examples and design (Korean)](docs/IMAGE_INPUT_DESIGN_2.9.2.md)

[Download for Windows x64](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.5/VisionFlow-Studio-v2.9.5-win-x64.zip) · [Checksum](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.5/VisionFlow-Studio-v2.9.5-win-x64.zip.sha256) · [Korean manual](docs/USER_MANUAL_2.9.5.md) · [Release notes](docs/VISIONFLOW_STUDIO_2.9.5.md)

Install .NET 8 Desktop Runtime x64. Extract the entire ZIP into a new directory and run VisionFlowStudio.exe. Settings and drafts are isolated. Copy existing projects with their images and try observation mode first.

In Actions → Add Scroll, set direction, ticks, repeat count and interval separately. For five downward steps use 1 tick, 5 repeats and 0.5 seconds. Legacy actions default to one request.

The app also releases template file locks, preserves the selected overwrite path and reports why a run stopped. Automatic analysis requires at least 8×8 pixels and rotation matching requires 17×17. Use the step editor for wheel direction, repeat count and branches.

Windows capture only. External memory reads and DLL injection are unsupported. Keep your previous installation for projects that rely on these options. Extended use and foreground switching still need field testing. Manual installation only, without code signing or automatic updates.

SHA-256 `b7735c58cb2ca21e152412cd824c617a2aa65bf34a790b592bfa6d98b2087185`

[Previous releases](https://github.com/ko9ma7/YoloMacro-Distribution/releases) · [Activation](docs/UNIFIED_WEB_ACTIVATION.md) · [한국어](README.md)
