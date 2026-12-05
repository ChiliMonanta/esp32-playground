FROM mcr.microsoft.com/devcontainers/python:3.12-bookworm

# PlatformIO Core (pio CLI). Toolchains/frameworks are downloaded on first build
# into ~/.platformio, which is kept in a named volume (see devcontainer.json).
RUN pip install --no-cache-dir -U platformio

# Serial access to the ESP32 (/dev/ttyUSB*, /dev/ttyACM*) is owned by group dialout.
# Prepare ~/.platformio so the named volume gets the right owner.
RUN usermod -aG dialout vscode \
    && mkdir -p /home/vscode/.platformio \
    && chown -R vscode:vscode /home/vscode/.platformio
