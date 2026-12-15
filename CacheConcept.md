# Cache Memory

## What types of cache does a computer use?

Cache memory exists in two main forms:

- **Hardware cache:** Primarily CPU cache, implemented near or inside the CPU.
- **Software cache:** Managed by software and stored in RAM or persistent storage such as an HDD or SSD.

## How does CPU cache improve performance?

CPU cache bridges the speed gap between the CPU and main memory (RAM). It stores frequently used instructions and data close to the processor so the CPU does not have to wait for slower RAM.

### What are L1, L2, and L3 cache?

| Cache level | Location | Size and speed | Purpose |
|---|---|---|---|
| L1 | Built into each CPU core | Smallest and fastest | Stores instructions and data currently in use |
| L2 | On-die, usually associated with a CPU core | Larger and slower than L1 | Stores less frequently used or additional working data |
| L3 | Shared on-die cache on the CPU chip | Largest and slowest CPU cache level | Shared by CPU cores and acts as the last cache level before RAM |

CPU cache uses SRAM (Static RAM). SRAM is faster and more expensive than the DRAM used for main system RAM.

## What is a software cache?

Software caches use larger, slower storage to hold frequently requested data.

### How does a disk cache work?

The operating system uses part of system RAM as a disk cache. It stores data recently read from an HDD or SSD.

If a program requests the same file data again, the OS can retrieve it from RAM instead of reading it from the slower disk.

### How does a browser cache work?

Web browsers store copies of downloaded assets on the local drive. These assets can include:

- Images
- CSS files
- JavaScript files
- Fonts
- Other reusable resources

The browser cache reduces network requests and load time by serving assets from the HDD or SSD instead of downloading them again.

## How does cache differ by storage location?

| Cache type | Primary storage |
|---|---|
| CPU cache | SRAM inside or near the CPU |
| Disk cache | System RAM |
| Browser cache | HDD or SSD |

## How do registers compare with cache memory?

| Feature | Registers | Cache memory |
|---|---|---|
| Purpose | Hold the data and instructions the CPU is actively processing | Store frequently accessed data for faster future requests |
| Location | Inside the CPU | On or very close to the CPU |
| Speed | Fastest memory | Faster than RAM, slower than registers |
| Size | Very small, often only a few bytes per register | Small to medium, from kilobytes to megabytes |
| CPU access | Accessed directly during execution | Used to retrieve recently accessed data from RAM |
| Analogy | A bowl holding ingredients for the current cooking step | A cabinet holding frequently used ingredients |

## Summary

The CPU cache hierarchy starts with the smallest and fastest level:

```text
Registers
  ↓
L1 cache
  ↓
L2 cache
  ↓
L3 cache
  ↓
RAM
  ↓
Disk
```
