Problems people run into, and what to do about them. If yours is not here, see [[Reporting a problem]].

- [Windows says "Windows protected your PC"](#windows-says-windows-protected-your-pc)
- [The launcher says it cannot find the game](#the-launcher-says-it-cannot-find-the-game)
- [The launcher or game closes as soon as it opens](#the-launcher-or-game-closes-as-soon-as-it-opens)
- [A graphics error: "Limit ... is better than allowed"](#a-graphics-error-limit--is-better-than-allowed)
- [No graphics device, or the wrong one is used](#no-graphics-device-or-the-wrong-one-is-used)
- [The market terminal or item store page stays empty](#the-market-terminal-or-item-store-page-stays-empty)
- [Login fails after several tries in a row](#login-fails-after-several-tries-in-a-row)
- [Linux: the client will not start](#linux-the-client-will-not-start)
- [macOS: "cannot be opened" or no window appears](#macos-cannot-be-opened-or-no-window-appears)
- [The text looks different from the original](#the-text-looks-different-from-the-original)
- [Low frame rate or stutter](#low-frame-rate-or-stutter)

---

## Windows says "Windows protected your PC"

The Windows installer and program are not signed, so SmartScreen warns about them the first few times. Click
**More info**, then **Run anyway**. If you'd rather check the file first, compare it with its line in the release's
`SHA256SUMS.txt`:

```powershell
Get-FileHash .\ModernAnarchyOnline-<version>-windows-x64-setup.exe
```

## The launcher says it cannot find the game

The client needs an installed Anarchy Online: the folder with `cd_image` and `version.id` in it. It looks in the usual
places by itself (`C:\Funcom`, the program folders, Steam). If yours is somewhere else:

- In the launcher, open **SETTINGS**. Under **Anarchy Online folder**, click **Browse** and pick the game's folder.
  A green "The game is there, version ..." line means it is right.
- No game installed? The launcher's **INSTALL** downloads it from Funcom's servers, and **PATCH** brings an
  existing install up to date.
- On Linux and macOS, `play.sh` searches Steam (Proton), Flatpak Steam, Wine and CrossOver. A Steam library on
  another drive is not searched: pass the folder, `./play.sh "/path/to/Anarchy Online"`, or set `MAO_GAME`.

"Not the game's folder: it has no ..." means the folder chosen is the wrong one, often the one above or below the
real game folder.

## The launcher or game closes as soon as it opens

- Update to the latest release first. 0.1.6 fixed the launcher closing a second after opening ("Invalid surface")
  on machines that draw with Direct3D 12.
- Look in `crash.log` (see [[Where files are kept]]). The client writes the reason there when it ends badly, and
  notes it at the next start when a run ended without a clean exit.
- Try another graphics device: see the next sections.

## A graphics error: "Limit ... is better than allowed"

For example:

```
Limit 'max_color_attachments' value 8 is better than allowed 4
```

The graphics device has smaller limits than the client asked for. This was seen on the Raspberry Pi 5 with 0.1.19
and earlier. From the release after 0.1.19 the client asks only for what the device has and draws within it. Update,
and if it still happens, report it with the full message. See [[Environment variables]] for the Raspberry Pi's
graphics switches and the settings that help there.

## No graphics device, or the wrong one is used

- The client needs Vulkan, Direct3D 12 or Metal. Roughly: NVIDIA GTX 600, AMD Radeon HD 7000 or Intel HD 500 and
  newer. Update the graphics driver first.
- A laptop with two graphics chips: pick the stronger one in the launcher's **SETTINGS**. Since 0.1.6 the game itself
  uses the one chosen there, not only the launcher.
- If the launcher cannot start the graphics device at all, it opens on the system's software device so that you can
  still choose another device in its settings.
- As a last resort, `MAO_SOFTWARE_GPU=1` draws everything on the processor. It is very slow, but it shows whether
  the problem is the graphics driver:

  ```powershell
  $env:MAO_SOFTWARE_GPU = "1"; & ".\mao-client.exe" "C:\Funcom\Anarchy Online" play
  ```

  On Linux: `MAO_SOFTWARE_GPU=1 ./play.sh`

## The market terminal or item store page stays empty

- **Windows:** the in-game web pages need Microsoft's WebView2 runtime. Windows 11 has it; on Windows 10 install
  the "Evergreen" WebView2 runtime from Microsoft.
- **Linux:** the in-game web pages are not available yet. The window says so and shows the page's address, which
  you can open in a browser.

## Login fails after several tries in a row

The login servers throttle an account after many logins in a short time. Wait a few minutes and try again.

## Linux: the client will not start

- It needs a Vulkan driver (Mesa's RADV or ANV, or NVIDIA's), ALSA (`libasound2`), `libudev1` and `libxkbcommon`.
  On Debian or Ubuntu:

  ```sh
  sudo apt install mesa-vulkan-drivers libasound2 libudev1 libxkbcommon0
  ```

  (On newer Ubuntu releases the ALSA package is `libasound2t64`.)
- The Linux builds need glibc 2.35 or newer (Ubuntu 22.04, Debian 12 and later).
- Make the AppImage executable before running it: `chmod +x ModernAnarchyOnline-*.AppImage`.
- Start it from a terminal to see what it prints, and include that in a report.

## macOS: "cannot be opened" or no window appears

- The `.dmg` is signed and notarized and should open normally. The `.tar.gz` is not: clear its quarantine flag,
  `xattr -dr com.apple.quarantine ModernAnarchyOnline`, or allow it in System Settings, Privacy & Security.
- macOS 11 or newer is needed.

## The text looks different from the original

The interface uses Verdana like the original. Windows and macOS have it. On Linux, install the Microsoft core
fonts (`ttf-mscorefonts-installer` on Debian and Ubuntu); without them a fallback font is used.

## Low frame rate or stutter

- Update the graphics driver and check that the stronger graphics chip is chosen (see above).
- Lower the render scale, antialiasing or the modern effects in the launcher's **SETTINGS**. In the game,
  `/setoption render_scale 0.7` draws at 70% and scales the picture up.
- The first visit to a zone decodes its textures, so the first load is slower than later ones.
