## OTA with Version Check

**Board:** Franzininho WiFi LAB01 (ESP32-S2)  
**ESP-IDF:** builds with 6.1 and 5.5

### How to use

1. Run `idf.py menuconfig`. Set your network in *Example Connection Configuration* and the update address in *Example Configuration*: `http://YOUR_PC_IP:8070/ota-advanced.bin`.
2. Run `idf.py build flash monitor`. The log shows the firmware version.
3. In another terminal, inside this folder, run `python3 -m http.server 8070 --directory build` (on Windows, use `python`).
4. Press the BOOT button. The update is refused because the version is the same.
5. Change `PROJECT_VER` in `CMakeLists.txt` (for example, to `0.2`) and run only `idf.py build`.
6. Press the BOOT button. The board downloads the new firmware and restarts. The log shows the new version.

If the update does not start, see [Local Update Server](../README.md#local-update-server). Using another board? See [Using Another Board](../README.md#using-another-board).

When switching ESP-IDF versions, delete the `build` folder and the `sdkconfig` and `dependencies.lock` files before building. The board settings are restored from `sdkconfig.defaults`.

### About

This example reads the version of the new firmware before writing it to the flash and stops if it is the same as the current one. It uses `esp_https_ota_begin()`, `esp_https_ota_perform()` and `esp_https_ota_finish()`.

This code is part of the course "Academia ESP32 Profissional" by Fábio Souza
The course is available on https://cursos.embarcados.com.br/cursos/academia-esp32-profissional/

This example code Creative Commons Attribution 4.0 International License. When using the code, you must keep the above copyright notice, this list of conditions and the following disclaimer in the source code. (http://creativecommons.org/licenses/by/4.0/)

    Author: Fábio Souza
    This code is for teaching purposes only.
    No warranty of any kind is provided.
