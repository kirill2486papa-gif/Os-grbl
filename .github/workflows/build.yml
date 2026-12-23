name: Build LaserGRBL OS

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Забрать код репозитория
        uses: actions/checkout@v4

      - name: Собрать загрузочный ISO
        run: |
          sudo docker run --rm -v "$PWD:/build" -w /build debian:bookworm bash -ec '
            apt-get update &&
            DEBIAN_FRONTEND=noninteractive apt-get install -y live-build &&
            lb config \
              --distribution bookworm \
              --architecture amd64 \
              --archive-areas "main contrib non-free non-free-firmware" \
              --bootappend-live "boot=live components quiet" \
              --packages "linux-image-amd64 live-boot live-config openbox xserver-xorg xterm lightdm lightdm-gtk-greeter" &&
            lb build
          '

      - name: Сохранить результат
        uses: actions/upload-artifact@v4
        with:
          name: lasergrbl-os-iso
          path: live/*.iso
