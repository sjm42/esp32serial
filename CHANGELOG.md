# Changelog

Notable changes to `esp32serial`, newest first. The layout follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Versions up to 1.4.1 were reconstructed from the git log and the changes
themselves. The repository has no release tags, so each version is dated by the
commit that set it in `Cargo.toml`, and commits made after a version bump are
listed under the next version. The original commit messages are quoted under each
version, except for the routine `cargo update` commits (over 700 of them), which
only touch `Cargo.lock`.

**Upgrading:** the format of the saved settings changed in 1.0.0, 1.0.1, 1.1.0,
1.2.0 and 1.3.0. A device that is updated across any of these cannot read its old
settings and starts with the defaults, including the WiFi network set at build
time. Write the settings down first. The format has not changed since 1.3.0.

## [Unreleased]

### Added

- This changelog.

### Changed

- `libc` is no longer held at 0.2.191, as `esp-idf-sys` 0.39.1 builds with the
  current version.

## [1.4.1] - 2027-01-01

### Changed

- Updated dependencies, including the ESP-IDF Rust crates (`esp-idf-svc` 0.54.3).

Commits: "Bump version to 1.4.1" (4bfa5ee)

## [1.4.0] - 2026-12-31

### Changed

- Updated ESP-IDF from 5.5.4 to 6.1.1. The partition table and the saved settings
  stay the same.
- Both boards are built with Espressif's `esp` Rust toolchain. The ESP32-C3 used
  `nightly` before.

Commits: "Update to ESP-IDF 6.1.1, version 1.4.0" (bd476dc)

## [1.3.3] - 2026-12-31

### Changed

- The build no longer runs `git` for values that the firmware never used.

Commits: "remove build-data, version 1.3.3" (a1b8d3d)

## [1.3.2] - 2026-06-12

### Changed

- Updated ESP-IDF from 5.4.3 to 5.5.4, and adapted the code to the Rust crates
  that 1.3.1 had updated.
- Updated `askama` to 0.16.
- README: all settings and endpoints, the development checks, and how to update
  dependencies.

Commits: "Update esp-idf and other deps" (5627885), "Docs & deps update" (0a9262e)

## [1.3.1] - 2026-03-28

### Changed

- Updated the ESP-IDF Rust crates (`esp-idf-svc` 0.52).

Commits: "cargo update" (eb15251)

## [1.3.0] - 2026-02-22

### Added

- Support for the ESP-WROOM-32 board, with its own pins: serial TX on GPIO17 and RX
  on GPIO16, LED on GPIO2 and reset button on GPIO0. Select it with the Cargo
  feature `esp-wroom-32`.
- A new look for the web page, which also suits phones.
- `flash_wroom32` and `make_ota_image_wroom32`, and prebuilt images for both boards.

### Changed

- The Cargo feature for the ESP32-C3 is `esp32-c3`. The old names `esp32c3` and
  `esp32s` still work.
- Renamed `flash` to `flash_c3` and `makeimage` to `make_ota_image_c3`, which now
  writes `firmware-c3.bin`.
- The saved settings have a new format. Settings of older versions are lost.

### Removed

- The setting for the port of the web page, and `API_PORT` at build time. The port
  is always 80.

Commits: "Refactoring" (b7ef1e0)

## [1.2.2] - 2026-02-16

### Changed

- Updated ESP-IDF from 5.4.2 to 5.4.3.
- README: features, pins, building, settings, REST API and architecture. It was a
  single line before.

Commits: "Tiny cleanup" (6738122), "Update readme & stuff" (f997ec9)

## [1.2.1] - 2025-10-28

Internal changes only.

Commits: "Some refactoring" (4fc2ec3)

## [1.2.0] - 2025-10-26

### Added

- A setting that stops TCP clients from writing to the serial port. What they send
  is then thrown away. Writing is allowed by default, as before.

### Changed

- The saved settings have a new format. Settings of older versions are lost.
- `POST /conf` requires the new field `serial_write_enabled`.

Commits: "Make serial writing configurable" (320c594)

## [1.1.1] - 2025-10-26

### Fixed

- The web page no longer calls a script function that does not exist.

Commits: "Refactoring" (7ed36e6)

## [1.1.0] - 2025-10-26

### Added

- A setting for the TCP port of the serial connection. It was always 23, which is
  still the default.

### Changed

- The web page hides the WiFi password while it is typed.
- The saved settings have a new format. Settings of older versions are lost.
- `POST /conf` requires the new field `serial_tcp_port`.

Commits: "tweaks" (5ba5541)

