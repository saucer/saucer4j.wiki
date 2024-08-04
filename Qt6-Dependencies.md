Saucer's Qt6 backend relies on the following dependencies.
- GLibC >= 2.39
- Qt6
  - Qt6Core
  - Qt6Widgets
  - Qt6WebEngineCore
  - Qt6WebEngineWidgets
  - Qt6WebChannel

### Expand one of the following distros below for installation commands:

<details>
  <summary>Debian 13 (Trixie) / Ubuntu 24.04 (Noble)</summary>
    
  ```bash
  sudo apt install -y qt6-base qt6-tools qt6-declarative qt6-webchannel qt6-webengine qt6-svg
  ```
</details>

<details>
  <summary>Arch Linux</summary>
    
  ```bash
  sudo pacman --noconfirm -Syu qt6-base qt6-declarative qt6-svg qt6-tools qt6-translations qt6-webchannel qt6-webengine
  ```
</details>