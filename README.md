# PN532 MIFARE Reader/Writer over Serial

A Python script that communicates with a **PN532 NFC/RFID module** over a serial (UART) connection to detect **MIFARE Classic** cards, authenticate a memory block, read its contents, and write a live timestamp back to the card — in a fast, continuous scanning loop.

## Overview

This project implements the low-level **PN532 command frame protocol** from scratch (no external NFC library), covering:

- Frame construction with automatic length and checksum (DCS) calculation
- Reader wake-up and configuration (`SAMConfiguration`)
- Passive target detection (`InListPassiveTarget`)
- MIFARE authentication using default Key A (`FF FF FF FF FF FF`)
- Block read (`InDataExchange` — Read)
- Block write (`InDataExchange` — Write)
- A responsive scan loop with a cooldown/buffer-reset mechanism to avoid re-triggering on a card left on the reader

## Background

### PN532
The **PN532** is a highly integrated transceiver for contactless communication at 13.56 MHz, commonly used in access control, point-of-sale, and DIY electronics. It supports ISO/IEC 14443 Type A/B, FeliCa, and standard NFC tags, and can operate as a Reader/Writer, in Peer-to-Peer mode, or as a Card Emulator. It interfaces with a host over I2C, SPI, or UART — this project uses **UART (Serial)**.

### MIFARE
**MIFARE** is NXP's widely used family of contactless smart card technologies, forming the basis of many transit and access-control systems. MIFARE Classic (e.g. 1K) cards operate at 13.56 MHz under ISO/IEC 14443 Type A, and organize memory into **sectors and blocks** (16 bytes per block). Access to a block requires authentication with **Key A** or **Key B** using the card's proprietary Crypto-1 cipher; this script uses the common factory-default Key A.

## How it works

1. **`genFrame(PD)`** — wraps a payload (`PD`) in the PN532 frame format: preamble, length (`LEN`), length checksum (`LCS`), direction byte (`0xD4`), the payload itself, a data checksum (`DCS`), and a postamble.
2. **`read_from_reader(ser, delay)`** — waits briefly, then reads whatever bytes have accumulated in the serial buffer.
3. **`main()`**:
   - Opens the serial port and wakes up the PN532.
   - Sends a `SAMConfiguration` frame to set up normal operating mode.
   - Loops continuously, sending `InListPassiveTarget` to poll for a card every ~20 ms so detection feels instant.
   - On detecting a card, extracts its **UID**, authenticates Block 1 with Key A, reads the existing 16 bytes (shown as hex and ASCII), then writes the current time (`HH:MM:SS`, padded to 16 bytes) back to the same block.
   - Pauses 1.5 seconds and clears the input buffer afterward, so a card left resting on the reader doesn't cause repeated re-reads/re-writes.
   - Exits cleanly on `Ctrl+C`, closing the serial port.

## Requirements

- Python 3
- [`pyserial`](https://pypi.org/project/pyserial/)
- A PN532 module connected via a USB-to-serial/UART interface
- A MIFARE Classic card/tag using the default factory Key A

```bash
pip install pyserial
```

## Usage

1. Connect the PN532 module to your PC and note its serial port (e.g. `COM3` on Windows, `/dev/ttyUSB0` on Linux).
2. Update the port in the script if needed:
   ```python
   ser = serial.Serial("COM3", 115200, 8, 'N', 1)
   ```
3. Run the script:
   ```bash
   python Exam.py
   ```
4. Place a MIFARE card on the reader. The terminal will print the detected UID, the current Block 1 contents (hex/ASCII), and confirm the new timestamp written to the card.
5. Press `Ctrl+C` to stop.

## Example Output

```
[+] Waiting for a card... (Press Ctrl+C to stop the program)
------------------------------------------------
-> *** CARD DETECTED | UID: 4A:3F:2C:11 ***
-> [READ] Hex   : 54 49 4D 45 20 31 32 3A 33 30 3A 30 30 20 20 20
-> [READ] ASCII : TIME 12:30:00
-> [WRITE] Success! Wrote: 'TIME 12:31:15    '
------------------------------------------------
```

## Notes & Limitations

- Uses the default factory Key A (`FF FF FF FF FF FF`) — this will not work on cards with custom-configured keys.
- Targets **Block 1** specifically; adapt the block address in the `tx`/`tx_read`/`tx_write` commands to target other blocks/sectors.
- Written for MIFARE Classic (16-byte blocks); other MIFARE variants (Ultralight, DESFire) use different memory layouts and are not supported as-is.
- The 1.5-second cooldown and buffer reset are a practical mitigation for a card sitting on the reader, not a substitute for proper anticollision handling.

## License

Add a license of your choice (e.g. MIT) if you intend to share this publicly.
