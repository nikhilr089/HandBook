# Windows USB AutoRun and AutoPlay

Modern Windows systems restrict fully automatic execution of an executable when a USB device is inserted. These restrictions are security controls intended to prevent malware from spreading through removable media.

Use any of the configurations below only in controlled environments where you have administrative rights and understand the security implications.

## Option 1: Create a bootable USB

A bootable USB can execute an executable when the system boots from it.

1. Use Rufus to create a bootable USB with an environment such as FreeDOS or Windows Preinstallation Environment (WinPE).
2. Configure an automatic startup script:
   - FreeDOS: `autoexec.bat`
   - WinPE: `startup.cmd`
3. Configure the computer to boot from the USB device.

This method starts the system directly from the USB and does not rely on the installed operating system.

## Option 2: Configure automatic execution on Windows

Automatic execution without a reboot or user action generally requires administrative changes that may circumvent modern Windows security features.

### 1. Change the local policy

Press `Win + R`, enter `gpedit.msc`, and press Enter.

Navigate to:

```text
Computer Configuration
  > Administrative Templates
  > Windows Components
  > AutoPlay Policies
```

Enable **Turn off AutoPlay for all devices**. In documentation for older configurations, enabling or disabling this setting may also require an administrator to update related registry values.

### 2. Change the registry

Open Registry Editor and navigate to:

```text
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer
```

The `NoDriveTypeAutoRun` value is a bitmask that controls which drive types run automatically.

Create or update the value as hexadecimal:

```text
0x00000091
```

## Option 3: Monitor USB insertion with PowerShell

If you can deploy scripts or software on the target system, a PowerShell script can monitor removable volumes and launch an executable.

```powershell
while ($true) {
    $drives = Get-WmiObject Win32_Volume |
        Where-Object { $_.DriveType -eq 2 }

    foreach ($drive in $drives) {
        if (Test-Path "$($drive.DriveLetter):\your_program.exe") {
            Start-Process "$($drive.DriveLetter):\your_program.exe"
            break
        }
    }

    Start-Sleep -Seconds 5
}
```

Replace `your_program.exe` with the executable's actual name. Running this script continuously requires appropriate deployment and administrative controls.

## Important considerations

- These methods can require administrative privileges.
- Automatic executable launch from removable media creates significant malware and security risks.
- Modern Windows versions intentionally limit or remove fully automatic execution behavior.
- These techniques are appropriate only for environments where the administrator controls and validates the target systems.

## `NoDriveTypeAutoRun` values

The `NoDriveTypeAutoRun` value is stored in:

```text
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer
```

It is an 8-bit bitmask. Setting a bit disables AutoRun for that drive type.

| Bit | Hex value | Drive type |
|---|---:|---|
| 0 | `0x01` | Reserved |
| 1 | `0x02` | Drive with no root directory or unknown type |
| 2 | `0x04` | Removable drives, including USB drives |
| 3 | `0x08` | Fixed drives, including internal drives |
| 4 | `0x10` | Network drives |
| 5 | `0x20` | CD-ROM drives |
| 6 | `0x40` | RAM disks |
| 7 | `0x80` | Reserved |

### `0x00000091`

Binary representation:

```text
10010001
```

Breakdown:

- `0x80`: Reserved drive types
- `0x10`: Network drives
- `0x01`: Reserved drive types

This value disables AutoRun for the network and reserved categories in older Windows configurations. It does not set the USB/removable-drive bit (`0x04`), so USB AutoPlay behavior may remain available.

### `0x000000FF`

Binary representation:

```text
11111111
```

Every bit is set, so this value disables AutoRun across all represented drive types, including:

- Removable/USB drives
- CD-ROM drives
- Fixed drives
- Network drives
- RAM disks

## `0x91` versus `0xFF`

| Value | Security behavior | Typical purpose |
|---|---|---|
| `0x91` | Disables selected drive types in older configurations | Allows removable-media handling while disabling network/reserved categories |
| `0xFF` | Disables all drive types | Maximum AutoRun restriction |

Use `0xFF` in most environments unless an administrator has a specific, controlled use case.

## How to modify the registry value

1. Open Registry Editor:

   ```text
   Win + R
   regedit
   ```

2. Navigate to:

   ```text
   HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer
   ```

3. Find `NoDriveTypeAutoRun`.
4. Double-click the value.
5. Enter `91` or `FF` in hexadecimal.
6. Restart the system for the change to take effect.

## Security note

Enabling automatic execution can make systems vulnerable to malware distributed through USB drives and other removable media. `0xFF` is safer for most scenarios.

## Why bit 7 equals `0x80`

Binary positions are counted from right to left, starting at 0:

```text
2^7 = 128
```

An eight-bit value with only bit 7 set is:

```text
10000000
```

Conversions:

```text
10000000 binary = 128 decimal = 0x80 hexadecimal
```

## Why bit 4 equals `0x10`

Bit 4 represents:

```text
2^4 = 16
```

With only bit 4 set, the binary value is:

```text
00010000
```

Conversions:

```text
00010000 binary = 16 decimal = 0x10 hexadecimal
```

The complete bit weighting is:

| Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

## Why use bitmasks?

Bitmasks represent multiple settings or flags in one compact integer.

- **Efficiency:** Multiple settings share one stored value.
- **Flexibility:** Individual bits can be modified with bitwise operations.
- **Compactness:** Each setting does not require a separate variable or registry value.

The four primary bitwise operations are:

| Operation | Symbol | Purpose |
|---|---|---|
| AND | `&` | Tests or extracts selected bits |
| OR | `\|` | Sets selected bits |
| XOR | `^` | Toggles selected bits |
| NOT | `~` | Inverts all bits |

