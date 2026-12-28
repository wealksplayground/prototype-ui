# Prototype UI

509 images and 59 components to make the interface of a game, for Unity, Unreal Engine and any program that uses PNG files.
Free, also for commercial games.

<!-- Only in the repository -->
![The HUD made with the pack, over a street](Images/HUD.png)

The street is from another pack, [Prototype Environment](https://github.com/wealksplayground/prototype-environment).
<!-- End of only in the repository -->

---

## What it contains

| Category | Images | What they are |
|---|---|---|
| Buttons | 25 | Five styles and tabs: normal, hover, pressed and disabled |
| Panels | 21 | Windows, headers, notifications, tooltips and dividers |
| Controls | 34 | Check boxes, radio buttons, switches, sliders, text fields and lists |
| Bars | 10 | Health, energy and progress, straight, round and in segments |
| Slots | 6 | Slots of the inventory and their badge |
| HUD | 20 | Crosshairs, minimap, hearts, stars, damage and waypoints |
| Icons | 198 | 99 drawings of objects and actions, for dark and for light backgrounds |
| Glyphs | 83 | White symbols for buttons and menus: play, save, settings... |
| Prompts | 104 | Keys, mouse and gamepad buttons |
| Cursors | 6 | Arrow, hand, text, move and forbidden |
| Brand | 2 | The icon of Wealk's Playground. [It is not under the license of the pack](#license) |

- **Drawn at double size**, for screens of 1920 × 1080: they look sharp at that size and up to 4K.
- **65 images stretch without deforming**, because their borders are already marked in Unity and Unreal.
- In Unity and Unreal, **59 components ready to use**: buttons, windows, bars, sliders, prompts...
- **Five screens as an example**: main menu, HUD, inventory, dialogue, and one with all the components.
- **Two fonts**: Bebas Neue for the titles and DM Sans for the text.

<!-- Only in the repository -->
| Main menu | Inventory |
|---|---|
| ![The main menu, with its settings](Images/Menu.png) | ![The inventory, with the details of an object](Images/Inventory.png) |
<!-- End of only in the repository -->

---

## Download

| For | File |
|---|---|
| Unity | [PrototypeUI-Unity.unitypackage](https://github.com/wealksplayground/prototype-ui/releases/latest/download/PrototypeUI-Unity.unitypackage) |
| Unreal Engine | [PrototypeUI-Unreal.zip](https://github.com/wealksplayground/prototype-ui/releases/latest/download/PrototypeUI-Unreal.zip) |
| Godot, web and other programs | [PrototypeUI-PNG.zip](https://github.com/wealksplayground/prototype-ui/releases/latest/download/PrototypeUI-PNG.zip) |

---

## Installation

### Unity

You need Unity 6000.3 or later, in a project with the Input System. It works with the Universal Render Pipeline (URP) and
with the Built-in one.

1. Select **Window > TextMeshPro > Import TMP Essential Resources**, and then **Import**. The texts need them.
2. Select **Assets > Import Package > Custom Package...** and choose the file. In Unity 6000.7 the menu is
   **Assets > Import Asset Package...**.
3. Select **Import**.
4. In **Edit > Project Settings... > Editor**, in **Sprite Atlas**, set **Mode** to **Sprite Atlas V2 - Enabled**. The images
   are also seen without this, but then each one is drawn on its own, and the game is slower.

Everything is in `Assets/Wealk's Playground/UI/Prototype`. Open `Scenes/SC_UI_Overview` to see all the components, and drag
them to your Canvas from `Prefabs`.

### Unreal Engine

You need Unreal Engine 5.9.

1. Close the editor.
2. Extract the ZIP in the `Content` folder of your project, so that you have `Content/PrototypeUI`.
3. Open the project.

Open `Maps/Lvl_UI_Overview` and press **Play** to see all the components. To use them, open your Widget Blueprint and drag
them from **User Created**, in the **Palette**. If you want to move the folder, do it from the Content Browser.

### Other programs

The ZIP has the images in the folder of their category, the two fonts, and the same images, except the cursors, joined in
four atlases. Next to each atlas, a JSON file in the format of TexturePacker says the position, the borders and the center of
its images.

---

## License

[Creative Commons Attribution 4.0](LICENSE.txt). You can use the images and the components, change them and share them,
also in commercial games. In exchange, name the author in the credits of your game, in its store page or in its README.
This is enough:

```text
"Prototype UI" by Wealk's Playground (https://wealksplayground.com)
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
```

If you change them, say so too: for example, "modified by" and your name.

Two things have their own rules:

- **The icon of Wealk's Playground**, in the two images of the category Brand and in the component Logo, is not under this
  license. You can leave it in the pack if you share it, but do not use it in your game: put yours in its place, also in the
  main menu of the example.
- **The fonts**, Bebas Neue and DM Sans, are by other authors and have the SIL Open Font License 1.1. You can use them in
  commercial games. Its text is next to each font.

Questions and problems: [issues](https://github.com/wealksplayground/prototype-ui/issues). Made by
[Wealk's Playground](https://wealksplayground.com).

Prototype UI is not sponsored by or affiliated with Unity Technologies, Epic Games, Inc. or their affiliates. Unity is a
trademark or registered trademark of Unity Technologies or its affiliates in the U.S. and elsewhere. Unreal is a
trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.
