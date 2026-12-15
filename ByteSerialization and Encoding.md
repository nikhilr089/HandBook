# Byte Serialization and Encoding

## How do I serialize "Hi There, How are you doing" using different encodings?

The string contains only characters in the ASCII range. Each encoding therefore represents these characters differently.

### UTF-8

UTF-8 is a variable-length encoding:

- Characters U+0000 through U+007F use one byte.
- BMP characters outside ASCII use multiple bytes.
- No byte order mark (BOM) is required.

The characters are read in order and converted to their Unicode code points.

```text
H = 72
i = 105
space = 32
T = 84
```

Because every character is ASCII, each character uses one byte:

```text
[72, 105, 32, 84, 104, 101, 114, 101, 44, 32, 72, 111, 119, 32, 97, 114, 101, 32, 121, 111, 117, 32, 100, 111, 105, 110, 103]
```

### UTF-16 little-endian

UTF-16 uses two bytes for most characters in the Basic Multilingual Plane (BMP). Characters outside the BMP use surrogate pairs.

An optional BOM of `0xFEFF` indicates the byte order. The little-endian BOM is encoded as `255, 254`.

```text
H -> 72 -> 72, 0
i -> 105 -> 105, 0
space -> 32 -> 32, 0
T -> 84 -> 84, 0
```

Result:

```text
[255, 254, 72, 0, 105, 0, 32, 0, 84, 0, 104, 0, 101, 0, 114, 0, 101, 0, 44, 0, 32, 0, 72, 0, 111, 0, 119, 0, 32, 0, 97, 0, 114, 0, 101, 0, 32, 0, 121, 0, 111, 0, 117, 0, 32, 0, 100, 0, 111, 0, 105, 0, 110, 0, 103, 0]
```

### ASCII

ASCII is a fixed-length, single-byte encoding for characters U+0000 through U+007F.

```text
[72, 105, 32, 84, 104, 101, 114, 101, 44, 32, 72, 111, 119, 32, 97, 114, 101, 32, 121, 111, 117, 32, 100, 111, 105, 110, 103]
```

If a character is outside the ASCII range, it cannot be represented directly. The encoder may raise an exception or replace the character, depending on its configuration.

## What are the main encoding differences?

| Encoding | Character size | BOM | Non-ASCII support |
|---|---|---|---|
| UTF-8 | One to four bytes | No BOM normally | Full Unicode |
| UTF-16 | Two bytes for BMP characters, four bytes for supplementary characters | Often uses a BOM | Full Unicode |
| ASCII | One byte | No | U+0000 through U+007F only |

For this string:

- UTF-8 and ASCII produce the same byte sequence.
- UTF-16 little-endian inserts a BOM and adds a zero byte after every character.

## How are bits transmitted through a network?

Encoding, modulation, packetization, and demodulation convert digital data into physical signals and then reconstruct it at the destination.

### 1. How are bits converted into physical signals?

The bit sequence `01001000` represents the letter `H` in ASCII or UTF-8.

The network interface converts binary values into changes in a physical medium:

- Copper cables use voltage or electrical levels.
- Fiber-optic cables use light pulses.
- Wireless networks use radio wave properties.

## Which physical signals are used for wired networks?

### Electrical signals

Ethernet over copper cables represents bits with voltage transitions:

```text
1 = high voltage
0 = low voltage
```

The exact voltage levels and encoding scheme depend on the Ethernet standard.

The Network Interface Card (NIC) sends these electrical transitions through the cable at a controlled interval. A receiver interprets the transitions and reconstructs the bits.

### Fiber-optic signals

Fiber-optic networks represent bits with light pulses:

- Pulse of light: `1`
- No pulse: `0`

The absence or presence of light depends on the optical standard and modulation scheme.

## Which physical signals are used for wireless networks?

Wireless networks transmit data through modulated radio waves. Modulation changes one or more properties of the wave.

| Technique | Property changed |
|---|---|
| ASK | Amplitude |
| FSK | Frequency |
| PSK | Phase |

The process is:

```text
Binary data
  ↓
Radio-frequency modulation
  ↓
Radio waves broadcast through the air
  ↓
Receiver demodulates the waves
  ↓
Original binary data
```

## How is transmitted data prepared and checked?

Before transmission, higher network layers group the data into packets or frames.

### Packetization

Each packet commonly contains:

- A header with source and destination information
- Protocol metadata
- A payload containing the application data
- Optional padding or fields required by the protocol

### Error detection

Packets may include error-detection information such as:

- A checksum
- A cyclic redundancy check (CRC)
- A protocol-specific integrity mechanism

Error detection helps the receiver determine whether a received packet was corrupted during transmission.

## How does data travel through the network?

Once encoded into an electrical, optical, or radio signal, the data travels through the network medium.

- Ethernet cables carry electrical signals.
- Fiber-optic cables carry light pulses.
- Wi-Fi carries radio waves.

Routers, switches, repeaters, and other network devices process or forward the signal based on network protocols and addressing information.

## How is the original data reconstructed at the destination?

The receiver performs these steps:

1. **Demodulate** the radio wave or decode the wired signal.
2. **Convert** the physical signal back into binary bits.
3. **Validate** packet headers and error-detection fields.
4. **Reassemble** packets into the original data stream.
5. **Decode** the byte sequence using the correct character encoding.

For example:

```text
01001000
  ↓
Physical transmission
  ↓
Receiver reconstructs 01001000
  ↓
ASCII or UTF-8 decodes it as H
```

## Summary

The complete flow is:

```text
Application string
  ↓
Character encoding
  ↓
Binary bytes
  ↓
Packetization
  ↓
Physical-layer modulation
  ↓
Electrical, optical, or radio transmission
  ↓
Reception and demodulation
  ↓
Packet reassembly
  ↓
Character decoding
  ↓
Original data
```
