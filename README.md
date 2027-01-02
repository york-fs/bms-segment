# Battery Management System Segment Board

![Revision](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-segment%2Finfo.json&query=%24.revision&label=Revision)
![Pad Count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-segment%2Finfo.json&query=%24.pad_count&label=Pad%20Count)
![Via Count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-segment%2Finfo.json&query=%24.via_count&label=Via%20Count)
![ERC Status](https://img.shields.io/endpoint?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-segment%2Ferc.json)
![DRC Status](https://img.shields.io/endpoint?url=https%3A%2F%2Fyork-fs.github.io%2Fbms-segment%2Fdrc.json)

The BMS segment board is part of the car's distributed BMS. It measures the cell voltages and temperatures of one 14-cell
battery segment, balances the cells, and reports to the AMS board over an isolated daisy chain.

[Latest Release](https://github.com/york-fs/bms-segment/releases/latest)
[Interactive BOM](https://york-fs.github.io/bms-segment/ibom.html)

## Features

* **14-Cell Voltage Measurement** using the TI BQ79614-Q1
* **Passive Balancing** at about 0.4 A per cell, with a status LED for each cell
* **14 External Thermistors**, protected against a wire touching a cell, plus two onboard
* **Isolated Daisy Chain** with two ports, so segments can be linked in a ring
* **Powered From the Segment**
* **Fused Daughter Board** ([`daughter-14s`](daughter-14s)) connecting the cell taps

![Render Preview](docs/render.jpg)

![Daughter Board Render Preview](docs/render-daughter-14s.jpg)

## Cloning

A recursive clone must be used to download the `kicad-library` repository:

    git clone --recursive https://github.com/york-fs/bms-segment.git
