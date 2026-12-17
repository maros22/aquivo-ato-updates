# Aquivo ATO · signed firmware releases

Public, token-free OTA updates for **Aquivo / AQUIVO-ATO-ZB**, ESP32-C6. Customer downloads never require a GitHub account, access token or periodic key renewal. Firmware sources, private signing keys and device backups are not distributed in this repository.

## Version 1.2.1 · Refill recovery

When the reservoir runs dry, Aquivo ATO stops the pump and switches to SERVICE. After refilling, save the actual amount of water in the reservoir. With the pump stopped, a valid float signal and calibration complete, a positive volume clears the empty-reservoir alarm. Other alarms, water limits and counters remain in force. Enable AUTO separately.

The [signed release](https://github.com/maros22/aquivo-ato-updates/releases/tag/v1.2.1) includes Aquivo ATO Card 1.3.3. The card shows the alarm and any required action above the tabs.

## Update directly from the ATO web interface

1. With Wi-Fi connected and the device clock synchronized, open **New firmware versions** and check for updates. The device reads the signed manifest in `main/latest.json`. This step only checks availability.
2. Select **SERVICE**, confirm that the pump has stopped and choose **Update to 1.2.1**. Confirm the installation. ATO downloads the firmware directly from GitHub. Keep power connected.
3. After restart the device stays in SERVICE. Verify version 1.2.1, the float and the reservoir volume. If the empty alarm was already active before the update, save the actual positive volume again. Enable AUTO when ready.

**Slovensky** — V časti **Nové verzie firmvéru** skontroluj novú verziu. V režime **SERVICE** so zastavenou pumpou vyber **Aktualizovať na 1.2.1** a potvrď inštaláciu. Neodpájaj napájanie. Po reštarte skontroluj verziu, plavák a zostatok. AUTO zapni samostatne.

## Manual update and verification

For a manual upload, download both `Aquivo-ATO-OTA-1.2.1.bin` and `Aquivo-ATO-OTA-1.2.1.manifest.json` from the [1.2.1 release](https://github.com/maros22/aquivo-ato-updates/releases/tag/v1.2.1). Select them in Firmware update. Use only the application image and its matching signature. If the result is uncertain, reconnect and check the version before trying again.

Boot verification and rollback remain enabled. The device checks for updates after boot and every 6 hours when Wi-Fi and verified time are available. Installation needs manual confirmation.

`latest.json` is a signed manifest. ECDSA-P256/SHA256 covers the exact model, version, byte length and full image digest. The private key is never present in the device or public files. Signatures authenticate OTA updates; hardware Secure Boot/flash encryption and clone protection are separate.

## Home Assistant / HACS

Card repository: [maros22/aquivo-ato-card](https://github.com/maros22/aquivo-ato-card).

[Open custom repository in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=maros22&repository=aquivo-ato-card&category=plugin), category **Dashboard**. The card repository includes installation instructions in all seven languages. This is a custom HACS repository; default catalog inclusion is separate. The same card and guide are downloadable directly from ATO at `/hass`, even offline.

Card and firmware updates are separate. Existing devices, entities, history and Homey MQTT mappings can be retained. MQTT topics remain `aquivo/ato-<MAC>/…`.

Devices with the original 1.0.0 model identifier require a one-time migration by the manufacturer.
