# Fairlight

_Note - This is based on the the original release and has been reverse engineered as part of the editor work_

# Level Data

Fairlight screens consist of 2 elements, the background (encoded as a series of drawing commands), and the foreground or sprites.

The data for the screens begins at 0x68B0, and is stored as sequence of screens, with a 2 byte offset to the next one at the start. So to find a particular screen number, start at the beginning, and use the offset bytes to skip ahead while decrementing the number, until the number reaches zero, then skip 2 bytes to get to the required data.

# Screen Data

The visible (game area) is comprised of 256x192 pixels or 32x24 in terms of ZX Spectrum colour attributes. 

The game begins by clearing the bitmap and attribute areas, and an additional (temporary) bitmap at 0xC000 which during the drawing process is used as temporary storage when filling.

The drawing commands consist of a series of bytes, if the first byte is less than 0xC0, then it represents a pen move request. Otherwise
it represents a command as detailed in the following table. Note the first byte when drawing a screen is copied to address 0xFF8E (purpose unknown at this time), and then the address is incremented, so the drawing data for a screen starts at byte 1 (not 0). Note the drawing commands include the ability to save and restore state (are able to draw sub lists), so a stack structure is required to unpack.

See detailed description of commands by name after the following tables.

| Command Code | Width In Bytes | Command Name           | Brief Description                                                     |
|--------------|----------------|------------------------|-----------------------------------------------------------------------|
| 0x00-0xBF    | 2              | MOVE                   | First byte (command) is Y, Second byte is X                           |
| 0xC0         | 3              | SET_POS                | Second byte is Y, third byte is X                                     |
| 0xC1         | 1              | SET_FLAG_4             | Flag Bit 4 = 1                                                        |
| 0xC2         | 1              | RESET_FLAG_4           | Flag Bit 4 = 0                                                        |
| 0xC3         | 1              | SET_FLAG_2             | Flag Bit 2 = 1                                                        |
| 0xC4         | 1              | RESET_FLAG_2           | Flag Bit 2 = 0                                                        |
| 0xC5         | 1              | SET_FLAG_3             | Flag Bit 3 = 1                                                        |
| 0xC6         | 1              | RESET_FLAG_3           | Flag Bit 3 = 0                                                        |
| 0xC7         | 1              | SET_FLAG_5             | Flag Bit 5 = 1                                                        |
| 0xC8         | 1              | RESET_FLAG_5           | Flag Bit 5 = 0                                                        |
| 0xC9         | 1              | SET_FLAG_6             | Flag Bit 6 = 1                                                        |
| 0xCA         | 1              | RESET_FLAG_6           | Flag Bit 6 = 0                                                        |
| 0xCB         | 1              | SET_FLAG_0             | Flag Bit 0 = 1                                                        |
| 0xCC         | 1              | RESET_FLAG_0           | Flag Bit 0 = 0                                                        |
| 0xCD         | 1              | SET_FLAG_1             | Flag Bit 1 = 1                                                        |
| 0xCE         | 1              | RESET_FLAG_1           | Flag Bit 1 = 0                                                        |
| 0xCF         | 1              | UPDATE_LAST            | Set Last Position to Next Position                                    |
| 0xD5         | 2              | SET_LOOP               | Save current command address, and set loop counter to second byte     |
| 0xD6         | 1              | DEC_LOOP               | Decrement loop counter, if not 0, set current command address to saved|
| 0xE0         | 2              | GOSUB                  | second byte is index+1 in drawing table, draw sub list                |
| 0xE1         | 2              | GOSUB_SAVE             | as 0xE0, but also saves and restores flag bits, positions etc         |
| 0xE2         | 1              | COPY_TO_TEMP_SCREEN    | Copy the bitmap to the temp screen                                    |
| 0xE4         | 2+             | EXTENDED_COMMAND       | See extended command table (second byte is code)                      |
| 0xE5         | 1              | END                    | End Drawing (Pop 1 level of drawing stack, if empty screen done)      |
| 0xE6-0xFF    | 1              | FILL                   | Fill current position with pattern (Command Code - 0xE6 = index)      |

The above are the raw commands, but beware there are a sequence of flag bits, that modify the behaviour of some of the commands, and these are noted below :

| Flag Bit     | Description                            | Affects                                       |
|--------------|----------------------------------------|-----------------------------------------------|
| 2            | If set, last position is updated       | 0x00 - 0xBF                                   |
| 5            | If set, will draw line when moving     | 0x00 - 0xBF                                   |


