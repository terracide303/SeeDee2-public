# SeeDee²

*A CD-ROM² card for the PC Engine / TurboGrafx-16.*

> **Beta.** The PCB design is done, nothing has been built or tested yet. The FPGA core
> is still in development.
>
> **The sources are private for now.** The hardware files, tools and documentation will be made public when the design has been tested and is ready.

A HuCard-sized card for the PC Engine / TurboGrafx-16. It plugs into the
**HuCard slot** and emulates the CD-ROM² system from a microSD card. No
expansion-port hardware and no CD unit are needed.

![The card](pics/card-3d-v5.png)

## On the card

- Lattice ECP5-45F FPGA with SDRAM and config flash (core section after the Icepi Zero)
- RP2040 companion and microSD
- Two USB-C ports: FPGA programming (FT231X) and the RP2040
- PCM5102A audio DAC: a stereo 3.5 mm jack, plus mono to the console
- 5 V bus translators at the card edge
- 6 layers, 54.1 × 85.4 mm, 1.6 mm, ENIG gold fingers

## Status

| part | state |
|---|---|
| schematic | done, checked |
| PCB | done, beta |
| FPGA core | in development |
| ordered / tested | no |


## Sources and licence

Private while the card is being built and tested; they will be published, with a licence, when it is tested and ready.

## Credits

- [Icepi Zero](https://github.com/cheyao/icepi-zero) (Solderpad 2.1): the FPGA core section of the board
- [MiSTer TurboGrafx-16 core](https://github.com/MiSTer-devel/TurboGrafx16_MiSTer): reference for the CD hardware
- [HuCARD-repro](https://github.com/partlyhuman/HuCARD-repro): HuCard dimensions

## Community and support

- **Discord:** join the PC Engine FPGA community: https://discord.gg/zsYdGqHXS
- **Ko-fi:** this is an open project I build in my spare time. If it helps you, a coffee on [Ko-fi](https://ko-fi.com/terracide) helps me keep going.
