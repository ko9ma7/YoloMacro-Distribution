# VisionFlow Studio 2.9.7

**Search range** defaults to the captured rectangle with 2 px on each side, clipped to the frame. Choose 0, 1 or 2 px in Settings → 새 이미지 작업 기본값 → 자동 ROI. Turn off the restriction for moving targets. For existing full-frame steps, set the search area manually or recapture with the restriction enabled.

## Set the default click and fit the capture window

Go to **설정 → 새 이미지 작업 기본값 → 이미지를 찾으면**, choose **자연스러운 클릭** for a natural click or **자연스러운 이동** to move without clicking, then select **기본값 저장**. Existing steps keep their actions.

The capture window fits the whole target by default. After zooming in, select **화면 맞춤** to resume fitting. Collapse the preview and expand the log to give it the remaining window height. **작은 이미지 저장 전 확인** is off by default. The status area still warns about low detail. Both dimensions must be at least 8 pixels.

## Crop a captured image

Right-click a step or open its settings and select **저장 이미지 자르기**. Select the area to keep and check the preview. Saving creates a new file and preserves the original. In the built-in image editor, use **영역 자르기** to remove background. To resize the whole image, turn on **비율 유지**, enter the desired pixel dimensions and select **크기 적용**.

The search region stays the same. An asymmetric crop can move the center of the match, so check the click position before running a loop. Turn off **클릭 즉시 저장** if you want to edit a new capture before saving.

## Capture a fixed rectangle with one click

In **Settings → 새 이미지 작업 기본값 → 고정 크기 클릭**, set the width and height in pixels and select **기본값 저장**. Dragging is the default. Fixed capture starts at 32×32 px and accepts 8–8192 px per side. Click the center of an icon, adjust with the arrow keys, then press Enter. Enable **클릭 즉시 저장** to save on click. Near an edge the rectangle shifts inside the frame. Reduce the dimensions if the rectangle exceeds the frame.

New search images require at least 8×8 px. For small targets, capture distinct shapes at the same size they appear on screen. Recapture after a zoom change. Rotation and scale search require at least 17×17 px.

## Defaults for new image steps

In Settings → 새 이미지 작업 기본값, choose where to insert each new step, the mouse action, movement style and speed, hold time, post-action delay and repeat count. For a wheel action, choose the direction and ticks per request. Select 기본값 저장 to save. To restore the original values, select 초기값 복원 and then 기본값 저장.

Select an image step without key input, then choose **선택 작업에서 가져오기 → 기본값 저장** in Settings. This keeps your insertion preference and skips extra actions.

Insert below the selected step or append to the end of the root list. In selection mode, selecting a folder appends inside it. Quick image steps and new blank steps use these defaults. You can override the action in the visual target wizard. Existing steps keep their settings when you recapture an image. Version 2.9.7 keeps a separate settings profile.

Repeated scrolling now honors pause before the next request. New scroll actions include the requested waits in the timeout. Existing deadlines stay unchanged. Find-only mode blocks saving when additional actions remain. Choose the sequence-only option to retain them. Action logs omit the configured key text.

For an image-triggered chain, enter W S D A and split the keys into steps. Edit the delay before each key. Use key capture for chords such as Ctrl+C. [Examples and design (Korean)](docs/IMAGE_INPUT_DESIGN_2.9.2.md)

[Download for Windows x64](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.7/VisionFlow-Studio-v2.9.7-win-x64.zip) · [Checksum](https://github.com/ko9ma7/YoloMacro-Distribution/releases/download/v2.9.7/VisionFlow-Studio-v2.9.7-win-x64.zip.sha256) · [Korean manual](docs/USER_MANUAL_2.9.7.md) · [Release notes](docs/VISIONFLOW_STUDIO_2.9.7.md)

Install .NET 8 Desktop Runtime x64. Extract the entire ZIP into a new directory and run VisionFlowStudio.exe. Settings and drafts are isolated. Copy existing projects with their images and try observation mode first.

In Actions → Add Scroll, set direction, ticks, repeat count and interval separately. For five downward steps use 1 tick, 5 repeats and 0.5 seconds. Legacy actions default to one request.

The app also releases template file locks, preserves the selected overwrite path and reports why a run stopped. Automatic analysis requires at least 8×8 pixels and rotation matching requires 17×17. Use the step editor for wheel direction, repeat count and branches.

Windows capture only. External memory reads and DLL injection are unsupported. Keep your previous installation for projects that rely on these options. Extended use and foreground switching still need field testing. Manual installation only, without code signing or automatic updates.

SHA-256 `b58fa8ad0d6b64f53db3dac531b1ea0ded0adce49817dfdfc07518a49715e59a`

[Previous releases](https://github.com/ko9ma7/YoloMacro-Distribution/releases) · [Activation](docs/UNIFIED_WEB_ACTIVATION.md) · [한국어](README.md)
