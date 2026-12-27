# Fimix
## Requirements

- Windows 10 or Windows 11, 64-bit.
- A PC and a phone or tablet on the same Wi-Fi network.

## How to use

1. Download `volumectl.exe` from the release or from the zip file.
2. Run `volumectl.exe`.
3. On first start, pick your language and, if you want, tick **Open at startup**.
4. Scan the QR code with your phone or tablet camera.
5. The browser opens the Fimix mixer. Move the sliders to set the volume.

Notes:

- The server listens on port `8765`. If Windows asks for firewall access, allow it on private networks.
- The window stays open in the notification area (system tray). Closing the window hides it; the server keeps running. Double-click the tray icon to open the panel again.
- Right-click the tray icon to open the panel or to exit.
- If the phone cannot open the page, check that the PC and the phone are on the same network and that the firewall allows the connection.

## Settings

- **Language**: saved in `%APPDATA%\Fimix\lang.txt`.
- **Open at startup**: adds the value `Fimix` to the current user registry key `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.
- **Port**: set the environment variable `BIND` (for example `BIND=0.0.0.0:9000`) to change the address and port. Default: `0.0.0.0:8765`.

## Security

Fimix has no password. Anyone on the same network can open the page and change the volume. Use it only on a trusted network, and do not expose the port to the internet.

## Build from source

The project is written in Rust.