## [1.0.1] - 2025-10-25

### Added

- Firmware updates over the network. Give the URL of an image on the web page or
  with `POST /fw`. `makeimage` builds the image.
- WPA2-Enterprise networks, with a user name and a password.
- Open WiFi networks, by leaving the password empty.
- The web page and the log show the active firmware slot, and the log also the
  firmware version.

### Changed

- The flash has a new partition table with two firmware slots. Upgrading from an
  older version needs a flash over USB.
- The saved settings have a new format. Settings of older versions are lost.
- `POST /conf` requires the new fields `wifi_wpa2ent` and `wifi_username`.
- Updated ESP-IDF from 5.3.1 to 5.4.2.

Commits: "Refactoring" (a5eece7)

## [1.0.0] - 2024-10-22

### Added

- A web page for the settings. The page was empty before, and settings could be
  changed only through `/conf`.
- Factory reset with the button on GPIO9, by holding it for about five seconds.
- The device pings its gateway every five minutes, and restarts if there is no
  answer.
- Settings for two DNS servers, used with a fixed IP address.
- `/conf` answers CORS preflight requests.

### Changed

- The saved settings have a new format. Settings of older versions are lost.
- Updated ESP-IDF from 5.1.2 to 5.3.1.

### Removed

- The automatic return to default settings after repeated failures to connect to
  WiFi. The device keeps its settings and tries again. Use the button instead.
- The Cargo feature `reset_settings`.

Commits: "tunk" (2f13e53), "Heavy refactoring + v1.0.0" (4ba2da6)

## [0.1.3] - 2024-02-14

### Fixed

- The device restarts also when the TCP server for the serial port fails. Before,
  it kept running without one.

Commits: "Tweaks" (d83e20c)

## [0.1.2] - 2024-02-10

### Added

- The LED on GPIO8 changes state whenever serial data is received or sent.

Commits: "Add led blink" (e6cabc0)

## [0.1.1] - 2024-02-10

### Fixed

- The device restarts three seconds after its main loop ends, instead of leaving the
  main program.

Commits: "No return from main()" (3bd7384)

## [0.1.0] - 2024-02-09

First working version, for the ESP32-C3 and ESP-IDF 5.1.2.

### Added

- Serial port over TCP: clients that connect to port 23 all receive what arrives on
  UART1 (TX on GPIO0, RX on GPIO1, 9600 bps by default), and can send to it.
- WiFi with DHCP or a fixed IP address. The default network comes from `WIFI_SSID`
  and `WIFI_PASS` at build time.
- Settings saved in flash, and read and changed as JSON at `/conf`. `/reset_conf`
  restores the defaults.

Commits: "Initial commit" (c666508), "It works." (9d3b5c2)

[Unreleased]: https://github.com/sjm42/esp32serial/compare/4bfa5ee...master
[1.4.1]: https://github.com/sjm42/esp32serial/compare/bd476dc...4bfa5ee
[1.4.0]: https://github.com/sjm42/esp32serial/compare/a1b8d3d...bd476dc
[1.3.3]: https://github.com/sjm42/esp32serial/compare/0a9262e...a1b8d3d
[1.3.2]: https://github.com/sjm42/esp32serial/compare/eb15251...0a9262e
[1.3.1]: https://github.com/sjm42/esp32serial/compare/b7ef1e0...eb15251
[1.3.0]: https://github.com/sjm42/esp32serial/compare/f997ec9...b7ef1e0
[1.2.2]: https://github.com/sjm42/esp32serial/compare/4fc2ec3...f997ec9
[1.2.1]: https://github.com/sjm42/esp32serial/compare/320c594...4fc2ec3
[1.2.0]: https://github.com/sjm42/esp32serial/compare/7ed36e6...320c594
[1.1.1]: https://github.com/sjm42/esp32serial/compare/5ba5541...7ed36e6
[1.1.0]: https://github.com/sjm42/esp32serial/compare/a5eece7...5ba5541
[1.0.1]: https://github.com/sjm42/esp32serial/compare/4ba2da6...a5eece7
[1.0.0]: https://github.com/sjm42/esp32serial/compare/d83e20c...4ba2da6
[0.1.3]: https://github.com/sjm42/esp32serial/compare/e6cabc0...d83e20c
[0.1.2]: https://github.com/sjm42/esp32serial/compare/3bd7384...e6cabc0
[0.1.1]: https://github.com/sjm42/esp32serial/compare/9d3b5c2...3bd7384
[0.1.0]: https://github.com/sjm42/esp32serial/commits/9d3b5c2
