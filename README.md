# Flamerite Fireplace – Smart eControl (Radia Flame 3D)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Which app controls your fireplace?** Check the app name or the control option on your order confirmation. Flamerite sold some fires with a choice of controls, so the fireplace name alone can be misleading.

| App and flame effect | Home Assistant integration |
| --- | --- |
| Smart eControl · Radia Flame 3D | This community beta, tested with the ARCTECH FOTH controller |
| Fire eControl · Nitra Flame | [Original Flamerite integration by Achilleas Anagnostopoulos](https://github.com/achilleasa/flamerite_ha) |

See the [Flamerite catalogue](https://gemmy.sk/download/Flamerite_Fires_katalog_2024.pdf#page=14) and [manufacturer’s app guides](https://flameritefires.com/product-documents/).

## ARCTECH community fork

Based on [Achilleas Anagnostopoulos’s integration](https://github.com/achilleasa/flamerite_ha)
and [Bluetooth library](https://github.com/achilleasa/flamerite_bt), both MIT licensed.
Philkav added ARCTECH discovery and controls. This independent beta bundles the
[Bluetooth source](custom_components/flamerite/_bt/SOURCE.md) inside the integration.
Home Assistant provides the Bluetooth dependencies. No Core patch is required by this build.

## Tested hardware and controls

| Tested fireplace | Control app | Bluetooth controller | Hardware | Firmware |
| --- | --- | --- | --- | --- |
| Flamerite OmniGlide 900 | Smart eControl | ARCTECH FOTH (letter O) | `B100201` | `V1.3.01` |

We identified this unit by its black fascia and **105 × 56 cm** outer dimensions
(width × height), matching the [2018–19 Flamerite catalogue](https://focusfireplacesyork.co.uk/wp-content/uploads/2019/06/Flamerite-2018-19-web.pdf#page=6).
Check the control app too. Other controller variants remain unverified.

- Power, low/high heat, thermostat and two brightness controls are available.
- Colour selectors may appear even though Smart eControl hides colour controls. Colour changes are unconfirmed on FOTH.
- Beta 4 sends an explicit heat-off command on powered ARCTECH fires even when no heat is reported. The displayed target may be a cached value. Glass position and measured room temperature are unavailable.
- Beta 3 adds experimental flicker control, disabled by default. It shows the last requested setting. Weekly timers are unavailable.
- The [status fix](https://github.com/philkav/flamerite_bt/issues/1) was tested with flames on and heating off.
- On ARCTECH FOTH, Flame 1 was previously called Fuel and Flame 2 was called Flame. Existing entity IDs stay the same.

**Heating warning**. Selecting heat or a fan speed can turn the fireplace on. Raising the target temperature can start heating even when Home Assistant shows Off. Keep the OmniGlide glass tilted open for heating.

## Installation

### Marketplace on Home Assistant 2026.11 and later

Open Settings → Marketplace →
Add from link and enter `https://github.com/philkav/flamerite_ha`.
Enable pre-releases to see beta versions. Check the version before installing. Restart Home Assistant.

This fork shares the original `flamerite` domain. Back up your configuration and
the existing component first. Only one repository should manage this directory.
If switching from the original repository, record your entity IDs and back up first.
Marketplace may require removing the configured fireplace before uninstalling the
original integration. After pairing again, check your automations and entity IDs.

### Manual Installation

1. Using the tool of choice open the directory (folder) for your HA configuration (where you find `configuration.yaml`).
2. If you do not have a `custom_components` directory (folder) there, you need to create it.
3. In the `custom_components` directory (folder) create a new folder called `flamerite`.
4. Download _all_ the files from the `custom_components/flamerite/` directory (folder) in this repository.
5. Place the files you downloaded in the new directory (folder) you created.
6. Restart Home Assistant.
7. In the HA UI, click Settings in the left nav bar, then click "Devices & Services". By default you should be viewing the Integrations tab. Click "+ Add Integration" button at bottom right and then search for `flamerite`.

## Adding supported devices to Home Assistant

Disconnect the Smart eControl app first. Home Assistant can discover the fire
over Bluetooth. Press the physical pairing button if prompted.

Home Assistant maintains a persistent Bluetooth connection. The [Smart eControl
guide](https://flameritefires.com/wp-content/uploads/2025/09/Flamerite-Fires-Smart-eControl-User-Guide-v8-1-1.pdf#page=4)
explains the single-connection limit. Disconnect Home Assistant before using the app again.
