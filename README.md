This project is a fork of another project modified by Adam Curry for the RODECaster Pro 2 [RODECaster Pro 2 PipeWire](https://github.com/adamc199/rodecaster-pro2-pipewire) from another project [RODECaster Pro 2 PipeWire original] https://github.com/Jordan-Milner/rodecaster-pro2-pipewire

# RODECaster Duo PipeWire Configuration

PipeWire and WirePlumber configuration for the RODE RODECaster Duo on Linux.

## Features

- Automatically sets the **Pro Audio** profile exposing all channels
- Renames devices to match Windows naming convention:
  - **USB 1 Chat-Out** - Output to Chat channel (for Discord/Skype/etc.)
  - **USB 1 Main-In** - Input from Main mix output
  - **USB 1 Chat-In** - Input from Chat channel
  - **USB 2 Main-In** - Input/output for secondary device
  - **RODECaster Duo - Multitrack** - 16-channel input for individual fader recording

## Requirements

- **PipeWire** (audio server)
- **WirePlumber 0.5.x+** (session manager)

Most modern Linux distributions (Fedora 39+, Ubuntu 24.04+, Arch, etc.) ship with compatible versions. Check your version with `wireplumber --version`.

## Installation

### Arch Linux / CachyOS / Manjaro (AUR)

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/Jordan-Milner/rodecaster-duo-pipewire.git
cd rodecaster-duo-pipewire

# Build and install (Arch-based)
makepkg -si

# Or copy files manually (any distro)
sudo cp 50-rodecaster-duo.conf /usr/share/pipewire/pipewire.conf.d/
sudo cp 51-rodecaster-duo-rename.conf /usr/share/wireplumber/wireplumber.conf.d/
```

### After Installation

Restart PipeWire and WirePlumber:

```bash
systemctl --user restart wireplumber pipewire pipewire-pulse
```

Or simply reconnect your RODECaster Duo.

## Audio Channels

After installation, your RODECaster Duo will expose:

| Name | Type | Description |
|------|------|-------------|
| USB 1 Chat-Out | Output | Send audio to the Chat channel (for Discord, etc.) |
| USB 1 Main-In | Output | Input from Main mix (loopback) |
| USB 1 Chat-In | Input | Receive audio from Chat channel |
| USB 2 Main-In | Input/Output | Secondary device Main mix |
| RODECaster Duo - Multitrack | Input | Receive all 16 individual channels for multitrack recording |

## Troubleshooting

### Device not detected

Check if the device is recognized:

```bash
lsusb | grep -i rode
```

If not showing, try:
1. Reconnect the USB cable
2. Try a different USB port (preferably USB 3.0)
3. Check `journalctl -b | grep -i rode` for errors

### Channels not renamed

Verify WirePlumber loaded the config:

```bash
wpctl status
```

If names are still generic, restart WirePlumber:

```bash
systemctl --user restart wireplumber
```

## License

MIT
