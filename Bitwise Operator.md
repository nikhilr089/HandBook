# Real-World Uses of Bitwise Operations in .NET

Bitwise operations are most common in permission systems, networking, cryptography, graphics, and performance-sensitive code.

## 1. Permissions and feature flags

The `[Flags]` attribute is commonly used for permissions and feature flags.

```csharp
[Flags]
public enum Permission
{
    None   = 0,
    Read   = 1 << 0,
    Write  = 1 << 1,
    Delete = 1 << 2,
    Admin  = 1 << 3
}
```

| Permission | Binary |
|---|---|
| None | `0000` |
| Read | `0001` |
| Write | `0010` |
| Delete | `0100` |
| Admin | `1000` |

```csharp
// Grant permissions
Permission userPerms = Permission.Read | Permission.Write;

// Check for Write
bool canWrite = (userPerms & Permission.Write) != 0;

// Revoke Write
userPerms &= ~Permission.Write;

// Toggle Delete
userPerms ^= Permission.Delete;
```

Instead of storing four separate Boolean columns in a database, an application stores one integer. This is similar to Linux file permissions such as `rwxr-xr-x`.

## 2. Network and IP address manipulation

Bitwise operations are useful for subnet calculations, IP parsing, and socket programming.

### Check whether an IP is in a subnet

```csharp
uint ip     = 0xC0A80105; // 192.168.1.5
uint subnet = 0xC0A80100; // 192.168.1.0
uint mask   = 0xFFFFFF00; // /24 mask

bool inSubnet = (ip & mask) == (subnet & mask);
```

### Extract IP octets

```csharp
uint packed = 0xC0A80105;

byte octet1 = (byte)(packed >> 24);
byte octet2 = (byte)(packed >> 16 & 0xFF);
byte octet3 = (byte)(packed >> 8 & 0xFF);
byte octet4 = (byte)(packed & 0xFF);
```

This produces:

| Octet | Value |
|---|---:|
| 1 | 192 |
| 2 | 168 |
| 3 | 1 |
| 4 | 5 |

Operating systems use similar operations internally when routing network packets.

## 3. Hashing and cryptography

Bitwise operations are fundamental to cryptographic algorithms. For example, a SHA-256 helper function can use rotation and XOR operations:

```csharp
uint Sigma0(uint x) =>
    RotateRight(x, 7) ^ RotateRight(x, 18) ^ (x >> 3);

uint RotateRight(uint x, int n) =>
    (x >> n) | (x << (32 - n));
```

SHA-256 also uses choice and majority functions:

```csharp
uint Ch(uint e, uint f, uint g) =>
    (e & f) ^ (~e & g);

uint Maj(uint a, uint b, uint c) =>
    (a & b) ^ (a & c) ^ (b & c);
```

Cryptographic implementations in .NET use these and similar bitwise operations internally.

## 4. Graphics and color manipulation

Each pixel may be stored as a packed ARGB integer.

```csharp
int color = 0xFFAB3C10; // Alpha=FF, R=AB, G=3C, B=10

byte alpha = (byte)(color >> 24 & 0xFF);
byte red   = (byte)(color >> 16 & 0xFF);
byte green = (byte)(color >> 8 & 0xFF);
byte blue  = (byte)(color & 0xFF);
```

| Channel | Hex | Decimal |
|---|---:|---:|
| Alpha | `FF` | 255 |
| Red | `AB` | 171 |
| Green | `3C` | 60 |
| Blue | `10` | 16 |

Pack the channels back into one integer:

```csharp
int packed =
    (alpha << 24) |
    (red << 16) |
    (green << 8) |
    blue;
```

WinForms, WPF, and SkiaSharp use packed representations internally.

## 5. Packing unique IDs

Multiple IDs or flags can be combined into one 64-bit value.

```csharp
long Pack(uint userId, uint sessionId, byte roleFlags)
{
    return ((long)userId << 32) |
           ((long)sessionId << 8) |
           roleFlags;
}
```

Unpack the values:

```csharp
uint userId = (uint)(packed >> 32);
uint sessionId = (uint)(packed >> 8 & 0xFFFFFF);
byte roleFlags = (byte)(packed & 0xFF);
```

This technique appears in distributed IDs, database row IDs, and high-throughput systems.

## 6. Checking odd and even values

For integer `i`, bit `0` determines whether the value is odd or even:

```csharp
for (int i = 0; i < rows; i++)
{
    bool isEven = (i & 1) == 0;
    row.Background = isEven ? Colors.White : Colors.LightGray;
}
```

Using `i & 1` is faster than `i % 2` in tight loops, although the difference is usually small.

## 7. Counting set bits

Counting set bits is useful for data compression, error correction, and Hamming distance calculations.

```csharp
int CountBits(int n)
{
    int count = 0;

    while (n != 0)
    {
        n &= n - 1;
        count++;
    }

    return count;
}
```

Example:

```csharp
int permCount = CountBits((int)userPerms);
```

Starting with .NET 6, `System.Numerics.BitOperations.PopCount` provides an optimized implementation.

## 8. Checking whether a number is a power of two

```csharp
bool IsPowerOfTwo(int n) =>
    n > 0 && (n & (n - 1)) == 0;
```

Example:

```csharp
int bufferSize = config.GetValue<int>("BufferSize");

if (!IsPowerOfTwo(bufferSize))
{
    throw new ConfigException("BufferSize must be a power of 2");
}
```

Power-of-two sizes are useful for memory alignment, caching, buffers, and ring structures.

## 9. Finding the next power of two

```csharp
int NextPowerOfTwo(int n)
{
    n--;
    n |= n >> 1;
    n |= n >> 2;
    n |= n >> 4;
    n |= n >> 8;
    n |= n >> 16;
    return n + 1;
}
```

Examples:

```text
NextPowerOfTwo(100) = 128
NextPowerOfTwo(500) = 512
```

This pattern resembles how collection types allocate or resize internal storage.

## 10. Using XOR to find a missing number

XOR cancels matching values:

```csharp
int FindMissing(int[] arr, int n)
{
    int xor = 0;

    for (int i = 1; i <= n; i++)
    {
        xor ^= i;
    }

    foreach (var value in arr)
    {
        xor ^= value;
    }

    return xor;
}
```

Duplicates cancel, while the missing number remains.

## Summary

| Trick | Typical use |
|---|---|
| `\|`, `&`, `~`, `^` on enums | `[Flags]` enums and permission systems |
| Shift and mask | IP parsing, color channels, and ID packing |
| Rotate, XOR, AND, OR | SHA, HMAC, and AES internals |
| `n & 1` | Odd/even checks and loop alternation |
| `n & (n - 1) == 0` | Power-of-two validation |
| `n & (n - 1)` loop | Bit counting and Hamming distance |
| XOR accumulation | Duplicate or missing-value detection |
| Packing into `long` | Distributed IDs and database identifiers |
