# btpt

**btpt** is a command-line utility for applying hexadecimal byte-level patches to binary files.

Patches can be provided directly via command line or loaded from a patch script file.

---

## Usage

```text
btpt.exe <options>
```

---

## Options

| Option               | Description                 |
| -------------------- | --------------------------- |
| `-i <file>`          | Path to the file to patch   |
| `-f <file>`          | Path to a patch script file |
| `-p <offset::value>` | Single patch command        |
| `-h`, `--help`       | Display help information    |

---

## Patch Format

All values are **hexadecimal only**.

A patch consists of an offset and a byte sequence separated by `::`:

```text
<offset>::<hex_bytes>
```

### Rules

* All numbers must be in **hexadecimal format**
* Offset must be written as hex (e.g. `0x1000`)
* Value is a continuous hex byte sequence
* Maximum patch length: **128 bytes**

### Example

```text
0x3FF::0x40
0x1000::0xA1B2C3
```

---

## Patch Script File Format

A patch script file contains one patch per line.

### Example

```text
0x1000::0x80
0x2000::0x90
0x3000::0xA0B0C0E0F0
```

### Rules

* One patch per line
* Only hexadecimal values are supported
* No comments
* No strings, masks, or expressions
* Maximum patch size per entry: **128 bytes**

---

## Examples

Apply a single patch:

```cmd
btpt.exe -i patch_me.bin -p 0x3FF::0x40
```

Apply patches from a file:

```cmd
btpt.exe -i patch_me.bin -f patches.txt
```

---

## Support the Project

[![Support on Patreon](https://c5.patreon.com/external/logo/become_a_patron_button.png)](https://www.patreon.com/Shegorat)

If you find this project useful, consider supporting development on Patreon.
