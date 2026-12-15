# AES (Advanced Encryption Standard)

AES is a substitution-permutation network that operates on 128-bit (16-byte) blocks of data at a time. It arranges each block into a 4×4 grid of bytes called the **State** and repeatedly scrambles and mixes those bytes across multiple rounds using subkeys derived from the main secret key.

## Core concepts: confusion and diffusion

Cryptography relies on two properties introduced by Claude Shannon:

- **Confusion:** Makes the relationship between the secret key and the ciphertext as complex as possible, so guessing the key from the output is difficult.
- **Diffusion:** Spreads the influence of each plaintext and key bit across many ciphertext bits. Changing even one input bit changes the output significantly—the **avalanche effect**.

AES achieves both properties by repeating four operations in each standard round.

1. **SubBytes (confusion):** Replaces each byte in the 4×4 State using the fixed AES S-box, adding non-linearity.
2. **ShiftRows (diffusion across rows):** Shifts row 0 by 0 bytes, row 1 left by 1 byte, row 2 left by 2 bytes, and row 3 left by 3 bytes.
3. **MixColumns (diffusion within columns):** Mixes the four bytes in each column using finite-field multiplication in GF(2^8). This operation is skipped in the final round.
4. **AddRoundKey (key mixing):** XORs the 128-bit State with a 128-bit round key generated from the main key by the key schedule.

## Rounds and key sizes

All AES variants use a 128-bit block size, but differ in key length and number of rounds:

| Variant | Key size | Round keys needed | Total rounds |
|---|---:|---:|---:|
| AES-128 | 128 bits (16 bytes) | 11 | 10 |
| AES-192 | 192 bits (24 bytes) | 13 | 12 |
| AES-256 | 256 bits (32 bytes) | 15 | 14 |

Before Round 1, AES runs an initial **AddRoundKey** step using the first round key. Each round then applies SubBytes, ShiftRows, MixColumns, and AddRoundKey, except for the final round, which skips MixColumns. Decryption reverses the steps in inverse order using the round keys in reverse.

## Why block modes matter for real files

A single AES block is only 16 bytes, while images and documents can be megabytes long. A mode of operation, such as GCM or CBC, defines how multiple blocks are processed.

- Modes prevent identical plaintext blocks from necessarily producing identical ciphertext blocks.
- Authenticated modes such as GCM add an authentication tag to detect tampering.

## Step-by-step AES round example

The following example walks through one full round:

```text
SubBytes -> ShiftRows -> MixColumns -> AddRoundKey
```

### 1. Starting State

AES fills a 4×4 byte grid column by column. Suppose, after the initial AddRoundKey (Round 0), the State is:

|  | Col 0 | Col 1 | Col 2 | Col 3 |
|---|---|---|---|---|
| Row 0 | 00 | 00 | 00 | 00 |
| Row 1 | 01 | 01 | 01 | 01 |
| Row 2 | 02 | 02 | 02 | 02 |
| Row 3 | 03 | 03 | 03 | 03 |

### 2. SubBytes

Every byte is replaced using the fixed AES S-box:

| Input | S-box output |
|---:|---:|
| 00 | 63 |
| 01 | 7C |
| 02 | 77 |
| 03 | 7B |

The State after SubBytes is:

|  | Col 0 | Col 1 | Col 2 | Col 3 |
|---|---|---|---|---|
| Row 0 | 63 | 63 | 63 | 63 |
| Row 1 | 7C | 7C | 7C | 7C |
| Row 2 | 77 | 77 | 77 | 77 |
| Row 3 | 7B | 7B | 7B | 7B |

### 3. ShiftRows

Each row shifts left by its row index:

| Row | Shift | Result |
|---|---|---|
| 0 | 0 bytes | `63, 63, 63, 63` |
| 1 | 1 byte | `7C, 7C, 7C, 7C` |
| 2 | 2 bytes | `77, 77, 77, 77` |
| 3 | 3 bytes | `7B, 7B, 7B, 7B` |

With identical values in every column, the grid looks unchanged here. If the columns contained distinct values, ShiftRows would move each row's bytes into different columns.

### 4. MixColumns

Each four-byte column is multiplied by the fixed AES matrix modulo the polynomial:

```text
x^8 + x^4 + x^3 + x + 1 (0x11B)
```

Addition in this field is XOR (`^`).

Consider Column 0:

```text
[63, 7C, 77, 7B]
```

Multiplying a byte by `02`, also called `xtime`, shifts it left by one bit. If the top bit was 1, XOR the result with `0x1B`:

| Operation | Results |
|---|---|
| `02 * byte` | `02 * 63 = C6`, `02 * 7C = F8`, `02 * 77 = EE`, `02 * 7B = F6` |
| `03 * byte` | `03 * 63 = C6 ^ 63 = A5`, `03 * 7C = F8 ^ 7C = 84`, `03 * 77 = EE ^ 77 = 99`, `03 * 7B = F6 ^ 7B = 8D` |

The four new bytes in Column 0 are:

- Row 0: `C6 ^ 84 ^ 77 ^ 7B = 4E`
- Row 1: `63 ^ F8 ^ 99 ^ 7B = 79`
- Row 2: `63 ^ 7C ^ EE ^ 8D = 7C`
- Row 3: `A5 ^ 7C ^ 77 ^ F6 = 58`

Columns 1, 2, and 3 undergo the same calculation, producing:

|  | Col 0 | Col 1 | Col 2 | Col 3 |
|---|---|---|---|---|
| Row 0 | 4E | 4E | 4E | 4E |
| Row 1 | 79 | 79 | 79 | 79 |
| Row 2 | 7C | 7C | 7C | 7C |
| Row 3 | 58 | 58 | 58 | 58 |

### 5. AddRoundKey

AES XORs every byte in the State with the corresponding byte of Round Key 1.

For example, if Round Key 1 starts with `10 11 12 13` in Column 0:

| State byte | Round-key byte | XOR result |
|---:|---:|---:|
| 4E | 10 | 5E |
| 79 | 11 | 68 |
| 7C | 12 | 6E |
| 58 | 13 | 4B |

This completes Round 1. AES repeats the round cycle:

- 10 rounds for AES-128
- 12 rounds for AES-192
- 14 rounds for AES-256

MixColumns is omitted in the final round.
