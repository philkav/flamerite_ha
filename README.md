# Flamerite Home Assistant integration

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Unofficial HomeAssistant integration for controlling [Flamerite](https://flameritefires.com) fireplaces.

## ARCTECH community fork

Based on [Achilleas Anagnostopoulos’s integration](https://github.com/achilleasa/flamerite_ha)
and [Bluetooth library](https://github.com/achilleasa/flamerite_bt), both MIT licensed.
Philkav added ARCTECH discovery and controls. This independent beta bundles the
[Bluetooth source](custom_components/flamerite/_bt/SOURCE.md) inside the integration.
Home Assistant provides the Bluetooth dependencies. No Core patch is required by this build.

## Supported devices

NITRAFlame and ARCTECH. Features depend on the fireplace profile.

## Supported features

The following features are supported:

- Turn on/off.
- Select color for flame / fuel.
- Adjust brighness for flame / fuel.
- Adjust thermostat.
- Adjust heat mode (off, on) and fan mode (off, low, high).

**NOTE**: Turning on either the heat or the fan while the fireplace is _off_ will turn it _on_.

Programmable timers are **not** yet supported.

![Example device](docs/device_view.jpg)

## Installation

### Marketplace on Home Assistant 2026.11 and later

Once a release containing this build is published, open Settings → Marketplace →
Add from link and enter `https://github.com/philkav/flamerite_ha`.
Choose the integration and check the version before installing. Restart Home Assistant.

This fork shares the original `flamerite` domain. Back up your configuration and
the existing component first. Only one repository should manage this directory.
Keep existing device entries and verify them after restarting. Avoid running any
old Core patch scripts with this build.

### Manual Installation

1. Using the tool of choice open the directory (folder) for your HA configuration (where you find `configuration.yaml`).
2. If you do not have a `custom_components` directory (folder) there, you need to create it.
3. In the `custom_components` directory (folder) create a new folder called `flamerite`.
4. Download _all_ the files from the `custom_components/flamerite/` directory (folder) in this repository.
5. Place the files you downloaded in the new directory (folder) you created.
6. Restart Home Assistant.
7. In the HA UI, click Settings in the left nav bar, then click "Devices & Services". By default you should be viewing the Integrations tab. Click "+ Add Integration" button at bottom right and then search for `flamerite`.

## Adding supported devices to Home Assistant

Once the integration is installed, Home Assistant should be able to automatically detect compatible devices based on
bluetooth advertisment data and prompt you to configure them.

The last step of the configuration flow requires manual pairing of the fireplace to the Home Assistant bluetooth device
that detected it. To complete the pairing process, you need to press the physical link button at the device control panel.

**NOTE**: the integration maintains a persistent bluetooth connection to each fireplace device. While connected, you will not
be able to control the device via the eControl application. Control via the RF remote works as expected and any changes made
via the RF remote will be reflected within Home Assistant.
