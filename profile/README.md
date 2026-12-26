<p align="center"><img src="https://raw.githubusercontent.com/courier-protocol/.github/main/profile/banner.png" alt="Courier" width="100%"></p>

Courier is an open protocol for devices that have Bluetooth but no internet
connection. Any computer or phone near the device can carry its messages to a
server. The messages have encryption from the device to the server, and the
gateway that carries them cannot read them.

| Repository | Function |
|------------|----------|
| [courier](https://github.com/courier-protocol/courier) | Protocol specification, server and gateway in Rust |
| [courier-zephyr](https://github.com/courier-protocol/courier-zephyr) | Library for devices with the Zephyr RTOS |
| [courier-mobile](https://github.com/courier-protocol/courier-mobile) | Gateway library for phone apps |
| [courier-inspector](https://github.com/courier-protocol/courier-inspector) | Records and shows Courier traffic |

**Start here:** read the
[introduction](https://github.com/courier-protocol/courier/blob/main/docs/introduction.md), then do the
[first run](https://github.com/courier-protocol/courier/blob/main/docs/first-run.md). You do not need hardware.

Courier is alpha software. No independent expert examined its cryptography.
