<p align="center">
  <img src="assets/sparky-readme-banner.png" alt="Sparky, the Go gopher, operating a vintage field radio" width="100%">
</p>

[![Go CI](https://github.com/oorrwullie/sparky/actions/workflows/go.yml/badge.svg?branch=main)](https://github.com/oorrwullie/sparky/actions/workflows/go.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

# Sparky

Sparky is a general-purpose radio data gateway written in Go. It currently connects amateur radio stations to the APRS Internet Service and forwards ADS-B aircraft reports to map.flights.

**Simple. Powerful. Fast.**

New to radio? You can start by listening without an amateur radio license. The [radio learning guides](docs/learn/README.md) walk you through setting up a receiver and decoding your first packets.

Sparky began as an RTL-SDR APRS iGate, inspired by [Ionosphere](https://github.com/cceremuga/ionosphere).

APRS (Automatic Packet Reporting System) lets stations exchange positions, messages, and telemetry over the air. When a handheld sends a position beacon, a station running Sparky can hear it with an RTL-SDR or a radio connected to a sound card. Sparky can also take decoded packets from OpenWebRX+ over MQTT. As an **iGate**, it forwards eligible packets to the APRS Internet Service (APRS-IS), where services such as aprs.fi can pick them up. A receiver alone is enough to run this kind of station.

With a sound-card output and a transmitting radio, Sparky can also serve as a **digipeater**. If the handheld’s packet path requests a repeat, Sparky can retransmit it so stations beyond the handheld’s range have a chance to hear it. The station can also send its own scheduled beacons and deliver eligible APRS-IS messages to stations it recently heard on the air.

Sparky can run an **ADS-B aircraft feed** alongside APRS. OpenWebRX+ decodes the aircraft broadcasts and publishes reports over MQTT. Sparky forwards those reports to map.flights and logs how many it received and sent.

## Why Sparky?

<img src="assets/sparky-gopher-mascot.png" alt="Sparky, the Go gopher wearing a radio headset" width="185" align="right">

The name is a nod to **Sparky**, the radio operator Radar frequently talks to in *M\*A\*S\*H*. He's the voice at the other end of the radio, helping messages get where they need to go. That's a fitting namesake for software that listens to radio traffic and routes it between the airwaves and connected services.

## Current capabilities

<p align="center">
  <img src="assets/sparky-radio-command-center.png" alt="Sparky operating a radio command center with APRS and ADS-B displays" width="850">
</p>

### APRS
- Receive APRS through an RTL-SDR with `rtl_fm` and `multimon-ng`, or from a sound-card audio input.
- Receive decoded APRS reports from OpenWebRX+ over MQTT (instead of the local receive decoder).
- Parse and deduplicate APRS packets, gate RF traffic to APRS-IS, and optionally gate eligible APRS-IS messages back to RF.
- Digipeat using configurable path and alias rules; transmit AFSK1200 through sound-card audio.
- Schedule RF and APRS-IS beacons, with optional aprs.fi verification and watchdog checks.

### ADS-B and MQTT
- Accept OpenWebRX+ MQTT reports using an external broker or an optional loopback-only embedded broker.
- Forward OpenWebRX+ ADS-B reports to map.flights over MQTT, with forwarding diagnostics.

**Scope:** ADS-B forwarding relies on OpenWebRX+ to decode aircraft reports; Sparky does not currently decode raw ADS-B samples itself. The embedded MQTT broker is provided for the local OpenWebRX+ integration, not as a general-purpose public broker. RF transmission currently uses a sound-card audio output and an external radio; native RF transmitter-module control is not yet implemented.

### Administration and observability
- Separate authenticated web configuration UI, with safe editing and optional fixed-target service restart.
- Optional process health, readiness and Prometheus metrics, plus a read-only runtime snapshot in the UI. These are not proof of RF reception or remote delivery.

## Getting started

### Dependencies

All builds require [Go 1.22.4 or later](go.mod), Make, a C compiler, `pkg-config`, and the PortAudio development headers, including MQTT-only installations. On Debian or Ubuntu, install the native build tools with:

```sh
sudo apt install build-essential pkg-config portaudio19-dev
```

Install the runtime tools for your station’s receive and transmit paths.

| Receive or transmit path | Runtime requirements |
|---|---|
| RTL-SDR receive | RTL-SDR dongle, `rtl_fm`, and `multimon-ng` |
| Sound-card receive | Radio audio input and `multimon-ng` |
| OpenWebRX+ receive | OpenWebRX+ publishing decoded reports over MQTT |
| Sound-card transmit | Radio audio interface and PortAudio playback, or `aplay` from `alsa-utils` when `transmitter.use-aplay` is enabled |

## Operator quick start

The [operator guide](docs/operator-quickstart.md) covers running the gateway, editing settings through the authenticated local web UI, applying changes, and checking live gateway status.

### Build and run

For a new station, clone the repository, build the gateway (`bin/sparky`) and configuration UI (`bin/sparky-config`), and create a private receive-only configuration.

```sh
git clone https://github.com/oorrwullie/sparky.git
cd sparky
make build
make init-config
```

Choose your receive input in `bin/config.yml`. Keep RF transmission, digipeating, and the iGate disabled for the first reception test.

- **RTL-SDR** — Set `sdr.enabled` to `true`, set `sdr.frequency` to your local APRS frequency, and choose the dongle with `sdr.device` if you have more than one.
- **Sound card** — Set `soundcard-capture-enabled` to `true`, tune the attached radio to your local APRS frequency, and select its audio input with `soundcard-input-name`.
- **OpenWebRX+** — Enable MQTT input and use the same broker and topic as the publisher. See [Receiving APRS from OpenWebRX+](#receiving-aprs-from-openwebrx).

Start Sparky from the directory containing its configuration.

```sh
(cd bin && ./sparky)
```

When a station transmits, look for its callsign in a `packet received: APRS:` line. If the channel is quiet and you’re licensed to transmit on the local APRS frequency, you can send a test beacon from your handheld and check for its callsign.

For the available settings and defaults, see the [configuration reference](docs/configuration.md). If you’re new to packet radio, the [first APRS receiver guide](docs/learn/first-aprs-station.md) walks through decoding a packet with an RTL-SDR.

## Receiving APRS from OpenWebRX+

To use an existing broker, configure Sparky to subscribe to the topic where OpenWebRX+ publishes APRS. This selects MQTT for reception. You can still use a sound card for transmission.

```yaml
openwebrx-mqtt:
  enabled: true
  broker: tcp://127.0.0.1:1883
  topic: openwebrx/APRS
  username: ""
  password: ""
```

To remove Mosquitto from the APRS receive path, enable Sparky's embedded broker and point OpenWebRX+ at `127.0.0.1:1884` (SSL off; it is a same-machine connection):

```yaml
openwebrx-mqtt:
  enabled: true
  topic: openwebrx/APRS
  embedded-broker:
    enabled: true
    listen-address: 127.0.0.1:1884
map-flights:
  enabled: true
  broker: ssl://mqtt.map.flights:8883
  station: N0CALL
  key: "YOUR_MAP_FLIGHTS_STATION_KEY"
  topic: openwebrx/ADSB
```

The embedded broker accepts anonymous loopback connections. Omit the `map-flights` section for an APRS-only station.

For continuous aircraft reports, enable background ADS-B decoding at 1090 MHz in OpenWebRX+. Sparky forwards reports with mode `ADSB` on the configured aircraft topic. It uses the station name and key to connect to map.flights over TLS. Disable any old bridge using the same station key to avoid competing connections.

The gateway logs a forwarding summary every minute, including reports received, completed MQTT publishes, errors, drops, and time since the last report. A completed QoS 0 publish records a local send. Check the map.flights station page to verify remote ingestion.

## APRS-IS message gating

Once you can receive packets, set `station-callsign`, configure your APRS-IS server and passcode under `igate.aprsis`, and set `igate.enabled: true`. Restart Sparky to begin forwarding eligible RF packets. To send messages in the other direction, enable the transmitter and set `igate.message-gating: true`.

Sparky gates a message to RF if it recently heard the recipient directly (one hour by default). It skips recipients already visible on APRS-IS and senders recently heard on RF. It waits two seconds for a local copy, suppresses duplicate Internet messages for one minute, and spaces RF messages at least five seconds apart. It uses APRS third-party format and `message-rf-path`, and includes a recent sender position when available.

Sparky uses `qAR` when a transmit-capable message gate uploads a packet heard directly from a recently heard local station. Other eligible uploads use `qAO`.

## Digipeating and beacons

To repeat eligible packets over the air, configure the sound-card output and enable both `transmitter.enabled` and `enable-digipeater`. Set the digipeater aliases and path rules for your area. For a home WIDE1-1 fill-in, the alternate-table digipeater symbol with an `S` overlay advertises that role (for example, `=latNSlonW#...`).

RF and APRS-IS beacons have separate schedules. Sparky uses one primary RF schedule and defaults an empty RF path to `WIDE1-1`. It ignores `additional-rf-beacons`. To suppress your own Internet beacons while forwarding other stations, set `igate.beacon.disable-is-beacon: true`. The optional aprs.fi watchdog can schedule an RF beacon when your station’s last report exceeds `watchdog-max-age`. See the [beacon settings](docs/configuration.md#igatebeacon).

## Running as a service

On Linux, run `make install-service` as the intended non-root gateway account after reviewing the binary, configuration, and device permissions. The installer refuses to replace an existing unit. New installations log to the system journal:

```sh
sudo journalctl -u sparky.service -f
```

Restart the gateway after editing its configuration. For the bundled unit, run `sudo systemctl restart sparky.service`. See the [gateway installation and migration guide](docs/gateway-systemd-security.md).

The authenticated configuration UI (`bin/sparky-config`) runs separately and defaults to loopback. To install its systemd unit, configure the password environment file and YAML permissions before running `make install-config-service`. Gateway restart from the UI requires explicit setup. The gateway also exposes optional health, readiness, and Prometheus metrics. See [UI deployment](docs/web-config-deployment.md) and [observability](docs/observability.md).

## Documentation and contributing

- [Operator documentation](docs/README.md), [hardware compatibility](docs/hardware.md), [troubleshooting](docs/troubleshooting.md), and [upgrading an existing station](docs/upgrade.md)
- [Radio learning guides](docs/learn/README.md)
- [Architecture](docs/architecture.md), [engineering decisions](docs/engineering-decisions.md), and [performance baselines](docs/performance-baseline.md)
- [Contributing](CONTRIBUTING.md), [issue tracker](https://github.com/oorrwullie/sparky/issues/new/choose), and [private security reporting](SECURITY.md)

Sparky is distributed under the [MIT License](LICENSE).
