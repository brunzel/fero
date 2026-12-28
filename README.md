# Fero – A factory on Vesna

**Play: https://brunzel.github.io/fero/** · [What is new](https://github.com/brunzel/fero/releases/latest) · [Playing together](#playing-together)

[![Title page of Fero with a small factory in the background](screenshots/title.jpg)](https://brunzel.github.io/fero/)

Fero is a factory-building game that runs in your browser. Your industrial robot is stranded on the planet Vesna. Mine ore, lay conveyor belts, automate production and build your way into orbit. From there, ships take you to an asteroid belt and four more worlds.

The name is on the robot's nameplate: **F**actory **E**ngineer, **R**esources to **O**rbit.

## Vesna

| | |
|---|---|
| ![A factory with belts, furnaces and assemblers](screenshots/factory.jpg)<br>Belts, furnaces and assemblers | ![Two trains at their platforms, a third on its way and a truck in a loading bay](screenshots/trains.jpg)<br>Trains and trucks that find their own work |
| ![Window of an assembler with its rates per second](screenshots/assembler.jpg)<br>Every machine shows what it makes per second | ![Rows of assemblers supplied by drones](screenshots/drones.jpg)<br>A large factory supplied by drones |
| ![Research tree](screenshots/research.jpg)<br>The research tree | ![Production chain in the wiki](screenshots/wiki.jpg)<br>The wiki with a production chain |
| ![Forest at a lake in autumn](screenshots/autumn.jpg)<br>Autumn … | ![The same place in winter](screenshots/winter.jpg)<br>… and winter at the same lake |

## Space

| | |
|---|---|
| ![The ring station HALO above Vesna](screenshots/halo.jpg)<br>HALO, the ring station above Vesna | ![Star map with all worlds, flight times and ships under way](screenshots/starmap.jpg)<br>The star map |
| ![Drills on glowing lava flats](screenshots/svarog.jpg)<br>Svarog: ore lies where the lava rises and falls | ![Factory on blue ice between cooling masts](screenshots/morana.jpg)<br>Morana: every machine warms the ice it stands on |
| ![Platform above orange clouds](screenshots/stribog.jpg)<br>Stribog: a platform above the clouds of a gas giant | ![A tower of rings among glowing crystals](screenshots/veles.jpg)<br>Veles: crystals grow to the sound of your machines |

## Playing together

2 to 8 people build one factory in the same world. One computer runs the server, everybody else only needs a browser.

| System | Download | Guide |
|---|---|---|
| Windows | [Program](https://github.com/brunzel/fero/releases/latest/download/fero-server-windows.exe) | [Windows](server/windows.md) |
| macOS (Apple silicon) | see guide | [macOS](server/macos.md) |
| Debian, Ubuntu | [x64](https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-x64.deb) · [ARM](https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-arm64.deb) | [Packages](server/packages.md) |
| Fedora | [x64](https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-x64.rpm) · [ARM](https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-arm64.rpm) | [Packages](server/packages.md) |
| Other Linux systems | [x64](https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-x64) · [ARM](https://github.com/brunzel/fero/releases/latest/download/fero-server-linux-arm64) | [Linux](server/linux.md) |

1. Start the server with `--dashboard`. The Linux packages do that by themselves.
2. Open `http://localhost:5170` and create a world.
3. Everybody opens `http://<address of the computer>:5179` and joins.

The dashboard manages several worlds, invites people with a link or QR code and installs new versions when you click. More about access, updates and backups: [Fero server](server/README.md).

## Good to know

- **Browser:** a current Chrome, Edge, Firefox or Safari with WebGL 2, on a computer, tablet or phone. A gamepad works too.
- **Touch:** drag to walk, tap to use, hold to mine. When building, a tap shows a preview, ✓ builds it and ⟳ turns it.
- **Offline:** the whole game is one file. Download [`index.html`](https://github.com/brunzel/fero/raw/main/index.html) and open it with a double-click.
- **Language:** English and German, switch at the top right of the title page.
- **Help:** press I for the wiki, which explains every item, building and technology. The controls are under Esc → Help.
- **Saved games** are stored in your browser. To keep one safe, open the menu (Esc) and choose "Save as file".

The game includes [three.js](https://threejs.org) (MIT License, full text in `index.html`).
