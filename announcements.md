Download the `arm64` disk image for Apple silicon, `x86_64` for Intel Macs.
Open it and drag the app to Applications.

These builds are signed ad hoc, not notarized, so run this once before the
first start, or macOS reports the app as damaged:

```bash
xattr -cr /Applications/Chromium.app
```

After that the browser updates itself. See the
[README](https://github.com/Grabzy-CC/grabzy-chromium#macos).
