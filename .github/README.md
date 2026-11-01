<img width="512" height="512" alt="1002788563" src="https://github.com/user-attachments/assets/c07edf5d-4324-492f-9ada-edf544aa3d50" />

<h1 align="center">FristOneRR-wrapper (official panvk)</h1>

<p align="center"><b>The Vulkan wrapper made for the FristOneRR PanVK driver:<br>
DXVK (D3D8–D3D11) and vkd3d-proton (D3D12) in Winlator, 32-bit and 64-bit.</b></p>

<p align="center">
<a href="../../releases">Download</a> |
<a href="#install">Install</a> |
<a href="https://github.com/FristOneRR-Admin/FristOneRR-Panvk-Driver">Driver</a> |
<a href="https://github.com/FristOneRR-Admin/FristOneRR-Panvk-Driver/issues">Report a problem</a> |
<a href="https://t.me/FirstOneRR">Telegram</a>
</p>

> Download only from the [Releases](../../releases) page of this repository and check the
> [SHA256](#download-and-sha256). Files from other places are not ours.

<p align="center">
<img alt="latest release v3.1.0" src="https://img.shields.io/badge/latest%20release-v3.1.0-4c1">
<img alt="license MIT" src="https://img.shields.io/badge/license-MIT-007ec6">
<img alt="for FristOneRR PanVK 3.6.0+" src="https://img.shields.io/badge/for-FristOneRR%20PanVK%203.6.0%2B-e05d44">
<img alt="based on bionic-vulkan-wrapper" src="https://img.shields.io/badge/based%20on-bionic--vulkan--wrapper-555">
</p>

<p align="center">
<a href="#about">About</a> |
<a href="#whats-new-in-310">What's new</a> |
<a href="#install">Install</a> |
<a href="#supported-apps">Apps</a> |
<a href="#known-issues">Known issues</a> |
<a href="#credits">Credits</a> |
<a href="#license">License</a>
</p>

---

## About

A Vulkan-on-Vulkan wrapper for Winlator and similar apps, made for the
**[FristOneRR PanVK driver](https://github.com/FristOneRR-Admin/FristOneRR-Panvk-Driver)** on Mali GPUs (kbase).
With it, **DXVK runs D3D8–D3D11** and **vkd3d-proton runs D3D12**, for 32-bit and 64-bit games.

> **Status: 3.1.0.** The official wrapper for FristOneRR PanVK 3.6.0. It is not meant for the stock Mali driver.

It is a fork of **[leegao/bionic-vulkan-wrapper](https://github.com/leegao/bionic-vulkan-wrapper)**
(tag v0.0.5r5). Most of the code is leegao's work and Mesa's. Thank you, leegao!

---

## Download and SHA256

Download only from the [Releases](../../releases) page. Check the SHA256 before installing
(on Android: a file-hash app, or Termux: `sha256sum <file>`).

| File | SHA256 |
|---|---|
| `FristOneRR-Wrapper.zip` (wrapper + `install.bat` + `restore.bat`) | `006fc3d4a48f765b1442e7542f47c58a8ccbb2f63761bed1f943d260a0d6f063` |
| `wrapper-fristonerr.tzst` (same wrapper, tzst package) | `b61cab354a3400cab5ffcc6c4d9312062bc096777d1f9c08e851456a1355b69a` |
| `libvulkan_wrapper.so` (inside the zip / tzst) | `d4aaa03f0f354c3dcbcbc52cd2dfa6899770ba839f3129267eb9894dd1885298` |

If the SHA256 is different, the file is not ours. Don't install it.

---

## What's new in 3.1.0

- **Vulkan 1.1 to 1.4** with FristOneRR PanVK 3.6.0: apps and games that need Vulkan 1.1 up to 1.4 work through the wrapper.
- **DXVK 2.7+ and DXVK 3.x start.** The wrapper no longer hides Vulkan features these DXVK versions need.
- **Easy import from the `.tzst`:** the package now has everything an app needs, so Bannerlator and
  other apps load it right after import, with no extra options to tick.
- **New file names:** `FristOneRR-Wrapper.zip` and `wrapper-fristonerr.tzst`. They stay the same in future
  versions, so you always know which file is ours.
- Everything else works as in 3.0 (32-bit and 64-bit games, D3D12, BCn textures handled by the wrapper
  to save RAM).

---

## Install

You need the **[FristOneRR PanVK driver](https://github.com/FristOneRR-Admin/FristOneRR-Panvk-Driver)**
installed and selected in the container first (3.6.0 or newer).

### Easy install (recommended): `install.bat`

1. Download `FristOneRR-Wrapper.zip` and **extract it** into a folder the container can see
   (for example your phone's `Download` folder, which is usually drive **D:** in Winlator).
   Keep `install.bat`, `restore.bat` and `libvulkan_wrapper.so` together in the same folder.
2. Start the container, open that folder in the Wine file manager and **double-click `install.bat`**.
   - The first time, it saves the app's own wrapper to `Z:\usr\lib\FristOneRR-backup\`.
   - Then it installs FristOneRR-wrapper 3.1.0. Wait for **"Done"** and press a key.
3. **Close the container and start it again.** The new wrapper is loaded on the next start.

**Go back to the app's wrapper:** double-click **`restore.bat`**, then restart the container.
Running `install.bat` again later keeps the first backup; it never overwrites it.

### Other ways

- **`wrapper-fristonerr.tzst`:** for apps that import wrappers from a `.tzst` file (Bannerlator and others).
  Import it, then select it in the container. The app may show the version as "Unknown"; that is normal for imported wrappers.
  After switching wrappers, **close the app completely** before starting it again.
- **By hand:** copy `libvulkan_wrapper.so` into the container at **`Z:\usr\lib\`**,
  replacing the existing file (keep a backup).

---

## Supported apps

| App | Status |
|---|---|
| **Winlator Ludashi** | ✅ Recommended |
| Bannerlator | ✅ |
| Winlator Mali 1.2 (adrenotools) | ✅ |
| GameNative | ✅ |

---

## Known issues

- Some heavy D3D12 games can crash while loading. Use the game's D3D11 mode if it has one.
- Made for FristOneRR PanVK only. With other drivers it may not work correctly.

Report problems in the driver's [Issues](https://github.com/FristOneRR-Admin/FristOneRR-Panvk-Driver/issues)
(include phone, app, DXVK / vkd3d-proton version and the Wine log).

---

## Credits

| Who | Contribution |
|---|---|
| **leegao** | [bionic-vulkan-wrapper](https://github.com/leegao/bionic-vulkan-wrapper), the base of this wrapper, and advice throughout the project |
| **Mesa developers** | The Vulkan runtime and WSI code the wrapper is built on |
| **Claude** (AI assistant by Anthropic) | Development help, debugging and code review |
| **All testers** | Reports and logs |

## Support

☕ Support my work

If you enjoy my projects and would like to support my work, you can buy me a coffee on Ko-fi! Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

Thank you for your support!

[Support on Ko-fi](https://ko-fi.com/fristonerr)

## License

Built from Mesa and bionic-vulkan-wrapper (MIT license).
