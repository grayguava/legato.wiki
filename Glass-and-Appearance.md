# Glass and appearance

Settings, **Appearance** holds the glass. **Motion** holds animation and refresh rate.

## Glass style

One pill picks the layer every sheet, menu, dock and card is drawn with.

- **Static** draws solid iOS charcoal surfaces (#1C1C1E). It is the cheapest and looks the same on every device.
- **Dynamic blur** blurs the app's surfaces over static colours, without the liquid lens. The blur needs Android 12 or newer; below that it falls back to solid fills.
- **Liquid Glass** is Apple's layer: softly frosted, with edges that bend the light and a bright rim. It needs Android 13 or newer. On an older phone the row says so and the app draws Dynamic blur instead.

The row names what the current layer does. Choosing a mode also keeps the old "Liquid Glass" and "Reduce dynamic blur" flags in step, so a backup or an older install reads the same choice.

The player keeps its artwork and its colours in every mode. Only the app chrome changes.

## Frosted top edge

Pages blur and fade as they scroll under the status bar. Turning it off leaves the top edge flat.

## Motion

- **Reduce animation** freezes decorative motion and simplifies the player and lyric transitions.
- **High performance mode** asks for the screen's fastest refresh rate while the app is open.

## Menus and sheets

Every menu dims the page behind it and lifts the pressed row or card above the dim, so a long press shows what it is for. Sheets share one set of chrome: a grabber, a title, 16dp insets, and a short exit with no bounce. All three glass modes use the same chrome with different materials.
