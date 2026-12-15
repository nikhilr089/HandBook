# Encryption and Hashing

## What is SHA?

SHA (Secure Hash Algorithm) converts data of any size into a fixed-size fingerprint called a digest or hash.

SHA is a one-way function. It is practical to compute the hash, but not practical to reconstruct the original input from the digest.

### What are the main SHA properties?

| Property | Meaning |
|---|---|
| Deterministic | The same input always produces the same hash |
| Fixed-length output | SHA-256 always produces 256 bits or 64 hexadecimal characters |
| Avalanche effect | A tiny input change produces a very different output |
| Pre-image resistance | It is impractical to recover an input from a digest |
| Collision resistance | It is impractical to find two inputs with the same hash |

Changing one bit of input should change approximately half of the output bits for SHA-256.

## How does SHA-256 hash `"abc"`?

The following is the high-level SHA-256 process.

### Step 1: Convert the message to bytes

```text
"abc" = 61 62 63 in hexadecimal
       = 01100001 01100010 01100011 in binary
```

The message is 24 bits long.

### Step 2: Pad the message

SHA-256 processes 512-bit blocks.

1. Append a `1` bit.
2. Append zero bits until the message length is 448 bits.
3. Append the original length as a 64-bit integer.

For `"abc"`:

```text
Original message: 24 bits
Padding:          1 bit, followed by 423 zero bits
Original length:  64-bit binary value for 24

Total:            512 bits
```

The padded block is one 512-bit message block.

### Step 3: Initialize the hash values

SHA-256 initializes eight 32-bit constants:

```text
H0 = 6a09e667
H1 = bb67ae85
H2 = 3c6ef372
H3 = a54ff53a
H4 = 510e527f
H5 = 9b05688c
H6 = 1f83d9ab
H7 = 5be0cd19
```

These constants are derived from the fractional parts of the square roots of the first eight prime numbers.

### Step 4: Prepare the message schedule

The 512-bit block is divided into sixteen 32-bit words:

```text
W0 through W15
```

Forty-eight additional words are generated:

```text
sigma0(x) = ROTR(x, 7) XOR ROTR(x, 18) XOR SHR(x, 3)
sigma1(x) = ROTR(x, 17) XOR ROTR(x, 19) XOR SHR(x, 10)

W[i] = W[i-16] + sigma0(W[i-15])
       + W[i-7] + sigma1(W[i-2])
```

All addition is modulo `2^32`.

- `ROTR(x, n)` rotates the bits to the right.
- `SHR(x, n)` shifts the bits right and adds zeros on the left.

Example:

```text
10110010 00000000 00000000 00000001
ROTR7:
00000001 01100100 00000000 00000000
```

### Step 5: Run the compression rounds

SHA-256 uses eight working variables:

```text
a, b, c, d, e, f, g, h
```

They begin with `H0` through `H7`.

Sixty-four constants `K0` through `K63` are derived from the cube roots of the first 64 primes.

For each round:

```text
Sigma1(e) = ROTR(e, 6) XOR ROTR(e, 11) XOR ROTR(e, 25)

Ch(e, f, g) =
    (e AND f) XOR (NOT e AND g)

T1 = h + Sigma1(e) + Ch(e, f, g) + K[i] + W[i]

Sigma0(a) = ROTR(a, 2) XOR ROTR(a, 13) XOR ROTR(a, 22)

Maj(a, b, c) =
    (a AND b) XOR (a AND c) XOR (b AND c)

T2 = Sigma0(a) + Maj(a, b, c)
```

Then the working variables are shuffled:

```text
h = g
g = f
f = e
e = d + T1
d = c
c = b
b = a
a = T1 + T2
```

This occurs 64 times for the block.

### Step 6: Add the state back

After all rounds:

```text
H0 = H0 + a
H1 = H1 + b
H2 = H2 + c
H3 = H3 + d
H4 = H4 + e
H5 = H5 + f
H6 = H6 + g
H7 = H7 + h
```

The additions are modulo `2^32`.

### Step 7: Produce the final digest

Concatenating the eight 32-bit values produces:

```text
ba7816bf8f01cfea414140de5dae2223
b00361a396177a9cb410ff61f20015ad
```

This is the standard SHA-256 digest of `"abc"`:

```text
ba7816bf8f01cfea414140de5dae2223
b00361a396177a9cb410ff61f20015ad
```

## Why is SHA useful?

SHA is useful for:

- Detecting accidental changes
- Building Merkle trees
- Deriving identifiers
- Supporting digital signatures
- Producing integrity digests
- Supporting HMAC

SHA alone does not prove who created or approved a value.

## What is HMAC?

HMAC (Hash-based Message Authentication Code) combines a secret key with a hash function.

It provides:

- **Message authentication:** Shows which party knew the shared key.
- **Tamper detection:** A changed message produces a different tag.
- **Keyed integrity protection:** SHA alone can be recomputed by anyone.

## What is the HMAC formula?

For hash function `H`, key `K`, and message `m`:

```text
K' = HMAC key padded or truncated to the hash block size

HMAC(K, m) =
    H((K' XOR opad) || H((K' XOR ipad) || m))
```

| Symbol | Meaning |
|---|---|
| `H` | Hash function, such as SHA-256 |
| `K` | Secret key |
| `K'` | Key padded or truncated to the block size |
| `m` | Message |
| `ipad` | 64 bytes of `0x36` for SHA-256 |
| `opad` | 64 bytes of `0x5C` for SHA-256 |
| `\|\|` | Concatenation |
| `XOR` | Bitwise exclusive OR |

## How is HMAC calculated with a key and message?

