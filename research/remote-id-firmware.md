# Open-source Remote ID firmware

Open firmware and libraries an ESP32-C3 Remote ID module can build on. Repository
facts as published by each project; none of it is evidence about OpenRemoteID.

### ArduRemoteID (ArduPilot)

|  |  |
| --- | --- |
| Repository | <https://github.com/ArduPilot/ArduRemoteID> |
| License | GPLv2+ |
| Supported Chips | ESP32-S3, ESP32-C3 |
| Protocols | BT4 Legacy Advertising, BT5 Long Range, WiFi Beacon, WiFi NaN |
| FC Communication | MAVLink (serial) + DroneCAN |
| Supported Boards | ESP32-S3 dev board, ESP32-C3 dev board, Holybro Remote ID Module, BlueMark DB110/DB200/DB201/DB202mav/DB210pro |
| Standards | ASTM F3586-22 (FAA MOC), EU compatible |
| Notes | The primary open source RID transmitter firmware. Pre-built binaries available. OTA update support. This is what the Holybro module runs. |

### OpenDroneID Core C Library

|  |  |
| --- | --- |
| Repository | <https://github.com/opendroneid/opendroneid-core-c> |
| License | Apache 2.0 (library itself) |
| Purpose | Core encoding/decoding library for ODID messages |
| Protocols | BT4, BT5, WiFi Beacon, WiFi NaN |
| Standards | ASTM F3411-19, ASTM F3411-22a, ASD-STAN prEN 4709-002 |
| Supported HW | ESP32/S3/C3, nRF52840, TI CC2640, Linux, Raspberry Pi |
| Notes | Foundation library used by ArduRemoteID and many other projects. Not standalone firmware: it's a library. |

### sxjack/uav_electronic_ids

|  |  |
| --- | --- |
| Repository | <https://github.com/sxjack/uav_electronic_ids> |
| License | Open source |
| Purpose | Arduino library for UAV electronic IDs |
| Supported HW | ESP32, ESP8266 |
| Protocols | BT4 Legacy Advertising, WiFi NaN, WiFi Beacon (simultaneous) |
| Notes | Early community implementation. Foundation for ArduRemoteID and other projects. |

### sxjack/remote_id_bt5

|  |  |
| --- | --- |
| Repository | <https://github.com/sxjack/remote_id_bt5> |
| License | Open source |
| Purpose | BT4 & BT5 Remote ID for nRF52 processors |
| Supported HW | nRF52840 |
| Protocols | BT4, BT5 |
| Standards | ASTM F3411, EN 4709-002 |

### PeterJBurke/esp32-c3-remote-id

|  |  |
| --- | --- |
| Repository | <https://github.com/PeterJBurke/esp32-c3-remote-id> |
| License | Open source |
| Purpose | ESP32-C3 RID implementation with monitoring tools |
| Supported HW | ESP32-C3 Mini 1 dev board |
| Standards | ASTM F3411-19 |
| Notes | Fork of uav_electronic_ids with ESP32-C3 specific features and Python analysis scripts. |
