# Cables
![Cables banner](cables.png)

Cables are the primary way to transfer signals from one block to another. [Switches](../features_switch/) are one example that can power a wire.

## Placing
Cables, when placed, will automatically connect to other adjacent cables as long as they're the same color. To make a continuous connection between two points, all cables in the designated path have to be the same color. For example, red cables and blue cables do not connect. Cables will also automatically connect to other blocks that support sending or receiving power.

![Red and blue cables next to each other, not connecting](cable-connecting-rule.png)

---
[Switches](../features_switch/) and [Electric Lamps](../features_electric_lamp/) are two examples of blocks that connect with cables. For the lamp to turn on, at least one cable connecting to it must be powered. The cable can be powered by the [switch](../features_switch/), for example.

![Switch powering a cable, which powers a lamp](lamp-powered.png)

## Connecting Different Colors
To connect two different colors of cable, an interstitial [Raw Cable](../survival_raw_cable/) can be placed. The raw cable will connect with all blocks that support a cable connection in addition to every other cable. For example, to connect the aforementioned blue and red cables, a raw cable can be placed between. The raw cable will act as a bridge between the two separate sections.

![Red and blue cables being connected by a raw cable](red-blue-raw-cable.png)