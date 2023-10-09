![Song Select](https://user-images.githubusercontent.com/87451413/235664936-c03bf8fe-25f4-432f-8733-8aeea9cc3ea2.png)

_Default Song Select_

# About

This document explains the features of the Song Select file.

As of now, this file only supports the 16:9 aspect ratio.

# Master Templates

This file has 2 Master Templates:

## Song Select

### Editing the Song Select

To edit the Song Select, double-click the "Open Master Template" layer's **thumbnail**, that will open the template and then you can start editing.

![Song Select Master Template Layer](https://user-images.githubusercontent.com/87451413/235664500-9121f3de-e08f-48a6-8990-f5350bc838fe.png)

_Song Select Master Template Layer_

Once you finish working, you can save the template like any normal file and wait for the main file to update. 

### Editing Group / Sort and Quick Sort Options

The Quick Sort and Group / Sort dropdown menus are located under Main > selection-mode > Main > GS & QS

![Group / Sort and Quick Sorts](img/gs_qs.png)

_Group / Sort and Quick Sorts_

## Mode Selection

### Editing Mode Selection

Same as the Song Select, the Mode Selection has a [Master Template](master-template), located under Main > Mode Select Medium in the template.

# Elements

## mode-osu / taiko / fruits / mania-small

Used to skin the top of the Song Select 

Located under Main > Mode Select Small in the template.

This element is partially handled by its [Master Template](#editing-the-song-select)

## mode-osu / taiko / fruits / mania-med

Shown when [selection-mode-over](#selection-mods--random--options) is clicked

Located under Main > Mode Select Medium in the template.

This element is handled by its [Master Template](#editing-mode-selection)

## mode-osu / taiko / fruits / mania

Pulses in the middle of the screen and in the [Ranking Panel](ranking-panel)

Located under Mode Icons in the template.

## selection-mode 

Used as the bottom and part of the top of the Song Select 

This element is handled by its [Master Template](#editing-the-song-select)

## selection-mods / random / options

Used to skin the Mode, Mods, Random, and Options buttons. In Slate, these files are baked into the [Song Select Master Template](#editing-the-song-select) instead.

## selection-mode / mods / random / options-over

Appears when its respective selection button is hovered with the cursor

Located under Buttons Over in the template.

## menu-button-background

This image is used as the background on the beatmap difficulties shown in the Song Select carrousel

## star

This is the texture for the particles that fly behind [menu-button-background](#menu-button-background)

## menu-back

Back button, can  be overridden if an animation is present.

This element is handled by its [Master Template](#editing-the-song-select)