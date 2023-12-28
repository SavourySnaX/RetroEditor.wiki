# Rollercoaster

_Note - This is based on the the original release and has been reverse engineered as part of the editor work_

# Level Data

Rollercoaster screens are divided into 4 levels. Each level has a number of screens and there are connections to above/below at the far ends of a level. Each screen contains platforms and enemies.

| Level Number | Number Of Screens | Screen Data Base Address |
|--------------|-------------------|--------------------------|
| 0            | 12                | 0x7100                   |
| 1            | 16                | 0x6100                   |
| 2            | 16                | 0xE679                   |
| 3            | 16                | 0xC300                   |

To get to the data for an individual screen use the calculation - _Screen Data Base Address + 256 * screen number_ - e.g. for the second screen of level 1 (the start screen) = 0x6100+256*1 = 0x6200

# Screen Data

The visible (game area) is comprised of 256x144 pixels or 32x18 in terms of ZX Spectrum colour attributes. The game copies the 256 bytes of screen data to a temporary buffer at 0x5B00 when ever a new screen is entered, as the game stores some information back into this data.

Screens are comprised of a sequence of packed data packets. The data begins at offset 0x7F from the start of the screen data, and offsets within this are determined based on data that has come before. The complete Map of the screen data looks as follows :

| Offset Range From Screen Start | Width In Bytes | Description                                                                 |
|--------------------------------|----------------|-----------------------------------------------------------------------------|
| 0x00 - 0x04                    | 5              | Overwritten by the game with data from 0xAFF5                               |
| 0x05 - 0x08                    | 4              | TODO                                                                        |
| 0x09 - 0x09                    | 1              | Number of sprites (e.g. hippo? and small platform on first screen)          |
| 0x0A - 0x0B                    | 2              | Address of sprite data (see [Sprites](ZXSpectrum_Rollercoaster_DataFormats#Sprites)) |           
| 0x0C - 0x0C                    | 1              | Screen Attribute byte for Coin Bag                                          |
| 0x0D - 0x11                    | 5              | TODO                                                                        |
| 0x12 - 0x12                    | 1              | Screen Attribute byte which is ignored when painting attributes             |
| 0x13 - 0x13                    | 1              | Screen Attribute byte which is ignored when painting attributes             |
| 0x14 - 0x14                    | 1              | Screen Attribute byte used when drawing tile row 16                         |
| 0x15 - 0x19                    | 5              | Overwritten by the game with data from 0xAFFA                               |
| 0x1A - 0x1A                    | 1              | Level Flags (see [Level Flags 1](ZXSpectrum_Rollercoaster_DataFormats#Level-Flags-1)) |
| 0x1B - 0x1B                    | 1              | TODO                                                                        |
| 0x1C - 0x1C                    | 1              | Level Flags (see [Level Flags 2](ZXSpectrum_Rollercoaster_DataFormats#Level-Flags-2)) |
| 0x1D - 0x1D                    | 1              | Screen Attribute byte used to fill empty screen locations                   |
| 0x1E - 0x25                    | 8              | TODO                                                                        |
| 0x26 - 0x26                    | 1              | Screen Attribute byte used for Coaster Track                                |
| 0x27 - 0x2F                    | 9              | TODO                                                                        |
| 0x30 - 0x30                    | 1              | Screen Attribute byte for the border colour                                 |
| 0x31 - 0x38                    | 8              | Pickups (see [Pickups](ZXSpectrum_Rollercoaster_DataFormats#Pickups))       | 
| 0x39 - 0x42                    | 10             | TODO                                                                        |
| 0x43 - 0x43                    | 1              | Level Flags (see [Level Flags 3](ZXSpectrum_Rollercoaster_DataFormats#Level-Flags-3)) |
| 0x44 - 0x45                    | 2              | TODO (used in routine 0x9024 )                                              |
| 0x46 - 0x7E                    | 57             | TODO                                                                        |
| 0x7F - 0xFF                    | 129            | Platform Data (see [Platform Data](ZXSpectrum_Rollercoaster_DataFormats#Platform-Data)) |

## Level Flags 1

| Bit (7==MSB) | Description                                  |
|--------------|----------------------------------------------|
| 0            | TODO                                         |
| 1            | TODO                                         |
| 4            | TODO                                         |

_If a bit number is present, code has been seen that at least look at its value_

## Level Flags 2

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

## Pickups

A level contains space for 4 pickups (coin bags), each pickup needs 2 bytes to indicate its location as follows :

| Offset From Screen Start | Description                                                                                |
|--------------------------|--------------------------------------------------------------------------------------------|
| 0x31                     | Bits 0-5 = X co-ordinate (pixel co-ordinate/8)  Bit 6 - Unused  Bit 7 - Collected          |
| 0x32                     | Y co-ordinate (pixel co-ordinate/8)                                                        |

This table is repeated for 0x33, 0x35, 0x37 which are the offsets for the start of pickups 2,3 and 4.

## Platform Data

_Note the screen is initially cleared with attribute 0x40 before drawing the platforms_

Platform data consists of consecutive blocks rendered by fixed functions, these are ordered as follows and each block is optional (usually indicated by a 0 count) :

| Fixed Function Renderer |
|-------------------------|
| [Coaster Track](ZXSpectrum_Rollercoaster_DataFormats#Coaster-Track) |
| [Tile Row 16](ZXSpectrum_Rollercoaster_DataFormats#Tile-Row-16) |
| [Platforms Vertical](ZXSpectrum_Rollercoaster_DataFormats#Platforms) |
| [Platforms Horizontal](ZXSpectrum_Rollercoaster_DataFormats#Platforms) |
| [Platforms Diagonal NE](ZXSpectrum_Rollercoaster_DataFormats#Platforms) |
| [Platforms Diagonal SE](ZXSpectrum_Rollercoaster_DataFormats#Platforms) |
| [Large Tiles Horizontal](ZXSpectrum_Rollercoaster_DataFormats#Large-Tiles) |
| [Large Tiles Vertical](ZXSpectrum_Rollercoaster_DataFormats#Large-Tiles) |
| [Attribute byte Block](ZXSpectrum_Rollercoaster_DataFormats#Attribute-Block) |
| [Sign](ZXSpectrum_Rollercoaster_DataFormats#Sign) |

The data begins at offset 0x7F, and offsets for each section are only known by looking at previous sections, so offsets in the data tables below are from the start of their section.

### Coaster Track

Coaster track (if present) is used to draw the various segments of track in a screen.

| Offset | Description                                             |
|--------|---------------------------------------------------------| 
| 0x00   | number of tracks                                        |
| 0x01   | unused (but present even if number of tracks==0)        |

If coaster tracks are present (non 0 number of tracks), each track follows :

| Offset | Description                                             |
|--------|---------------------------------------------------------| 
| 0x00   | X initial position in pixels                            |
| 0x01   | Y initial position in pixels                            |
| 0x02   | Number of segments                                      |

The pixel position is used as a start, and each segment will update the position so the next segment, starts from the end of the last segment.

Then for each segment present :

| Offset | Description                                             |
|--------|---------------------------------------------------------| 
| 0x00   | Length A                                                |
| 0x01   | Length B                                                |

A track segment is 4 pixel wide and 1 pixel high (sections that are vertical only), or 1 pixel wide and 4 pixels high (sections with horizontal movement).

| Length A       | Length B | Description                                                                                   |
|----------------|----------|-----------------------------------------------------------------------------------------------|
| ==0            |          | Length B is pixel length of horizontal track (Left->Right)                                    |
| !=0 (bit 7==0) | ==0      | Length A & 0x7F is pixel height of Vertical Track (Top->Bottom)                               |
| !=0 (bit 7==1) | ==0      | Length A & 0x7F is pixel height of Vertical Track (Bottom->Top)                               |
| !=0 (bit 7==0) | !=0      | Length A & 0x7F is pixel width of Diagonal Track (Left-Right Bottom->Top)                     |
| !=0 (bit 7==1) | !=0      | Length A & 0x7F is pixel width of Diagonal Track (Left-Right Top->Bottom)

### Tile Row 16

Renders a complete row of tiles at tile row 16.

| Offset | Description                                                          |
|--------|----------------------------------------------------------------------| 
| 0x00   | Tile Index (see [Tiles](ZXSpectrum_Rollercoaster_DataFormats#Tiles)) |

If tile index is zero, then this is skipped.

### Platforms

Each of the platform styles shares its data format, there will be 1 block for each of the platform styles (Vertical,Horizontal,Diagonal NE,Diagonal SE) :

| Offset | Description                                                          |
|--------|----------------------------------------------------------------------|
| 0x00   | Number of Platforms                                                  |

If number of platforms is non 0, then the following data is repeated for each one :

| Offset | Description                                                               |
|--------|---------------------------------------------------------------------------|
| 0x00   | Tile Index (see [Tiles](ZXSpectrum_Rollercoaster_DataFormats#Tiles))      |
| 0x01   | Screen Attribute byte for tile colour                                     |
| 0x02   | Length of platform (Direction determined by Platform Data Block Position) |
| 0x03   | Row in tile grid (32x18) for first tile (0-17 TODO does this wrap?)       |
| 0x04   | Column in tile grid (32x18) for first tile (0-31 TODO does this wrap?)    |

### Large Tiles

There are 2 consecutive blocks of large tiles, the first are for consecutive large tiles in a horizontal direction, and the second are for consecutive large tiles in a vertical direction.
The format is the same for both :

| Offset | Description                                                          |
|--------|----------------------------------------------------------------------|
| 0x00   | Number of Large Tile Blocks                                          |

If number of large tiles is non 0, then the following data is repeated for each one :

| Offset | Description                                                                     |
|--------|---------------------------------------------------------------------------------|
| 0x00   | LoByte of source Graphics Address (points to rom for some tiles. e.g. caverns   |
| 0x01   | HiByte of source graphics Address                                               |
| 0x02   | Bit 7=flipX, Bit 6=flipY, Bits 0-5= num copies to draw (horizontally/vertically)|
| 0x03   | Width of Large Tile in pixels/8                                                 |
| 0x04   | Height of Large Tile in pixels                                                  |
| 0x05   | Screen Attribute byte for colour of large tile                                  |

The bitmap for large tiles is stored consecutively as a bitmap.

Large Tiles graphic data is ExclusiveOred with the screen bitmap, and their colour attributes are applied after. Note if the current screen attribute for a location to paint colour to, matches either of the bytes in Screen Data +0x12/+0x13 then the attribute is not overwritten with the colour of the
large tile.

### Attribute Block

This block allows painting of just colours to the screen, for instance, the multicoloured huts are rendered using this method :

| Offset | Description                                                          |
|--------|----------------------------------------------------------------------|
| 0x00   | Number of Screen Attribute blocks                                    |

If number of blocks is non 0, then the following data is repeated for each one :

| Offset | Description                                                                     |
|--------|---------------------------------------------------------------------------------|
| 0x00   | LoByte of attribute data Address                                                |
| 0x01   | HiByte of attribute data Address                                                |
| 0x03   | Width of Block to paint in pixels/8                                             |
| 0x04   | Height of Block to paint in pixels/8                                            |
| 0x05   | Column in tile grid (32x18) for first block (0-31 TODO does this wrap?)         |
| 0x06   | Row in tile grid (32x18) for first block (0-17 TODO does this wrap?)            |

The attribute colour data is stored consecutively.

The colour attributes are painted with the same rules as for Large tiles ie. if the current screen attribute for a location to paint colour to, matches either of the bytes in Screen Data +0x12/+0x13 then the attribute is not overwritten with the colour.

### Sign

A single sign (it doesn't have to be a sign, its a WxH block of tiles with a single colour or a message centered on row 17). 

| Offset | Description                                                          |
|--------|----------------------------------------------------------------------|
| 0x00   | Width (bit 7 indicates type - bits 6-0 are width in pixels/8)      |

If Width byte is non 0, then one of two blocks of data will follow, depending on the value of bit 7) :

#### Bit 7 is clear  (centers message on row 17 - begins with "THE ")

| Offset | Description                                                                     |
|--------|---------------------------------------------------------------------------------|
| 0x00   | Screen Attribute Byte of Message                                                |
| 0x01+  | Tile Index (Width count of tiles)                                               |

#### Bit 7 is set  (draws a sign to the game area)

| Offset | Description                                                                     |
|--------|---------------------------------------------------------------------------------|
| 0x00   | Screen Attribute Byte of Sign                                                   |
| 0x01   | Height of sign in pixels/8                                                      |
| 0x02   | Column in tile grid (32x18) for first block (0-31 TODO does this wrap?)         |
| 0x03   | Row in tile grid (32x18) for first block (0-17 TODO does this wrap?)            |
| 0x04+  | Tile Index (Width*Height count of tiles)                                        |

## Tiles

Tile data is 8x8 pixels in size (8 bytes since its a bitmap).

When looking up a tile, the address of its data is found by doing 0x7D00 + tile*8.

Some key tile locations :

| Tile Address | Tile Index | Description     |
|--------------|------------|-----------------|
| 0x7DC0       | 24         | Coin Bag        |

## Sprites

This is work in progress, there are a number of things to unpack with sprites, some might be hardwired, others might have flexibility  (hippo,horizontal platform in first room).

Sprites that are defined by MapOffset 0x09-0x0B are detailed here : If the count at 0x09 is non zero, then the data pointer (low byte at 0x0A and high byte at 0x0B) points to consecutive data for those sprites. 

The data for a sprite is 15 bytes in size, and is detailed here : 

| Offset | Description                                                                     |
|--------|---------------------------------------------------------------------------------|
| 0x00   | Flags (see [Sprite Flags](ZXSpectrum_Rollercoaster_DataFormats#Sprite-Flags))   |
| 0x01   | LoByte of base address of sprites graphics                                      |
| 0x02   | HiByte of base address of sprites graphics                                      |
| 0x03   | X position of sprite in pixels                                                  |
| 0x04   | Y position of sprite in pixels                                                  |
| 0x05   | Screen Attribute byte for sprite colour - If == 0x63 then no colour used        |
| 0x06   | Animation Flags (see [Sprite Animation Flags](ZXSpectrum_Rollercoaster_DataFormats#Sprite-Animation-Flags)) |
| 0x07   | Current Frame                                                                   |
| 0x08   | Width in pixels/8                                                               |
| 0x09   | Height in pixels                                                                |
| 0x0A   | LoByte of frame offset                                                          |
| 0x0B   | HiByte of frame offset                                                          |
| 0x0C   | Anim Delay Mask (Anded with counter, and sprite frame updated if result 0)      |
| 0x0D   | Range A (sprite moves between these values if both are non 0? )                 |
| 0x0E   | Range B (sprite moves between these values if both are non 0? )                 |

 Sprite graphics for a frame are done by _Current Frame * frame offset + base address_.

### Sprite Flags

| Bit (7==MSB) | Description                                  |
|--------------|----------------------------------------------|
| 0            | Stop Movement                                |
| 3            | Half Speed (1 pixel vs 2?)                   |
| 4            | Move Horizontally (defaults to vertical)     |

_If a bit number is present, code has been seen that at least look at its value_

### Sprite Animation Flags

Engine only really supports 2 frames of animation (todo look into animation update)

| Bit (7==MSB) | Description                                  |
|--------------|----------------------------------------------|
| 0            | Moving Right/Down Frame Count LSB            |
| 1            | Moving Left/Up Frame Count LSB               |
| 2            | Moving Right/Down (breaks frame counter)     |
| 3            | Moving Left/Up (breaks frame counter)        |
| 4            | Moving Right/Down (breaks frame count)       |
| 5            | Moving Left/Up (breaks frame count)          |
| 6            | Unknown (TODO)                               |
| 7            | Unknown (TODO)                               |

_If a bit number is present, code has been seen that at least look at its value_
