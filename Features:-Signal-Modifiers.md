# Signal Modifiers
![Signal modifiers banner](https://github.com/user-attachments/assets/19b7538c-28e2-4a7c-8443-016a754c4527)

Signal Modifiers are blocks that transform input signals, giving a calculated output. They can have an arbitrary number of inputs or outputs, depending on the type of block. Signal modifiers are essential in creating advanced circuits, such as calculators.

---

# Diode
The diode takes a signal in the input (green end) and relays it to the front (blue end). It only allows signals through in one direction, allowing for a unidirectional flow of power. This can be useful for separating two logical circuits, where the output of one shouldn't cross over into the output of another, but the other should cross into the output of the first.

![Two cables with one diode facing the right way and one facing the wrong way, only the one facing the right way powering a lamp](https://github.com/user-attachments/assets/0f651c40-52e3-466a-b7b4-17e180072317)

### Crafting the Diode
The diode component takes a [Component](./Survival:-Crafting-Components) and an [iron and aluminum wire](./Survival:-Crafting-Wires#metal-cables). Combine the diode component with [Component Housing](./Survival:-Crafting-Components) to make a diode.

![An iron cable in the top left, and an aluminum cable in the bottom right, with a component item in the middle](https://github.com/user-attachments/assets/c2e933ec-3443-48ce-8cce-650336a05956)
![Diode component combined with component housing](https://github.com/user-attachments/assets/ec6310ab-5511-4a05-8592-f97a9b93671d)

---

# Inverter
The inverter takes a signal in the input (green end) and inverts it, giving the opposite signal on the output (red end). When placed, the inverter will orient itself to have the input facing the player, and the output facing away.

![Inverter inverting a signal from a switch, disabling the lamp on the other side](https://github.com/user-attachments/assets/d03495b8-8b6c-4c82-b66f-52df555c97cf)

### Crafting the Inverter
The inverter component takes a [Diode Component](#crafting-the-diode) and one [Gold Cable](./Survival:-Crafting-Wires#metal-cables). Combine the inverter component with [Component Housing](./Survival:-Crafting-Components) to make an inverter.

![A diode component and a gold cable](https://github.com/user-attachments/assets/ac5b0aa6-861e-4eb1-8e62-d1549d7a1b1e) 
![Inverter component with component housing](https://github.com/user-attachments/assets/a4bd8b24-e461-41f4-a889-fff1b9145294)

---

# Capacitor
The capacitor delays inputs (green end) and sends it to the output (blue end). For example, if a switch activates the input, then a lamp on the other side will activate after one game tick. This is very useful for creating clocks, animations, and/or sequences. The capacitor also acts as a diode, meaning that a output side cannot send a delayed signal to the input side.

![A switch, activating a lamp at a one-tick delay](https://github.com/user-attachments/assets/d83725e2-9b9e-4b59-9ce7-d3d0805fbbeb)

### Crafting the Capacitor
The capacitor component takes three [Components](./Survival:-Crafting-Components), an iron ingot, and a [copper ingot](./Survival:-Getting-Copper). Combine the capacitor component with [Component Housing](./Survival:-Crafting-Components) to make a capacitor.

![Three components in the horizontal middle, one copper and iron on the top and bottom centers; yields three](https://github.com/user-attachments/assets/5c553584-aa5b-4003-a1b9-bed91b1e3ec4) 
![Capacitor component combined with component housing](https://github.com/user-attachments/assets/4978b734-38fa-4b5d-95ec-82620cbe8f71)

---

# Transistor
The transistor acts similarly to the diode, but only carries the input (green side) to the output (blue side) if at least one of its sides (black) is powered. In this way, it works like a logical AND gate. Energy can only flow from the green side to the blue side. As an image, the black cables hold open a gate that allows a potential signal on the green side to pass through to the blue side.

![Transistor setup with two switches and one output, the light only activating when both switches are on](https://github.com/user-attachments/assets/93704265-f5c4-481e-8377-2ff0007411f7)

### Crafting the Transistor
The transistor component takes two [Components](./Survival:-Crafting-Components), one [Inverter Component](#crafting-the-inverter), one [Diode Component](#crafting-the-diode), and one [Gold Cable](./Survival:-Crafting-Wires#metal-cables). Combine the transistor component with [Component Housing](./Survival:-Crafting-Components) to make a transistor.

![Three components in the horizontal middle, one copper and iron on the top and bottom centers; crafts three](https://github.com/user-attachments/assets/5e82506d-d145-484d-89c5-8264d8713c4c)
![Transistor component with component housing](https://github.com/user-attachments/assets/889105db-9448-4729-a2d4-480f91d31fcc)

---

# Locking Transistor
The Locking Transistor only allows the input (green side) to change the output (pink side) when at least one of its sides (black) is powered. It can act as a Gated SR Latch. Again, this component does not allow power to flow from the output to the input, and therefore acts as a diode. This can be useful for storing a byte (carried in a ribbon) in a register, selected by a byte decoder (address carried in a ribbon).

![Two switches, the first one controlling the output lamp only when the second switch is enabled](https://github.com/user-attachments/assets/b482a4a8-7cc1-4040-9081-79392586c12c)

### Crafting the Locking Transistor
The Locking Transistor Component takes one [Transistor Component](#crafting-the-transistor), four [Gold Cable](./Survival:-Crafting-Wires#metal-cables), and four [Raw Cable](./Survival:-Crafting-Wires). Combine the locking transistor component with [Component Housing](./Survival:-Crafting-Components) to make a locking transistor.

![Transistor, four gold wire, and four copper wire](https://github.com/user-attachments/assets/86f0a3a1-1bb7-4fea-9195-2e3b60d6a667)
![Locking transistor component with component housing](https://github.com/user-attachments/assets/1fc4e27e-3f03-40cb-a756-c5f81550c6e5)

---

# Inverted Transistor
The Inverted Transistor behaves very similarly to the transistor, except the side inputs are inverted. For example, the input signal will only be carried if none of the side inputs are enabled.

![A switch powering a lamp through an inverted transistor, the signal allowed to pass because no side inputs are enabled](https://github.com/user-attachments/assets/b62f61cf-7dc4-4ccd-977b-59476121da53)

### Crafting the Inverted Transistor
The Locking Transistor Component takes one [Transistor Component](#crafting-the-transistor) and one [Inverter Component](#crafting-the-inverter).

![Inverter component with a transistor component, yielding an inverted transistor component](https://github.com/user-attachments/assets/07123655-e6c6-413f-9f29-e27c10b45073)
![Inverted transistor component with component housing](https://github.com/user-attachments/assets/1d1d37e6-eb12-4196-b84a-8d266106b35d)

---

# Pulser
The Pulser is a unique signal modifier. When the input is powered, it acts like a diode, powering the output side. After one tick, the output side turns off again. It remains disabled until the input is unpowered and powered once again.

![A switch powering a pulser, which in turn powers a lamp for only one tick](https://github.com/user-attachments/assets/b8e2d64a-ee8c-48b6-95b8-d369bbfb82ed)

### Crafting the Pulser
The Pulser Component takes one [Locking Transistor Component](#crafting-the-locking-transistor), one [Inverter Component](#crafting-the-inverter), and one [Capacitor](#crafting-the-capacitor).

![Inverter component with a transistor component, yielding an inverted transistor component](https://github.com/user-attachments/assets/6d75fa7d-b7b5-46e8-8886-6d5185d08a01)

**The pulser requires a machine box instead of a component housing when crafting the block.**

![Pulser component with a machine box](https://github.com/user-attachments/assets/78da69b3-53a8-4283-8f12-699c8f2305fd)