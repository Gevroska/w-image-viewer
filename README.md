![](logo.png)

# W Image Viewer

**W Image Viewer** is a simple yet powerful image viewer.

## Key features

- Extensive image format support (including RAW images).
- Advanced image scaling capabilities.
- Color management.
- GPU rendering (using DirectX 11).
- Simple to use.
- Fast and lite.
- Portable.

## Requirements to run

Microsoft Visual C++ 2022 Redistributable x64

## Download

Download the Windows x64 executable or portable ZIP from the
[latest release](https://github.com/Gevroska/w-image-viewer/releases/latest).
The ZIP includes the manual and license notices. SHA-256 checksums are provided
with each release.

Builds of the latest source are also available as downloadable artifacts in
[GitHub Actions](https://github.com/Gevroska/w-image-viewer/actions/workflows/windows.yml).

## What's new in 2.2.0

- Open JPEG XL and AVIF images alongside other supported formats in filename order.
- Move the mouse to reveal the previous and next buttons. They fade after two
  seconds of inactivity and stay visible while the pointer is over a button.
- Apply all eight EXIF orientations automatically. If you disable camera
  orientation, you can align the long edge of each image with the monitor.
- Open files in a maximized window by default. You can turn this off in Settings.
  Browsing keeps the current window size. Fullscreen uses one monitor and
  restores the previous window placement when you exit.

This release also improves recovery from failed image loads, file selection in
case-sensitive folders, long-path handling, color accuracy when scaling images,
and the transparency grid after rotation.

The viewer displays SDR still images. AVIF decodes to 8-bit RGB(A) and animated
JPEG XL files display their first complete frame.

## Documentation

[User manual](MANUAL.md)  
[Compilation](COMPILE.md)
