# Eclipse Mosquitto for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Eclipse Mosquitto](https://github.com/eclipse-mosquitto/mosquitto) —
an open-source MQTT message broker — for TerraMaster NAS devices
running TOS 7.0+.

Single container, no external database. Packaged from the
official Eclipse Mosquitto Alpine container image,
`eclipse-mosquitto:2.1.4-alpine`. Persistent data (retained
messages) lives in the TOS data folder. Only the MQTT port is
published, on port 18149; there is no web interface.

## License

Eclipse Mosquitto is dual-licensed under **EPL-2.0 OR
BSD-3-Clause**; see `upstream-LICENSE.txt`. There is no
commercial carve-out in the shipped image.

## First run

Anonymous access is allowed and the MQTT protocol is
unencrypted: anyone who can reach the port can read and publish
all messages. Use it only on a trusted LAN and never expose it
to the internet. Back up the data folder with the rest of your
NAS data: it holds the persistence database.
