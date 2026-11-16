<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/magikh0e/puffco-lorax-decode/mark.svg" width="88" alt="Peak Pro Control mark">
</p>

# Puffco LORAX, documented

This wiki is the longer-form reference behind
**[puffco-lorax-decode](https://github.com/magikh0e/puffco-lorax-decode)** — my
decoder and live client for the **LORAX** BLE protocol that newer Puffco firmware
(New Proxy / Peak Pro) speaks. The README is the quick tour; these pages hold the
detail I didn't want to bury it in.

The protocol documented here also drives a live browser app —
**[Peak Pro Control](https://puffco.magikh0e.com/)**
([repo](https://github.com/magikh0e/puffco-peak-control)) — a Web Bluetooth
controller for a Peak Pro you own, with a `?demo` mode that needs no device.

I worked this out from a device I own and my own captures so my own software can
talk to it — the interoperability case, walked through end to end in the write-up:
**[Reverse-Engineering a Bluetooth LE Protocol from Android](https://magikh0e.pl/pubHardwareHacking/reversing-bluetooth-le-android.html)**.

## Pages

- **[[Protocol Reference]]** — frame format, GATT UUIDs, the full opcode set, the
  auth handshake, and the Peak-Pro-vs-Proxy value encoding.
- **[[Path Map]]** — the `/p` and `/u` path tree with types and descriptions, the
  part that would swamp the README.
- **[[Driving the Device]]** — the control sequences (start/stop a cycle, temp and
  time overrides, LEDs) and what's live-verified vs. still read out of the app.
- **[[Capturing a Log]]** — pulling a btsnoop capture off Android and running the
  decoder and the live client.

## Found something?

A new path, a decoded event, a correction —
**[Discussions](https://github.com/magikh0e/puffco-lorax-decode/discussions)** is
the place; there's a form for findings. Everything here is exploratory, done on my
own devices, and not affiliated with or endorsed by Puffco. None of it is legal
advice.

If any of this saved you a weekend of staring at hex, you can
[buy me a beer](https://buymeacoffee.com/magikh0e). Mahaloz.
