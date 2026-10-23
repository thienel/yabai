# macOS 27 (Golden Gate) on Apple Silicon

This fork adds experimental macOS 27 scripting addition support. **Space focus worked on macOS 27.0.1 (26A434)**; its Dock SHA-256 is `b704affba65f732ffd6676c3bb22c94abc737ee73af8bdf29a5ef02650cde33e`. The Dock signatures matched both `arm64e` slices. Space creation and destruction have not been live-tested on this build. Moving a Space between displays is disabled.

## Before installing

- Install Xcode Command Line Tools with `xcode-select --install` if needed.
- Loading the scripting addition requires SIP's **Filesystem Protections** and **Debugging Restrictions** to be disabled in macOS Recovery. `csrutil disable` disables SIP more broadly. See the [upstream yabai guide](https://github.com/asmvik/yabai/wiki) before changing this setting.
- Apple Silicon also needs the `-arm64e_preview_abi` boot argument. Check `nvram boot-args` first. If it contains other arguments, preserve them when adding this one. Otherwise run `sudo nvram boot-args="-arm64e_preview_abi"`. **Reboot**, then confirm it is active with `sysctl -n kern.bootargs`.

## Build, sign, and run

```sh
git clone https://github.com/thienel/yabai.git
cd yabai
make
security find-identity -v -p codesigning
```

Choose a valid code signing identity from the last command. An existing Apple Development identity works; alternatively create a self-signed Code Signing certificate in Keychain Access. Replace the example value below with its 40-character SHA-1 hash:

```sh
SIGNING_IDENTITY=YOUR_40_CHARACTER_SHA1_HASH
codesign --force --sign "$SIGNING_IDENTITY" --identifier com.asmvik.yabai ./bin/yabai
codesign --verify --verbose=2 ./bin/yabai
./bin/yabai --start-service
./bin/yabai -m query --spaces
sudo ./bin/yabai --load-sa
sudo ./bin/yabai --load-sa
ls -l "/tmp/yabai-sa_$(id -un).socket"
./bin/yabai -m space --focus 1
```

Grant `bin/yabai` access in **System Settings → Privacy & Security → Accessibility** when prompted, then restart the service. The first `--load-sa` may only install/update the payload and restart Dock; the second loads it. Use the Space index shown by `query --spaces` and confirm that the active Space changed. Run service commands as your regular user; only `--load-sa` needs `sudo`.

If an old installation's LaunchAgent still points elsewhere, run `./bin/yabai --stop-service`, `./bin/yabai --uninstall-service`, then `./bin/yabai --start-service`. The LaunchAgent points to this checkout's `bin/yabai`, so keep the checkout at a stable path.

## Updates and common errors

After `git pull --ff-only`, stop the service, run `make`, **sign the new binary with the same identity**, start the service, and run `sudo ./bin/yabai --load-sa` twice. Load the scripting addition again after a reboot or Dock restart.

| Symptom | Check |
| --- | --- |
| `failed to connect to socket` | Run `./bin/yabai --start-service`; inspect `launchctl print "gui/$(id -u)/com.asmvik.yabai"` and `/tmp/yabai_$(id -un).err.log`. |
| Missing `-arm64e_preview_abi` | Check `sysctl -n kern.bootargs`; the NVRAM change needs a reboot. |
| No `yabai-sa` socket | Run `--load-sa` again after installation; check SIP and the active boot argument. |
| Accessibility prompt repeats | Re-sign with the same identity after rebuilding and restart the service. |
| Focus does not switch | Use `./bin/yabai` for query and focus, confirm the payload socket, and check the target index. |

For configuration and shortcuts, see [`examples/yabairc`](../examples/yabairc), [`examples/skhdrc`](../examples/skhdrc), and the [command reference](yabai.asciidoc).

This work builds on findings from [AhsanFazal](https://github.com/AhsanFazal/yabai/commit/49c2d035aa0a7d99f6ebf7f7d327972d6a707bb4) and [LCS-Dev-Ergos](https://github.com/LCS-Dev-Ergos/yabai/compare/master...fix/macos-27-scripting-addition). New macOS betas may need new Dock signatures.
