## Delta OTA

**Board:** Franzininho WiFi LAB01 (ESP32-S2)  
**ESP-IDF:** builds with 6.1 and 5.5

### How to use

1. Install the patch tool in the ESP-IDF terminal: `pip install -r tools/requirements.txt`. It is compiled during the installation: on Ubuntu, run `sudo apt install build-essential python3-dev` first; on Windows, install the Microsoft C++ Build Tools.
2. Run `idf.py menuconfig`. Set your network in *Example Connection Configuration* and the update address in *Component config > Delta OTA Configuration*: `http://YOUR_PC_IP:8070/patch.bin`.
3. Run `idf.py build flash monitor`. The LED on GPIO21 blinks.
4. Copy `build/https_delta_ota.bin` to `base.bin`. This is the firmware running on the board.
5. In `menuconfig`, change *Component config > Blink Component > LED GPIO* to 33 and run only `idf.py build`.
6. Create the patch:

   ```bash
   python tools/esp_delta_ota_patch_gen.py create_patch --chip esp32s2 --base_binary base.bin --new_binary build/https_delta_ota.bin --patch_file_name build/patch.bin
   ```

7. In another terminal, inside this folder, run `python3 -m http.server 8070 --directory build` (on Windows, use `python`).
8. Press the BOOT button. The board downloads the patch and restarts. The LED on GPIO33 blinks.

If the update does not start, see [Local Update Server](../README.md#local-update-server). Using another board? See [Using Another Board](../README.md#using-another-board).

When switching ESP-IDF versions, delete the `build` folder and the `sdkconfig` and `dependencies.lock` files before building. The board settings are restored from `sdkconfig.defaults`.

### About

This example downloads only the difference between two firmwares, which is much smaller than the full image. The board applies the patch to the current firmware and writes the result to the free OTA partition.

The patch only works on a board running exactly the firmware used as `base.bin`. Keep a copy of each firmware you flash.

It uses the [esp_delta_ota](https://components.espressif.com/components/espressif/esp_delta_ota) component.

This code is part of the course "Academia ESP32 Profissional" by Fábio Souza
The course is available on https://cursos.embarcados.com.br/cursos/academia-esp32-profissional/

This example code Creative Commons Attribution 4.0 International License. When using the code, you must keep the above copyright notice, this list of conditions and the following disclaimer in the source code. (http://creativecommons.org/licenses/by/4.0/)

    Author: Vinicius Silva <silva.viniciusr@gmail.com>
    This code is for teaching purposes only.
    No warranty of any kind is provided.
