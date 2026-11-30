[![CI](https://github.com/gilesknap/mcwb/actions/workflows/ci.yml/badge.svg)](https://github.com/gilesknap/mcwb/actions/workflows/ci.yml)
[![Coverage](https://codecov.io/gh/gilesknap/mcwb/branch/main/graph/badge.svg)](https://codecov.io/gh/gilesknap/mcwb)
[![PyPI](https://img.shields.io/pypi/v/mcwb.svg)](https://pypi.org/project/mcwb)
[![License](https://img.shields.io/badge/License-GPLv3%2B-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

# mcwb

A Minecraft world builder library.


What            | Where
:---:           | :---:
Source          | <https://github.com/gilesknap/mcwb>
PyPI            | `pip install mcwb`
Documentation   | <https://gilesknap.github.io/mcwb>
Releases        | <https://github.com/gilesknap/mcwb/releases>

## Quick start

Install mcwb from the [AUR](https://aur.archlinux.org/packages/python-mcwb/) or via:

    pip install mcwb

## Requirements
`mcwb` requires Python 3.11 or higher. It uses [mcipc](https://github.com/conqp/mcipc)
for the RCON client and its command wrappers.
If you install `mcwb` via `pip`, it will automatically be installed as a dependency.

## Blocks and items
`mcwb.Item` is an enum of every block and item identifier in a recent Minecraft
Java Edition release (see `mcwb.MINECRAFT_VERSION`). It replaces
`mcipc.rcon.enumerations.Item`, which stopped at Minecraft 1.16. Member names
match mcipc's, except about 100 that Minecraft has renamed or removed since 1.16
(for example `GRASS` is now `SHORT_GRASS`, `GRASS_PATH` is `DIRT_PATH`, `CHAIN`
is `IRON_CHAIN` and `MAGMA` is `MAGMA_BLOCK`). Members compare equal to the
matching mcipc members and to plain strings such as `"minecraft:deepslate"`.
To refresh it for a newer Minecraft release, run:

    uv run python scripts/generate_items.py

## Credits
Many thanks to all contributors to the [Minecraft Wiki](https://minecraft.wiki/), which now also hosts the protocol documentation from the former wiki.vg.

## License
Copyright (C) 2018-2021 Richard Neumann <mail at richard dash neumann period de>

mcwb is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

mcwb is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with mcwb.  If not, see <http://www.gnu.org/licenses/>.

## Legal
Minecraft content and materials are trademarks and copyrights of
Mojang and its licensors. All rights reserved.
This program is free software and is not affiliated with Mojang.


<!-- README only content. Anything below this line won't be included in index.md -->

See https://gilesknap.github.io/mcwb for more detailed documentation.
