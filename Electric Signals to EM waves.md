# From Digital Signals to Electromagnetic Waves

## How are characters converted into binary?

A character encoding maps characters to byte values. In ASCII:

| Character | Decimal | 8-bit binary |
|---|---:|---|
| `H` | 72 | `01001000` |
| `i` | 105 | `01101001` |
| Space | 32 | `00100000` |
| `'` | 39 | `00100111` |

The character `'` is not decimal 145 in standard ASCII. Decimal 145 belongs to extended or locale-specific 8-bit character sets, not ordinary ASCII.

Example:

```text
"Hi" -> H + i
     -> 01001000 01101001
```

## How is a binary sequence converted into a wireless signal?

A binary sequence is usually processed through several stages:

```text
Text
  ↓ Character encoding
Bytes
  ↓ Packetization
Packets
  ↓ Modulation
Symbols
  ↓ Radio modulation
Electromagnetic waves
```

The receiving side reverses these steps:

```text
Electromagnetic waves
  ↓ Demodulation
Symbols
  ↓ Packet decoding
Packets
  ↓ Character decoding
Text
```

## How does amplitude modulation represent data?

In amplitude modulation (AM), the carrier frequency remains constant while its amplitude changes.

For binary amplitude-shift modulation:

| Bit | Carrier amplitude |
|---|---|
| `1` | High |
| `0` | Low |

Example pattern:

```text
Digital data: 1 0 1 0
AM carrier:   ^ . ^ .
              high low high low
```

In an analog AM broadcast, the carrier amplitude follows a continuous information signal. In digital transmission, the waveform represents discrete symbols.

## What are the advantages and disadvantages of AM?

| Advantages | Disadvantages |
|---|---|
| Simpler to implement | Strongly affected by electrical noise |
| Historically used for AM radio | Changes in amplitude may represent interference |
| Lower bandwidth than FM | Less noise-resistant |

## How does frequency modulation represent data?

In frequency modulation (FM), the carrier amplitude remains approximately constant while the carrier frequency changes.

For binary frequency-shift modulation:

| Bit | Carrier frequency |
|---|---|
| `1` | Higher |
| `0` | Lower |

Example:

```text
Digital data: 1 0 1 0
FM carrier:   fast slow fast slow
```

Because noise mostly affects amplitude, FM is generally more resistant to many forms of interference than AM.

## What are the advantages and disadvantages of FM?

| Advantages | Disadvantages |
|---|---|
| Better noise resistance | More complex circuitry |
| Generally higher audio quality | Higher bandwidth requirement |
| Constant-amplitude operation | More spectrum is used |

## What is the difference between AM and FM?

| Feature | AM | FM |
|---|---|---|
| Modulated property | Amplitude | Frequency |
| Noise sensitivity | High | Lower |
| Bandwidth | Lower | Higher |
| Hardware complexity | Lower | Higher |
| Common applications | AM radio and simple systems | FM radio and high-fidelity analog audio |

AM and FM are primarily foundational analog modulation concepts. Modern digital networks usually use modulation schemes such as phase-shift keying (PSK), frequency-shift keying (FSK), or quadrature amplitude modulation (QAM).

## What happens during encoding?

Encoding converts application data into a representation suitable for transmission.

### What character encodings are available?

| Encoding | Characteristics |
|---|---|
| ASCII | 7-bit character values, commonly stored as 8-bit bytes |
| UTF-8 | 1–4 bytes per character; backward-compatible with ASCII |
| UTF-16 | Two-byte units, with supplementary characters requiring surrogate pairs |
| Base64 | Represents binary data using printable ASCII characters |

Base64 encodes three binary bytes into four printable characters, adding approximately 33 percent overhead.

### Why might data be compressed?

Compression removes repeated or predictable information before transmission.

Examples include:

- Gzip
- Deflate
- Brotli
- LZ77-based formats

Compression reduces payload size but requires the receiver to decompress the data.

## What happens during packetization?

Packetization divides a large message or file into smaller packets that fit network limits.

For Ethernet, the maximum transmission unit (MTU) is commonly 1500 bytes, although this varies by network.

## What is inside a network packet?

A packet normally contains a header and a payload.

```text
+----------------------+
| Packet Header        |
| - Source address     |
| - Destination address|
| - Sequence number    |
| - Error check        |
+----------------------+
| Payload              |
| Encoded application  |
| data                 |
+----------------------+
```

### What is the role of the header?

The header provides routing, sequencing, and integrity information.

Examples include:

- Source and destination addresses
- Port or protocol fields
- Sequence number
- Checksum or CRC
- Fragment or packet flags

### What is the role of the payload?

The payload contains the application data or part of a larger byte stream.

## Why is packetization useful?

| Benefit | Explanation |
|---|---|
| Efficient transmission | Packets fit within network frame and MTU limits |
| Error recovery | Only a damaged packet usually needs retransmission |
| Routing | Packets can use different network paths |
| Reordering | Sequence numbers allow packets to be reconstructed |

## How does the receiver reassemble packets?

1. Receive packets.
2. Check packet headers.
3. Validate checksums or CRC values.
4. Request retransmission if an error is detected.
5. Sort packets by sequence number.
6. Combine packet payloads.
7. Decode the reconstructed byte stream.

## How is "Hi There!" transmitted over a network?

### Step 1: Encode the text

```text
'H' -> 72  -> 0x48
'i' -> 105 -> 0x69
' ' -> 32  -> 0x20
'T' -> 84  -> 0x54
```

### Step 2: Divide the bytes

The byte sequence is divided into packets according to MTU and protocol limits.

