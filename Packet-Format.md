# Packet Format

Every game message is a RakNet user message. The payload after the id is a RakNet `BitStream`:
fields are packed bit by bit with no byte alignment between them.

## Packet id

The first one or two bytes select the RPC by its ordinal (see [RPC Ordinals](RPC-Ordinals)).
`ID_USER_PACKET_ENUM` is 134 (0x86).

| Ordinal | Bytes | Value |
|---|---|---|
| 0 to 120 | 1 | `ordinal + 0x86` (0x86 to 0xFE) |
| 121 to 376 | 2 | `0xFF`, then `ordinal - 121` |

Examples: RequestEquipInventoryItem (15) is `95`. EntityAdd (153) is `FF 20`. PerformJump (295)
is `FF AE`.

The escape byte is a single byte. Reading 16 bits after `0xFF` swallows the first payload byte
and decodes the wrong RPC.

## Primitives

| Name | Bits | Encoding |
|---|---|---|
| bit / bool | 1 | |
| ranged max M | `32 - clz32(M)` | unsigned value `0..M`, right-aligned |
| ranged index, table of N | `16 - clz16(N - 1)` | index into a client table. 0 = unset, entries start at 1 |
| full-width u32 | 32 | big-endian |
| optional u32 | 1 or 33 | presence bit, then a full-width u32 if set |
| escaped count, escape E | ranged max E, or that + 33 | if the value equals E, a presence bit and the real count as a full-width u32 follow |
| escaped length | 19 or 33 | 1 bit: 0 = short form, 18-bit length follows (up to 0x20000); 1 = long form, 32-bit length follows |
| string | 1, 10 + 8n or 18 + 8n | presence bit (0 = empty); then a "long" bit. Short (bit 0): an 8-bit length n < 255 and n UTF-8 bytes. Long (bit 1): n − 255 as ranged max 0xFF00 (16 bits), then n bytes, so n is 255 to 65535. Writer `FUN_00718AC0`, reader `FUN_007EA530` |
| UUID | 1 or 129 | presence bit, then four full-width u32 (see below) |

A ranged value wider than 8 bits is written low byte first (RakNet `WriteBits` with
right-aligned bits on a little-endian integer): every whole low byte goes out MSB first, then
the remaining high bits, also MSB first. A 10-bit value `v` is the 8 bits of `v & 0xFF`
followed by the 2 bits of `v >> 8`. Full-width u32 values are the exception: they are
big-endian.

Ranged sizes that come up often:

| max | bits |
|---|---|
| 1 | 1 |
| 2, 3 | 2 |
| 4 to 7 | 3 |
| 8 to 15 | 4 |
| 0x10 to 0x1F | 5 |
| 0x20 to 0x3F | 6 |
| 0x40 to 0x7F | 7 |
| 0x80 to 0xFF | 8 |
| 0x400 | 11 |
| 0x6400, 0x7F80 | 15 |
| 0x10000 | 17 |

### Fixed-point values

| Value | Encoding | Bits |
|---|---|---|
| world X, Z | `v * 64`, ranged max 0x10000 | 17 each |
| world Y | `v * 64 + 0x3FC0`, ranged max 0x7F80 | 15 |
| movement direction component | `v * 64 + 0x40`, ranged max 0x80 | 8 each |
| movement speed | `v * 8`, ranged max 0x78 | 7 |
| pitch / yaw | `v * 32 + 0x3200` degrees, ranged max 0x6400 | 15 each |
| scale | `v * 8`, ranged max 0x38 | 6 |

### UUIDs

A UUID is four 32-bit words. The client prints each word low nibble first, so word `i` is the
`i`-th group of 8 hex digits of `ToString("N")`, reversed, parsed as hex, and written big-endian.

## Reading a bit stream

The RakNet `BitStream` object keeps the bit count at `+0`, the read offset at `+8` and the data
pointer at `+0xC`. `ReadBits(dst, n, alignRight = true)` fills `dst` little-endian per byte, so a
field written with `WriteBits(BitConverter.GetBytes(v), n, true)` reads back as `v`.

`BitStream.Write(BitStream)` consumes the source's read pointer. Writing the same stream twice
without resetting the read pointer sends an empty block the second time.

## Server notes

RakNet's C# `BitStream(byte[] data, uint length, bool copy)` must be created with
`copy = true` for received packets. With `copy = false` the stream keeps a raw pointer into a
managed array that is pinned only during the constructor call. Once the garbage collector moves
the array, reads go to freed memory, and the server crashed with an access violation inside
`BitStream.ReadBits`.

Long strings: the emulator inherited a writer that sent a 32-bit length after the long bit and a
reader that refused long strings. Both now follow the client (`BitStreamExtensions.ReadString`
and `WriteString`), and the writer refuses strings over 65535 bytes.
