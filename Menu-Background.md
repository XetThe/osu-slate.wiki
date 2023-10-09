![menuBackground](https://user-images.githubusercontent.com/87451413/235653824-abb89a9f-cb7f-425c-9367-734b9534c936.png "Default Menu Background")
_Default Menu Background_

# About

This document explains the features of the Menu Background file.

The Menu Background file supports all standard aspect ratios, from 5:4 (Squarest) to 32:9 (Widest).

The file is mostly a guideline of what elements and information should be in the Main Menu, but none of them are really necessary.

While it's not recommended, the file can be cropped if needed to fit a single aspect ratio.

# Content

By default the top left corner contains:
- Skin Name
- Skin Author
- Supported Game modes

The slate template version is located at the bottom left corner.

Supported aspect ratios can be seen in the top right corner, and are the followings:
- 5:4
- 4:3
- 3:2
- 16:10
- 16:9
- 21:9
  - 2560x1080 (64:27)
  - 3440x1440 (43:18)
- 32:9

A letterbox is located at the top and bottom, and serves as a margin for the same letterbox in-game, which contains:
- Top
  - User profile box
  - Now playing
  - Jukebox controls
- Bottom
  - Copyright and ppy logo
  - News banner (occasionally)
  - Random menu tips
  - Supporter / GMT badges

There are 4 concentric circles at the very center of the Background, each representing the variable size of the osu! cookie in the main menu.
From lightest to darkest, they represent:
- osu! cookie size at the start of a beat measure
- osu! cookie size at the end of a beat measure
- osu! cookie size at the start of a beat measure while being hovered
- osu! cookie size at the end of a beat measure while being hovered

This feature makes it easy to see what parts of the background will be covered by the osu! cookie, similar to the art contest templates with a dotted osu! cookie.

# Master Templates

This file doesn't have any Master Templates