### Step 3: Send the packets

Routers forward packets based on source and destination addressing.

### Step 4: Reassemble and decode

The receiver sorts packets, checks for errors, combines the payloads, and decodes the bytes into `"Hi There!"`.

## How is "Hi There, How are you" transmitted over Wi-Fi?

### Step 1: How is the message converted to binary?

ASCII or UTF-8 converts the text to bytes.

Using ASCII:

```text
H = 01001000
i = 01101001
  = 00100000
T = 01010100
h = 01101000
e = 01100101
r = 01110010
e = 01100101
, = 00101100
```

The complete byte sequence is:

```text
01001000 01101001 00100000 01010100 01101000
01100101 01110010 01100101 00101100 00100000
01001000 01101111 01110111 00100000 01100001
01110010 01100101 00100000 01111001 01101111
01110101
```

### Step 2: How is the binary data packetized?

Wi-Fi uses link-layer frames containing data from higher network layers. The complete text is divided into one or more packets or frames, not necessarily one packet per word.

The frame contains addressing, sequencing or ordering information, and error detection.

### Step 3: How is the data modulated?

Wi-Fi uses digital modulation combined with Orthogonal Frequency Division Multiplexing (OFDM).

- **QAM:** Maps bit groups to amplitude and phase combinations.
- **OFDM:** Splits data across multiple parallel subcarriers.
- **Higher-order QAM:** Carries more bits per symbol but is less tolerant of noise.

The Wi-Fi radio typically operates near 2.4 GHz, 5 GHz, or 6 GHz. The exact carrier frequency depends on the channel.

### Step 4: How is the signal transmitted?

The Wi-Fi transmitter sends the modulated signal to its antenna. The antenna converts electrical signals into electromagnetic radio waves.

The waves may be affected by:

- Distance
- Walls and obstacles
- Interference
- Multipath fading
- Other Wi-Fi networks

Modern Wi-Fi uses mechanisms such as MIMO, beamforming, retransmission, and error correction to improve reliability.

### Step 5: How does the receiver capture the signal?

The receiving antenna converts electromagnetic waves back into electrical signals.

The receiver then:

1. Demodulates the radio signal.
2. Uses the OFDM subcarrier information.
3. Converts symbols back into bits.
4. Reassembles and orders the frames.

### Step 6: How are transmission errors handled?

The receiver checks integrity using CRC or frame-level error detection.

It may also use forward error correction (FEC). If a frame fails validation or is lost, the sender retransmits it.

### Step 7: How is the text reconstructed?

The receiver:

1. Reorders frames or packets.
2. Validates them.
3. Combines their payloads.
4. Decodes the bytes using ASCII or UTF-8.

The result is `"Hi There, How are you"`.

## How does QAM map binary data to symbols?

QAM combines amplitude and phase to represent groups of bits.

The in-phase component is usually labeled **I**, and the quadrature component is labeled **Q**.

Each point in an I-Q constellation represents a symbol.

## How does 16-QAM map `"Hi"`?

ASCII encoding produces:

```text
"Hi" = 01001000 01101001
```

Because 16-QAM carries 4 bits per symbol, divide the data into 4-bit groups:

```text
0100 1000 0110 1001
```

## What are the 16-QAM symbols?

Using a simple hexadecimal-style index:

| 4-bit value | Symbol number |
|---|---:|
| `0000` | 1 |
| `0001` | 2 |
| `0010` | 3 |
| `0011` | 4 |
| `0100` | 5 |
| `0101` | 6 |
| `0110` | 7 |
| `0111` | 8 |
| `1000` | 9 |
| `1001` | 10 |
| `1010` | 11 |
| `1011` | 12 |
| `1100` | 13 |
| `1101` | 14 |
| `1110` | 15 |
| `1111` | 16 |

The mapped symbols are:

| 4-bit group | Symbol | Example I-Q coordinate |
|---|---:|---|
| `0100` | 5 | `(2, -2)` |
| `1000` | 9 | `(-2, -2)` |
| `0110` | 7 | `(2, 2)` |
| `1001` | 10 | `(-2, 2)` |

Coordinates depend on the selected 16-QAM constellation and Gray-coding convention.

## What does a 16-QAM constellation look like?

An I-Q constellation is a graph with:

- Horizontal axis: I, in-phase component
- Vertical axis: Q, quadrature component

```text
Q
 ^
 |       (-2, 2)         (2, 2)
 |          *               *
 |
 |       (-2,-2)         (2,-2)
 |          *               *
 +--------------------------------> I
```

The complete 16-QAM constellation uses four I values and four Q values:

```text
Q
 ^
 |  *   *   *   *
 |  *   *   *   *
 |  *   *   *   *
 |  *   *   *   *
 +------------------> I
```

Each point represents a unique combination of I and Q and, therefore, a unique 4-bit symbol.

## How are QAM symbols transmitted?

For each symbol:

1. Convert the bits to an I-Q coordinate.
2. Apply the coordinate to the carrier waveform.
3. Change amplitude and phase of the carrier.
4. Combine the symbol with OFDM subcarriers.
5. Send the modulated radio signal.

At the receiver, the demodulator estimates the received I-Q position and selects the nearest symbol.

## Summary

```text
1. Encode text into bytes.
2. Packetize or frame the bytes.
3. Map bits into QAM symbols.
4. Spread symbols across OFDM subcarriers.
5. Convert electrical signals into radio waves.
6. Capture and demodulate the waves.
7. Check, reorder, and reassemble packets.
8. Decode bytes back into text.
```
