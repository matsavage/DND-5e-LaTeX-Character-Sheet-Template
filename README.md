# DND 5e LaTeX Character Sheet Template

> LaTeX template to typeset Dungeons and Dragons 5th edition character sheets.

[![Test LaTeX Template](https://github.com/matsavage/DND-5e-LaTeX-Character-Sheet-Template/actions/workflows/test_latex_template.yml/badge.svg?branch=main)](https://github.com/matsavage/DND-5e-LaTeX-Character-Sheet-Template/actions/workflows/test_latex_template.yml)

## Features

* Character and Spell sheets
* Automatic calculation of modifiers and proficiencies
* High degree of customisation available
* Usable in [Overleaf](https://www.overleaf.com/)
* Simplified build with [Nix](https://nixos.org/)
* Targetable as an output in [dungeon-sheets](https://github.com/canismarko/dungeon-sheets)

<img src=https://github.com/matsavage/DND-5e-LaTeX-Character-Sheet-Template/raw/main/aaliyah.png/>

## Usage

### Building a character sheet

It is recommended to look at pre-existing character sheets in the `characters` directory when using this repository for the first time, each text input area of the character sheet is fillable with functions defined in the template, however it may require some trial and error to have the sheet looking as you intend.

### 2024 character sheet

This repository currently provides the original 5e sheet, not the 2024 sheet.
For the 2024 layout, see [Sk1nk's separate template fork](https://github.com/Sk1nk/DND-2024-LaTeX-Character-Sheet-Template).
It uses a different character API: for example, `\AddWeapon` takes four
arguments instead of three, and spells are entered differently. Existing
character files therefore need adapting rather than simply changing the
render command.

Keeping the 2024 sheet in the fork is the safer option for now. If the sheets
are combined later, keep the current render commands and three-argument
`\AddWeapon` compatible, add opt-in 2024 renderers and fields, and reuse shared
calculations only where their rules and inputs agree. Integration would also
need centered page layouts, configurable colours and image backgrounds,
positioned inputs, examples, and regression tests for both editions. The
[experimental 2024 branch](https://github.com/matsavage/DND-5e-LaTeX-Character-Sheet-Template/tree/114-update-to-include-dnd-2024-template)
contains the initial artwork, but is not a finished, populated template.

## Compilation

### Overleaf

This package can be used as-is with Overleaf.

Steps for running on Overleaf:
* Download latest version of the repo for overleaf from the [`releases`](https://github.com/matsavage/DND-5e-LaTeX-Character-Sheet-Template/releases) tab
* Create a new project in Overleaf via a zip upload
* Change the the engine to `LuaLaTeX`

You should then be able to compile any of the example characters in the `characters/` directory.

### Nix

A nix flake is a reproducible way to describe the building process to [nix](https://nixos.org/).
See https://nixos.org/download.html, on how to install nix.
Afterwards running `nix build` in the repository will result in a successful build.

Flakes and Nix-Commands are still experimental, so they must be enabled
as described at https://nixos.wiki/wiki/Flakes#Enable_flakes.

### Makefile

The example or specific character sheets can be compiled using the following `make` commands:

``` console
make build                               # Will compile all characters

make build_character CHARACTER=unnamed   # Will compile the example "unnamed" character

make develop                             # Will drop you into a shell with all dependencies installed
```

### GitHub Action

This repository contains a GitHub action which will build all pages in the `characters/` directory and upload them as an artifact to the workflow run.

## Customisation

There are a large number of character sheet customisation options available in [`dndtemplate.sty`](https://github.com/matsavage/DND-5e-LaTeX-Character-Sheet-Template/blob/main/dndtemplate.sty) which acts a central location to modify colour and opacity for a number of character sheet elements.

## Dependencies

This package requires LaTeX and (optionally) the [DnD 5e LaTeX Template](https://github.com/rpgtex/DND-5e-LaTeX-Template). I recommend using the [instructions](https://github.com/rpgtex/DND-5e-LaTeX-Template/tree/355b9ced1b42324574c2c4e28f9783f29c760a20#dependencies) provided with this package to set up your environment if not using overleaf, nix or the GitHub action in this repository.

## Credits

* This package was generated from the standard Wizards of the Coast [PDF character sheet](https://media.wizards.com/2016/dnd/downloads/5E_CharacterSheet_Fillable.pdf) template