Example:

```text
Key:     "mysecret"
Message: "Hello"
```

### Step 1: Prepare the key

For SHA-256, the block size is 64 bytes.

```text
"mysecret" = 8 bytes
K'         = 8 key bytes + 56 zero bytes
```

If the key is longer than 64 bytes, it is hashed first and then padded.

### Step 2: Calculate the inner key

```text
ipad = 64 bytes of 0x36
inner_key = K' XOR ipad
```

For the first key byte:

```text
0x6D XOR 0x36 = 0x5B
```

For the remaining `"mysecret"` bytes:

```text
79 XOR 36 = 4F
73 XOR 36 = 45
65 XOR 36 = 53
63 XOR 36 = 55
72 XOR 36 = 44
65 XOR 36 = 53
74 XOR 36 = 42
```

Padded bytes:

```text
00 XOR 36 = 36
```

### Step 3: Calculate the inner hash

```text
inner_input = inner_key || "Hello"
inner_hash = SHA-256(inner_input)
```

### Step 4: Calculate the outer key

```text
opad = 64 bytes of 0x5C
outer_key = K' XOR opad
```

For the first key byte:

```text
0x6D XOR 0x5C = 0x31
```

### Step 5: Calculate the final HMAC

```text
hmac_input = outer_key || inner_hash
HMAC = SHA-256(hmac_input)
```

The result is a 32-byte authentication tag for SHA-256 HMAC.

## Why does HMAC use two hash stages?

The inner hash mixes the key with the message:

```text
K' XOR ipad + message
```

The outer hash wraps the inner digest with the key again:

```text
K' XOR opad + inner_digest
```

This structure prevents a keyless length-extension attack against the underlying hash.

## How is HMAC used?

Sender:

```text
tag = HMAC(secret_key, message)
send(message, tag)
```

Receiver:

```text
calculated_tag = HMAC(secret_key, received_message)
if calculated_tag == received_tag:
    authenticate
else:
    reject as tampered or invalid
```

Compare authentication tags using a constant-time comparison function when possible.

## What is RSA?

RSA (Rivest-Shamir-Adleman) is an asymmetric cryptographic algorithm.

It uses two related keys:

| Key | Purpose |
|---|---|
| Public key | Encryption and signature verification |
| Private key | Decryption and signing |

RSA security relies on the difficulty of factoring a large product of two prime numbers.

## How are RSA keys generated?

### Step 1: Choose two primes

For a demonstration:

```text
p = 61
q = 53
```

Real RSA primes contain hundreds or thousands of bits.

### Step 2: Calculate n

```text
n = p × q
n = 61 × 53
n = 3233
```

`n` is public.

### Step 3: Calculate Euler's totient

```text
phi(n) = (p - 1) × (q - 1)
phi(n) = 60 × 52
phi(n) = 3120
```

### Step 4: Choose e

Choose `e` such that:

```text
1 < e < phi(n)
gcd(e, phi(n)) = 1
```

Example:

```text
e = 17
gcd(17, 3120) = 1
```

Common real-world values include 65537.

### Step 5: Calculate d

`d` is the modular inverse of `e` modulo `phi(n)`:

```text
d × e ≡ 1 (mod phi(n))
d = 2753
```

Check:

```text
17 × 2753 = 46801
46801 = (15 × 3120) + 1
```

### The resulting keys

```text
Public key:  (e = 17, n = 3233)
Private key: (d = 2753, n = 3233)
```

## How does RSA encrypt a message?

Convert the message or block into an integer `m`, then compute:

```text
C = m^e mod n
```

Example:

```text
m = 65
C = 65^17 mod 3233
C = 2790
```

The ciphertext is `2790`.

## How does RSA decrypt the message?

Compute:

```text
m = C^d mod n
m = 2790^2753 mod 3233
m = 65
```

The original integer is recovered.

## Why does RSA encryption work?

RSA relies on Euler's theorem:

```text
m^phi(n) ≡ 1 (mod n)
```

Because:

```text
d × e = k × phi(n) + 1
```

For a suitable message `m`:

```text
C^d
= (m^e)^d
= m^(e × d)
= m^(k × phi(n) + 1)
= m
```

Real RSA requires secure padding, such as RSA-OAEP for encryption or RSA-PSS for signatures.

## How does RSA sign a message?

Signing uses the private key:

```text
signature = Hash(message)^d mod n
```

Verification uses the public key:

```text
Hash(message) = signature^e mod n
```

A valid signature proves:

- The signer possessed the private key.
- The signed data corresponds to the verified digest.

## How do SHA, HMAC, and RSA compare?

| Algorithm | Type | Key(s) | Purpose | Reversible |
|---|---|---|---|---|
| SHA-256 | Hash | None | Fingerprints data | No |
| HMAC | MAC | Shared secret | Authenticates messages | No |
| RSA | Asymmetric cryptography | Public and private | Encrypts, decrypts, and signs | Yes, with the correct key |

## How do these algorithms work together in HTTPS?

A simplified TLS flow is:

1. The server presents a certificate containing a public key.
2. The certificate signature is verified using cryptographic hashes and a trusted CA chain.
3. The client establishes a secure session key using a key exchange mechanism.
4. Modern TLS commonly uses ephemeral Diffie-Hellman rather than encrypting the session key directly with RSA.
5. Both sides use the session key with authenticated encryption, or HMAC-style integrity in legacy cipher suites.

The roles are:

```text
SHA:
  Produces hashes and supports signatures

HMAC:
  Authenticates messages with a shared key

RSA:
  Signs certificates or participates in compatible key exchange
```
