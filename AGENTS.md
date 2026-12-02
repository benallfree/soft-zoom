# Soft Zoom

Third-party macOS filter plugin for OBS Studio. Usage and features: `README.md`.

## Post-build install (macOS)

OBS loads plugins from the user Application Support folder, not from `build_macos/`. A green build in the repo is not loaded until the bundle is copied there.

### Required after every successful build

When you build in this repo, install before telling the user to test in OBS. Prefer the project script (build + install):

```bash
./scripts/build-and-install-macos.sh
```

If the user already ran `cmake --build` and only needs install, copy from `build_macos/rundir/RelWithDebInfo/obs-soft-zoom.plugin` (fallback: `build_macos/RelWithDebInfo/obs-soft-zoom.plugin`) into `~/Library/Application Support/obs-studio/plugins/`. Prefer `rundir` (post-build ad-hoc sign from CMake).

### Verify

Confirm the installed binary is newer than the build you just ran, or that it contains expected strings (e.g. recent log markers):

```bash
ls -la "$PLUGIN_DST/obs-soft-zoom.plugin/Contents/MacOS/obs-soft-zoom"
```

### Do not

- Assume OBS picked up changes without this copy step.
- Skip install because the user already has an older release in Application Support.

Remind the user to **fully quit and reopen OBS** after install. Do not restart OBS for them unless they ask.
