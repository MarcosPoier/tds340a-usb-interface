# TDS 340A USB interface

An add-on board that gives a Tektronix TDS 340A oscilloscope an isolated USB serial link, so a computer can set up the scope, trigger a capture and read back the waveform. The scope itself has no USB port.

![Board render](images/board-top.png)

| | |
|---|---|
| **Status** | Revision 0.2, prototype. **Not built or tested on the scope yet.** |
| **Checks** | KiCad 10: 0 ERC errors, 0 DRC violations, fully routed |
| **Board** | 89 x 79 mm, two layers, through-hole except the isolators |
| **Isolation** | ISO7221 between the scope and USB sides, 2.4 mm copper keepout on all layers |
| **Main parts** | MC68681 DUART, 74HCT245, 74F139, ISO7221AD |

The interface follows the serial circuit of Tektronix's Option 14, documented in the service manual. I designed it with AI assistance.

**Files:** [schematic](TDS340A-USB-Interface.pdf), [PCB review](TDS340A-USB-Interface-PCB-review.pdf), [perfboard build](TDS340A-USB-Interface-Perfboard.pdf). Open `TDS340A-USB-Interface.kicad_pro` in KiCad 10 to edit.

## How the circuit works

- **J1 and U1–U4.** The 50-pin option bus feeds a 74HCT245 data buffer and the original two-stage 74F139 decode. The 5 V MC68681FN DUART receives the same address, reset, interrupt and data signals as the Option 14 serial circuit. The two-pin crystal X1 connects directly between the DUART's X1 and X2 pins (U4 pins 36 and 37). U3 reproduces the original bus-enable logic and buffers the clock for TP2 and the optional GPIB controller. [Tektronix option bus](https://download.tek.com/manual/070943604.pdf#page=212) · [Tektronix DUART schematic](https://download.tek.com/manual/070943604.pdf#page=214) · [Motorola DUART reference](https://www.nxp.com/docs/en/user-guide/MC68681UM.pdf#page=19)
- **U6 and J2.** The ISO7221AD carries TX and RX between the scope's logic supply and the USB cable's supply. J2 follows the FTDI TTL-232R-5V pinout. Pin 1 is USB ground and pin 3 powers only the USB side of the isolator. Keep `GND_USB` separate from `GND_SCOPE` across the prototype. Use the 5 V TTL cable and keep the scope's original protective-earth connection intact. [TI ISO7221AD datasheet](https://www.ti.com/lit/ds/symlink/iso7221a.pdf) · [FTDI cable pinout](https://www.ftdichip.com/Support/Documents/DataSheets/Cables/DS_TTL-232R_CABLES.pdf#page=11)
- **Optional U7.** Fit U7 and C10/C11 together to add RTS/CTS. The initial build uses TX and RX with hardware flow control off.
- **Optional U5.** Fit the TMS9914AFN with C6 and RN2/RN3 as a set if firmware detection requires the GPIB controller. The controller sees pull-ups on its unused bus pins. The prototype exposes the original `OPTION_STAT` and IRQ2 paths on J1 and has no external GPIB port. The firmware detection criterion remains unverified. [Tektronix option bus](https://download.tek.com/manual/070943604.pdf#page=212)

## Clock parts for revision 0.2

- **X1** is a 3.6864 MHz fundamental, parallel-resonant, 20 pF load crystal. The footprint is two-pin through-hole HC-49/US, 4.88 mm lead pitch. Check the body and pitch of your part. An ECS-36-20-4XDN matches the electrical and mechanical specifications. Tektronix lists 200 Ω maximum ESR for its original crystal. [Tektronix parts list](https://w140.com/tekwiki/images/c/ca/Tek_preferred_parts_list_7.0.pdf#page=84) · [ECS part](https://ecsxtal.com/products/crystals/through-hole-crystals/ecs-36-20-4xdn/)
- **C7** is 10 pF C0G/NP0 from U4 X1 to scope ground. **C12** provides an optional 4.7 pF C0G/NP0 load on U4 X2. Leave C12 open initially to match the factory oscillator circuit. The 20 pF figure describes the crystal's rated load. [Tektronix UART schematic](https://download.tek.com/manual/070943604.pdf#page=214) · [Motorola oscillator circuit](https://www.bitsavers.org/components/motorola/68000/MC68681_Dual_Asynchronous_Receiver_Transmitter_DUART_Sep85.pdf#page=59)
- Use **TP2** to check 3.6864 MHz after fitting U4. TP2 is driven by U3 and keeps the probe load off the crystal nodes. On perfboard, mount the crystal and C7 near U4 pins 36 and 37 and keep the leads short.

## Prototype bring-up

1. Confirm the installed connector and ribbon orientation from pin 1, with the scope unplugged. The schematic uses a provisional straight-through 2×25, 2.54 mm IDC header. J1 represents scope J601 or the 50-pin option output J2 on the A5 floppy-interface board, if fitted. Check continuity for ground pins 11, 17, 23, 28, 33 and 38, and verify the supply connections on pins 5 and 43 before mating the prototype. [Scope CPU schematic](https://download.tek.com/manual/070943604.pdf#page=246) · [Floppy pass-through schematic](https://download.tek.com/manual/070943604.pdf#page=218)
2. Build the serial path first. Leave C12, U5/C6/RN2/RN3 and U7/C10/C11 unpopulated. Keep the ribbon and parallel-bus wiring short and place the bypass capacitors next to their IC supply pins. The drawing identifies each bypass capacitor by device.
3. On the disconnected prototype, check for rail shorts and continuity across the expected connections. Power the isolated USB side and power the scope side from a current-limited 5 V bench supply. With U4 removed, temporarily link its socket pins 33 and 35 to run a USB UART loopback through U6. Power down, remove the link and install U4. Power up again and check for 3.6864 MHz at TP2.
4. Boot the scope with the prototype attached. Look for **Utility → System → I/O → RS-232**. For the first test, set both ends to 9600 baud, 8 data bits, no parity, one stop bit and LF. Disable hard and soft flagging for the short `*IDN?` query. If the menu is missing or the scope does not respond, inspect TP1 for UART chip select and TP3 for IRQ1, then evaluate the optional GPIB population. [Tektronix serial configuration](https://download.tek.com/manual/070944202.pdf#page=24)
5. Once `*IDN?` returns the scope model, verify a single triggered acquisition and retrieve **both** the preamble and waveform samples. That establishes the scope interface needed by the existing bench automation. [Acquisition synchronization](https://download.tek.com/manual/070944202.pdf#page=160) · [Waveform transfer](https://download.tek.com/manual/070944202.pdf#page=59)

## Verification

KiCad 10.0.5 loaded the native schematic, exported the review PDF and reported zero electrical-rule violations. The exported netlist confirms the revised crystal circuit and the independent scope and USB power domains. The prototype has yet to be tested on the scope.

## Perfboard build

The hand-wired revision 0.2 build uses isolated pads at 2.54 mm pitch, with a minimum grid of 38 × 34 holes. Print page 1 of the [perfboard placement and wiring PDF](TDS340A-USB-Interface-Perfboard.pdf) at actual size. The enlarged diagrams include the socket pin numbers and bottom views. The [wire-by-wire CSV](TDS340A-USB-Interface-Perfboard-wires.csv) lists both pads of every jumper. Crossings in the maps can overlap with insulated wire. Only drawn endpoints are solder joints.

Start with the 102 base jumpers. The three optional stages add GPIB detection, RTS/CTS and the X2 trim capacitor independently. U6 and U7 use narrow SOIC-8 to DIP-8 adapters with 7.62 mm header spacing. Clear copper in columns AE and AF and keep the two power and ground domains separate. The netlist checks passed for the base and all eight population combinations. Physical fit and startup remain untested.

## PCB layout

The routed board is **89 × 79 mm**, with two copper layers and a nominal thickness of 1.6 mm. J1 is on the scope side next to the data buffer and decode logic. The MC68681FN, clock and optional GPIB circuitry sit in the scope domain. J2 is on the isolated USB side. The two ISO7221 footprints bridge a 2.4 mm all-layer copper keepout. Ground pours are separate on both sides of that boundary. The eight J1-to-U1 processor data traces are approximately 8–13 mm.

KiCad board DRC found zero violations, zero unconnected items, and zero schematic parity issues. C12, U5/C6/RN2/RN3 and U7/C10/C11 are marked do not populate for the first build. The X1 and X2 tracks stay on the front layer without vias.

Before ordering, print page 1 of the PCB review PDF at actual size and check the 89 × 79 mm outline, connector height and ribbon exit against the available space. The layout assumes a straight-through ribbon and the indicated 50-pin IDC header. Confirm pin 1 on the scope end and route the short ribbon accordingly. Mounting points should follow the space and support available in the actual chassis. Follow the bring-up sequence above after assembly.
