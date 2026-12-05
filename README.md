# esp32-playground

Experiment med ESP32, byggda med [PlatformIO](https://platformio.org/) i en VS Code dev container.

## Kom igång (Linux)

1. Installera Docker, VS Code och tillägget **Dev Containers**.
2. Installera PlatformIO:s udev-regler på **värddatorn** (en gång), så att vanliga användare får läsa USB-serieportarna:
   ```sh
   curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules \
     | sudo tee /etc/udev/rules.d/99-platformio-udev.rules
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```
3. Öppna mappen i VS Code och välj **Reopen in Container**.
4. Koppla in kortet och kontrollera att det syns i containern:
   ```sh
   ls /dev/ttyUSB* /dev/ttyACM*
   pio device list
   ```

Första bygget laddar ner ESP32-toolchain (några hundra MB). Den sparas i Docker-volymen `esp32-platformio` och finns kvar när containern byggs om.

## Felsökning

- **Permission denied på `/dev/ttyUSB0`**: kör `ls -ln /dev/ttyUSB0` i containern. Gruppens id ska vara samma som `dialout` i containern (`getent group dialout`, normalt 20). På t.ex. Arch heter gruppen `uucp` och har ett annat id; lägg då till `"--group-add=<id>"` i `runArgs` i `.devcontainer/devcontainer.json`.
- **Ingen port alls**: kolla på värden med `dmesg | tail` efter att du kopplat in kortet. Vissa kort (CH340) behöver bara en bättre USB-kabel, många kablar är bara för laddning.
