Settings, **Appearance** holds the glass. **Motion** holds animation and refresh rate.

## Glass style

One pill picks the layer every panel, menu, dock and card is drawn with.

- **Static** draws solid iOS charcoal surfaces (#1C1C1E). It is the cheapest and looks the same on every device.
- **Dynamic blur** blurs the app's surfaces over static colours, without the liquid lens. The blur needs Android 12 or newer; below that it falls back to solid fills.
- **Liquid Glass** is Apple's layer: an 8dp frost, a gentle colour lift and a shallow lens under a flat tint, with depth shading and a colour fringe at the bend. It needs Android 13 or newer. On an older phone the row says so and the app draws Dynamic blur instead.

The row names what the current layer does. Choosing a mode also keeps the old "Liquid Glass" and "Reduce dynamic blur" flags in step, so a backup or an older install reads the same choice.

Two switches sit under it:

- **Glass performance mode** (only while Liquid Glass is on) drops the lens bend for a wider 16dp frost. Same tint and rim, lighter on the GPU — for phones that feel the refraction shader.
- **Reduce dynamic blur** draws solid fills whatever layer is chosen; the choice underneath is kept. It is a performance and accessibility fallback, not a fourth mode.

The player keeps its artwork and its colours in every mode. Only the app chrome changes.

## Frosted top edge

Pages blur and fade as they scroll under the status bar. Turning it off leaves the top edge flat.

## Motion

- **Reduce animation** freezes decorative motion and simplifies the player and lyric transitions.
- **High performance mode** asks for the screen's fastest refresh rate while the app is open.

## Menus and popups

Menus are the app's own glass panel, grown beside the button or row that opened it. The page dims, and the pressed item lifts above the dim, so the panel shows what it belongs to. The player's menu uses the same panel.

Popups are iOS-style alert cards in the middle of the screen: a title and message above a hairline, buttons in a row below, and an outside tap or Back closes them. Nothing rises from the bottom of the screen.

All three glass modes use the same shapes with different materials.
