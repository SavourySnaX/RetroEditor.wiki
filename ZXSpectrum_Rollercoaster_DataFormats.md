# Rollercoaster

_Note - This is based on the the original release and has been reverse engineered as part of the editor work_

## Level Data

Rollercoaster screens are divided into 4 levels. Each level has a number of screens and there are connections to above/below at the far ends of a level. Each level has a number of screens, and each screen contains platforms and enemies.

| Level Number | Number Of Screens | Screen Data Base Address |
|--------------|-------------------|--------------------------|
| 0            | 12                | 0x7100                   |
| 1            | 16                | 0x6100                   |
| 2            | 16                | 0xE679                   |
| 3            | 16                | 0xC300                   |

To get to the data for an individual screen use the calculation - _Screen Data Base Address + 256 * screen number_ - e.g. for the second screen of level 1 (the start screen) = 0x6100+256*1 = 0x6200

## Screen Data

The visible (game area) is comprised of 256x144 pixels or 32x18 in terms of ZX Spectrum colour attributes. The game copies the 256 bytes of screen data to a temporary buffer at 0x5B00 when ever a new screen is entered, as the game stores some information back into this data.

Screens are comprised of a sequence of packed data packets. The data begins at offset 0x7F from the start of the screen data, and offsets within this are determined based on data that has come before. The complete Map of the screen data looks as follows :

| Offset Range From Screen Start | Width In Bytes | Description                                                                 |
|--------------------------------|----------------|-----------------------------------------------------------------------------|
| 0x00 - 0x04                    | 5              | Overwritten by the game with data from 0xAFF5                               |
| 0x05 - 0x08                    | 4              | TODO                                                                        |
| 0x09 - 0x09                    | 1              | Number of sprites (e.g. hippo? and small platform on first screen)          |
| 0x0A - 0x0B                    | 2              | Address of sprite data (see Sprites)                                        |
| 0x0C - 0x0C                    | 1              | Screen Attribute byte for Coin Bag                                          |
| 0x0D - 0x11                    | 5              | TODO                                                                        |
| 0x12 - 0x12                    | 1              | Screen Attribute byte which is ignored when painting attributes             |
| 0x13 - 0x13                    | 1              | Screen Attribute byte which is ignored when painting attributes             |
| 0x14 - 0x14                    | 1              | Screen Attribute byte used when drawing tile row 16                         |
| 0x15 - 0x19                    | 5              | Overwritten by the game with data from 0xAFFA                               |
| 0x1A - 0x1A                    | 1              | Level Flags (see LevelFlags1)                                               |
| 0x1B - 0x1B                    | 1              | TODO                                                                        |
| 0x1C - 0x1C                    | 1              | Level Flags (see LevelFlags2)                                               |
| 0x1D - 0x1D                    | 1              | Screen Attribute byte used to fill empty screen locations after platforms   |
| 0x1E - 0x25                    | 8              | TODO                                                                        |
| 0x26 - 0x26                    | 1              | Screen Attribute byte used for Coaster Track                                |
| 0x27 - 0x2F                    | 9              | TODO                                                                        |
| 0x30 - 0x30                    | 1              | Screen Attribute byte for the border colour                                 |
| 0x31 - 0x38                    | 8              | Pickups (see Pickups)                                                       |
| 0x39 - 0x42                    | 10             | TODO                                                                        |
| 0x43 - 0x43                    | 1              | Level Flags (see LevelFlags3)                                               |
| 0x44 - 0x45                    | 2              | TODO (used in routine 0x9024                                                |
| 0x46 - 0x7E                    | 57             | TODO                                                                        |
| 0x7F - 0xFF                    | 129            | Platform Data (see PlatformData)                                            |

### Level Flags 1

| Bit (7==MSB) | Description                                  |
|--------------|----------------------------------------------|
| 0            | TODO                                         |
| 1            | TODO                                         |
| 4            | TODO                                         |

_If a bit number is present, code has been seen that at least look at its value_

### Level Flags 2

| Bit (7==MSB) | Description                                  |
|--------------|----------------------------------------------|
| 3            | Draw Ferris Wheel (TODO)                     |

_If a bit number is present, code has been seen that at least look at its value_

### Level Flags 3

| Bit (7==MSB) | Description                                  |
|--------------|----------------------------------------------|
| 6            | Maybe Indicates First Room (TODO)            |
| 7            | TODO

_If a bit number is present, code has been seen that at least look at its value_

### Pickups

A level contains space for 4 pickups (coin bags), each pickup needs 2 bytes to indicate its location as follows :

| Offset From Screen Start | Pickup Number |Description                                                                                 |
|--------------------------|---------------|--------------------------------------------------------------------------------------------|
| 0x31                     | 1             | Bits 0-5 = X co-ordinate (pixel co-ordinate/8)  Bit 6 - Unused  Bit 7 - Collected          |                                        | 0x32                     | 1             | Y co-ordinate (pixel co-ordinate/8)                                                        |
| 0x33                     | 2             | Bits 0-5 = X co-ordinate (pixel co-ordinate/8)  Bit 6 - Unused  Bit 7 - Collected          |                                        | 0x34                     | 2             | Y co-ordinate (pixel co-ordinate/8)                                                        |
| 0x35                     | 3             | Bits 0-5 = X co-ordinate (pixel co-ordinate/8)  Bit 6 - Unused  Bit 7 - Collected          |                                        | 0x36                     | 3             | Y co-ordinate (pixel co-ordinate/8)                                                        |
| 0x37                     | 4             | Bits 0-5 = X co-ordinate (pixel co-ordinate/8)  Bit 6 - Unused  Bit 7 - Collected          |                                        | 0x38                     | 4             | Y co-ordinate (pixel co-ordinate/8)                                                        |

### Platform Data

TODO

### Sprites

TODO