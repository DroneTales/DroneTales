# Welcome to the Drone Tales repository

## What is this about?

Here you will find:

- My **free** apps.
- My **free** firmware and device schematics for Apple Home.
- Projects for my [YouTube](https://www.youtube.com/@drone_tales) channel.

## Repositories

### Audio Intercom for Apple Home

A playback endpoint for a two-way audio intercom in Apple Home, built on an ESP32-C3 and a MAX98357A I2S amplifier. It receives the return audio stream (your voice from the iPhone) from Homebridge over UDP and plays it through the amplifier and a small speaker. Wi-Fi credentials are entered from a serial CLI and stored in NVS, and the device is addressed from homebridge-camera-ui with the returnAudioTarget option. [Repository](https://github.com/DroneTales/Intercom)

### Greenhouse Controller for Apple Home

A battery-powered greenhouse controller based on a LilyGO T-A7608E-H (ESP32 with an A7608 GSM modem). It wakes from deep sleep every 15 minutes, reads up to ten DS18B20 temperature sensors, and publishes the temperatures and the battery level over MQTT, so Homebridge exposes them as native Apple Home sensors. The project also includes a Python temperature logger and a web dashboard with historical charts. [Repository](https://github.com/DroneTales/GreenHouse)

### Home Network Inventory

A self-hosted web application that keeps a living inventory of a home network: devices, network interfaces, IP addresses, Wi-Fi networks, physical ports, credentials, services, and the connections between them. It supports several homes with per-user access, draws an interactive topology graph of the whole network, and exports the inventory to Excel or CSV. Runs on a Raspberry Pi with FastAPI and SQLite — no external database, no Node.js, no build step — and the interface is available in English and Russian. [Repository](https://github.com/DroneTales/HomeNetworkInventory)

### DHCP Manager

A self-hosted web interface for managing an ISC DHCP server configuration on a Raspberry Pi or Linux host: subnets, dynamic ranges and pools, host reservations, global options, and lease times. Every change is validated, previewed as a diff, checked with `dhcpd -t`, and applied with a backup, service health check, and automatic rollback. The native `dhcpd.conf` remains the source of truth; SQLite stores only users, permissions, and sessions. The responsive interface is available in English and Russian, with light, dark, and system themes. [Repository](https://github.com/DroneTales/DhcpManager)

### Simple Doorbell for Apple Home

A DIY Apple Home doorbell built on an ESP32-C3 Super Mini and the electronics of an inexpensive 433 MHz wireless doorbell. It reads the receiver's ring pulse and reports it to Apple Home natively via HomeSpan, so the iPhone gets a doorbell notification and a HomePod can play the doorbell sound; the original chime keeps working and can be muted from the Home app. There is no camera and no Homebridge, and the repository includes the firmware, wiring steps and HomeKit setup guide. [Repository](https://github.com/DroneTales/SimpleDoorbell)

### Video Doorbell for Apple Home

A DIY video doorbell built on an ESP32-C3 Super Mini and the electronics of an inexpensive wireless doorbell. It rings locally, publishes an MQTT event that Homebridge turns into a native Apple Home doorbell notification, and shows video from any IP camera. Broker settings are entered from the HomeSpan CLI and stored in flash — no firmware editing required. [Repository](https://github.com/DroneTales/VideoDoorbell)

### Smart Relay for Apple Home

A DIY smart relay that sits in the 220 V line and appears in Apple Home as a lamp, built on an ESP32-C3 Super Mini and HomeSpan. There is no handle and no switch on the case — the load is switched from the Home app, Siri and automations only, and the relay state is not stored, so after a power cut everything comes back off. Firmware updates run over Wi-Fi with rollback, and the repository includes the firmware, the Fritzing schematic and the board layout. [Repository](https://github.com/DroneTales/SmartRelay)

### Smart RF Switch for Apple Home

A DIY Apple Home switch built on an ESP32-C3 Super Mini and an inexpensive 433 MHz wireless switch and relay set. The existing battery-powered wall button keeps working, and the relay at the lamp is switched from either that button or Apple Home through HomeSpan — no neutral wire at the switch, no gateway and no cloud. The ESP32 keeps the only state, so the two controls do not fight; two optocouplers isolate it from the mains side, and firmware updates run over Wi-Fi. The repository includes the firmware, Fritzing schematic, wiring diagram and 3D-printed case models. [Repository](https://github.com/DroneTales/SmartRfSwitch)

### Spektrum Telemetry Log File Viewer

This program was written at the request of an RC helicopter pilot. You can find this **completely free** program on the [website](https://www.tlmviewer.com)

## Hire me on Contra

[Contra profile](https://contra.com/btframework?referralExperimentNid=DEFAULT_REFERRAL_PROGRAM&referrerUsername=btframework)

## My social media

- [YouTube](https://www.youtube.com/@drone_tales)
- [Instagram](https://instagram.com/drone_tales/)
- [TikTok](http://tiktok.com/@drone_tales)
- [Telegram](https://t.me/drone_tales)
- [Facebook](https://www.facebook.com/mike.petrichenko)
