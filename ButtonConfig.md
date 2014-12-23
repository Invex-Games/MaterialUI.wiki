[Scripting Reference](https://github.com/InvexGames/MaterialUI/wiki/Scripting-Reference)

### Description
A standard button that can be clicked in order to trigger an event. Includes Inkblots. Raised buttons include shadows.

### Variables

**inkBlotEnabled** (bool) – Is the Ink Blot enabled?
***
**autoInkBlotSize** (bool) - Is the size of the Ink Blot automatically calculated? If true, then the size is the length of the longest side of the parent RectTransform / 1.5
***
**inkBlotSize** (int) – The radius, in pixels, of the ink blot when fully expanded
***
**inkBlotSpeed** (float) – The speed of the Ink Blot animation
***
**inkBlotColor** (Color) – The color of the Ink Blot, does not affect the alpha
***
**inkBlotStartAlpha** (float) – The starting alpha of the Ink Blot
***
**inkBlotEndAlpha** (float) – The ending alpha of the Ink Blot
***
**highlightOnClick** (bool) – Does the button highlight when clicked? The highlight color is dictated by inkBlotColor
***
**highlightOnHover** (bool) – Does the button highlight when hovered over?
***
**shadows **(array) – The shadows that this script controls
***
**shadowNormalSize** (int, range(0,3) ) – The size of the shadows when the button is not being interacted with
***
**shadowHoverSize** (int, range (0,3) ) – The size of the shadows when the button is hovered over / clicked on