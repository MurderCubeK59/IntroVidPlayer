# Introduction Video Player

**IntroVidPlayer** (Introduction Video Player) plays an introduction video across your displays after Windows has finished loading.
Download the application from the [Releases](https://github.com/MurderCubeK59/IntroVidPlayer/releases) page.

## What it does

- Waits for the Windows desktop to load before starting.
- Displays the video full-screen across connected displays.
- Temporarily blocks keyboard and mouse input, except for **Ctrl+Alt+Delete**.
- Fades out when the video finishes.
- Lets you trigger an early fade-out with **Ctrl+X+C**.
- Plays `video.mp4` from the same folder as the executable instead of the default video, if that file is present.

## Configuration

The "options.txt" file lets you customize playback. If the file is deleted, the executable uses its built-in default settings.

| Setting | Default | Description |
|---|---:|---|
| `Loop` | `false` | When `true`, the video restarts instead of fading out when it ends. |
| `WaitForDesktop` | `true` | Waits for the Windows desktop to load before playback. |
| `FillScreen` | `true` | Fills the screen, cropping edges if needed. When `false`, shows the full video with black bars if needed. |
| `MinStartDelay` | `1` | Minimum start delay. |
| `MaxStartDelay` | `60000` | Maximum start delay. |
| `FadeTime` | `0.5` | Fade-out duration in seconds. |
| `Volume` | `100` | Program volume, from `0` to `100`. |
| `SystemVolume` | `100` | Windows volume while the video plays. Set to `-1` to leave system volume unchanged. |
| `AllDisplay` | `true` | Shows the video on all displays. Audio plays only on the main display. |
| `FadeOnInput` | `false` | Any key press or mouse movement fades the video away |

## Command-line usage

All settings can also be passed as command-line arguments. Use the setting name after `--` and provide its value.

Example:
```cmd
IntroVidPlayer.exe --FadeTime 0.5 --Video "VID.mp4"