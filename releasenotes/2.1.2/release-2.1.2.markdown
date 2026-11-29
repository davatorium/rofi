# 2.1.2

Another small bug-fix release.

## Contributors

Big thanks to everybody contributing to this release.

- SardemFF
- Lbonn
- Rasi
- oa6nick

## Changelog

- Wayland: Fix click-to-exit location offset signs
- [DMenu] Do not change selection when quitting dmenu
  Thanks to oa6nick for finding this issue.
- [IconFetcher] When a query gets aborted, and re-requested actually start it again.
  (#2363)
- [RofiIconFetcher] Secure for a possible race condition.
  The current machines memory model does not guarantee ordering.
  Use atomic operations to force this.
  Not sure this is a fix for the issue.

- wayland: fix race with wlr layer configuration

  A single wl_display_roundtrip does not guarantee that the layer will be
  ready after that. In some conditions we would then start the view
  without a layer which led to hangs or crashes (observed on somewm)

- Fix compilation warnings
  - benign memory leak
  - include ordering that cause macro redefinition warnings

- [DOC] Explain drun launching process better. (#2355)
