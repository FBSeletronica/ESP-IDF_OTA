# ESP-IDF OTA Examples

This repository contains the OTA (Over-The-Air update) examples used in the course "Academia ESP32 Profissional" by Fábio Souza.

The course is available at:
https://cursos.embarcados.com.br/cursos/academia-esp32-profissional/

## Examples

| Folder | What it shows |
| --- | --- |
| [ota-simple](ota-simple) | Update with `esp_https_ota()` |
| [ota-advanced](ota-advanced) | Version check before the update |
| [ota-rollback](ota-rollback) | Return to the previous firmware |
| [delta-ota](delta-ota) | Update with only the difference between two firmwares |

The course uses ESP-IDF 6.1, and the examples also build with 5.5.

## Local Update Server

The examples download the new firmware from your computer. Inside the example folder, run:

```bash
python3 -m http.server 8070 --directory build
```

On Windows, use `python` instead of `python3`.

If the board does not download the file:

- The board and the computer must be on the same network. Guest networks usually block this access.
- Use the IP address of the computer in `menuconfig`, not `localhost`.
- Open `http://YOUR_PC_IP:8070` in the browser of your phone. If it does not open, allow port 8070 in the firewall of the computer.

## Do Not Publish the .bin File

The network name and password set in `menuconfig` are stored inside the `.bin` file. Anyone who downloads the file can read them, so do not upload it to a public repository.

The `http://` address is only for tests on your network. In a product, use an `https://` server. The examples already accept it, with the ESP-IDF certificate bundle, and `CONFIG_ESP_HTTPS_OTA_ALLOW_HTTP` must be disabled.

## Using Another Board

The examples are configured for the Franzininho WiFi LAB01 (ESP32-S2). To use another board:

1. **Select the chip.** Run this inside the example folder, using `esp32`, `esp32s3`, `esp32c3`, `esp32c6`, etc.:

   ```bash
   idf.py set-target esp32s3
   ```

   This command recreates `sdkconfig`, so select the chip before changing anything in `menuconfig`.

2. **Change the pins.** The LED and button pins are at the top of the source file. In `delta-ota`, they are in `menuconfig`.

3. **Check the flash size.** The examples need at least 4 MB.

## Hardware Reference

- Franzininho WiFi:
https://docs.franzininho.com.br/docs/franzininho-wifi/franzininho-wifi
- Franzininho WiFi LAB01:
https://docs.franzininho.com.br/docs/franzininho-wifi-lab01
