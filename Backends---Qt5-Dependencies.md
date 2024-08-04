Saucer's Qt5 backend relies on the following dependencies.
- GLibC >= 2.39
- Qt5
  - Qt5Core
  - Qt5Widgets
  - Qt5WebEngineCore
  - Qt5WebEngineWidgets
  - Qt5WebChannel

### Expand one of the following distros below for installation commands:

<details>
  <summary>Debian 13 (Trixie) / Ubuntu 24.04 (Noble)</summary>
    
  ```bash
  sudo apt install -y qtbase5 qtdeclarative5 libqt5webchannel5 qtwebengine5
  ```
</details>

<details>
  <summary>Arch Linux</summary>
    
  ```bash
  sudo pacman --noconfirm -Syu qt5-base qt5-webchannel qt5-webengine
  ```
</details>