# Reqster changes to gpui-component 1.0.0

The `reqster-1.0` branch is the v1.0.0 release commit (be055068) plus the
changes below, which Reqster needs.

The mouse cursor is the hand on everything that can be pressed:

- `src/button/button.rs`: every enabled button shows the hand (before, only
  link and text buttons did). This covers the X that closes dialogs, the X
  on notifications and the X that clears a field.
- `src/menu/menu_item.rs`: enabled menu items show the hand.

Text sizes follow Reqster's type scale (11, 12, 14 and 15 px) plus the
step chosen in Settings > Text size:

- `src/text_scale.rs` (new): holds that step; `text_px(base)` adds it.
- `src/sizing.rs` (input and button text), `src/button/toggle.rs`,
  `src/tab/tab.rs`, `src/input/group.rs`, `src/input/token.rs`,
  `src/menu/menu_item.rs`, `src/menu/popup_menu.rs`, `src/dialog/title.rs`,
  `src/dialog/description.rs` and `src/kbd.rs` use `text_px` in place of
  `text_xs`, `text_sm` and `text_base`.
- `src/lib.rs` exports the `text_scale` module.

To move to a newer release: rebase this branch onto that release commit.

The optional GPUI Fast backend is removed from the manifests of gpui-kit,
gpui-base, gpui-component and gpui-kit-assets (the `gpui-fast` features stay,
empty). Reqster builds on the default backend, and GPUI Fast 0.1.23 needs
icu_properties 2.4 while boa_engine 0.22, Reqster's script engine, pins 2.3.
Cargo resolves optional dependencies too, so the two could not share a lock
file. Drop this change once boa allows icu_properties 2.4.
