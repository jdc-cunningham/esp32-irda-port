# Claude Research: Plan

Goal: Tecra 500CDT ⇄ (IR) ⇄ ESP32 ⇄ (WiFi) ⇄ internet. The laptop should see the IR link as a serial port and run PPP/SLIP over it. The ESP32 does the IrDA encoding and bridges to WiFi.

## 1. Enable IrDA in BIOS

- Power off. Hold `Esc` while powering on, then press `F1` to get into setup. (TSETUP / Hardware Setup in Win95 has the same options.)
- Find the IR / infrared port setting and **enable** it.
- Pick the port: **COM2, I/O 2F8h, IRQ 3**
  - Leave COM1 (3F8h / IRQ 4) for the physical DB9 serial port, so it can still be used for debugging.
  - On Toshibas the serial port and the IR port can fight over the same COM resource. Make sure they're on different ones.
- If there's a mode/speed option, choose **SIR / IrDA 1.0 (115.2 kbps)**, not FIR (4 Mbps).
  - In SIR mode the port behaves like a plain 16550 UART, which Linux supports without any special driver.
  - FIR needs a chip-specific driver, and the ESP32 can't do FIR anyway.
- Check in Win95 first (Control Panel → Infrared → Status) that the port shows up, before wiping the drive.

## 2. Tiny Core Linux side

- Install Tiny Core on the drive (needs the IDE adapter, see parts).
  - Pentium (P5) with 64 MB RAM is fine for Core/TinyCore, but check that the release you pick still boots on a non-i686 CPU (no CMOV). Newer builds may not.
- Check the IR UART is detected:
  ```
  dmesg | grep tty        # expect ttyS1 at 0x2f8 (irq = 3) is a 16550A
  setserial -g /dev/ttyS1
  ```
- Bring up a link over it once the ESP32 side is ready:
  ```
  stty -F /dev/ttyS1 115200 raw
  pppd /dev/ttyS1 115200 noauth local nocrtscts defaultroute 10.0.0.2:10.0.0.1
  ```

### ⚠️ Caveat: the Linux IrDA stack is gone

- The kernel's IrDA subsystem (`irda.ko`, `irattach`, `irnet`, IrCOMM, the FIR drivers) was **removed in kernel 4.17 (2018)**. Current Tiny Core kernels don't have it.
- Two options:
  1. **Raw serial (recommended):** skip the IrDA protocol stack (IrLAP/IrLMP/IrCOMM) entirely. With the port in SIR mode, `/dev/ttyS1` is just a UART whose bits go out as IR pulses. The ESP32 UART also has a hardware IrDA (SIR) mode, so both ends just exchange raw bytes, and PPP/SLIP runs on top. Simple, and works on any kernel. It won't talk to a phone/Palm, but it doesn't need to.
  2. **Old Tiny Core (kernel ≤ 4.16)** with the irda modules + `irda-utils`, if I want "real" IrDA discovery/IrCOMM. Old kernel, unmaintained extensions, and I'd have to implement IrLAP on the ESP32. Only worth it for learning the protocol.
- Either way it tops out at 115.2 kbps, which is dial-up speed. Fine for this.

## 3. ESP32 side

- UART in IrDA mode (ESP-IDF: `uart_set_mode(UART_NUM_1, UART_MODE_IRDA)`), 115200 8N1, TX/RX → transceiver.
- Start with an echo test, then do PPP server (lwIP PPPoS) or SLIP, with NAT to WiFi.
- IR is half-duplex and the transceiver hears its own TX echo. Plan on filtering/ignoring own echo.
- Line up the IR window on the Tecra (front/back edge) with the transceiver, roughly 5–30 cm apart.

## 4. Parts to buy

| Part | Notes | ~Cost |
|---|---|---|
| ESP32 dev board | Any ESP32-WROOM DevKit (micro-USB/USB-C). Avoid ESP32-C3/S2 unless I check their UART supports IrDA mode. | $6–10 |
| IrDA transceiver module (eBay) | SIR-capable, e.g. Vishay TFDU4101/TFDU4300 or similar breakout. Must run on **3.3 V** (or be level-shifted). If it's a bare chip, it needs a series resistor for the IR LED + decoupling cap per its datasheet. | ~$10 |
| 44-pin 2.5" IDE adapter | **IDE→USB** to flash the Tecra's drive from another PC, or **IDE→CF/SD** to replace the old HDD outright. | $8–15 |
| CF card (if IDE→CF) | Small and cheap. 1–8 GB is plenty for Tiny Core. | $5–10 |
| Breadboard + jumper wires | Female-female if the module has pin headers. | $5 |
| Micro-USB/USB-C cable | For flashing/powering the ESP32 (probably have one). | — |

**Total: ~$35–50**, or ~$20–25 if I skip the CF route and already have wires.

## 5. Order of operations

1. Buy parts.
2. Enable IR in BIOS (COM2/2F8h/IRQ3, SIR). Confirm it in Win95.
3. ESP32 + transceiver: loopback/echo test. Point a phone camera at it to see the IR LED blink.
4. Install Tiny Core and confirm `ttyS1` at 0x2f8.
5. Send raw bytes Tecra ⇄ ESP32 (`echo hi > /dev/ttyS1`, `cat /dev/ttyS1`).
6. PPP/SLIP over the link → ping the ESP32 → NAT to WiFi → internet.
