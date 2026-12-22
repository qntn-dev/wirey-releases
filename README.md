# Wirey

**Switch your WireGuard tunnels on and off from the menu bar or the system tray.** Wirey runs on Mac and Windows and keeps several tunnels connected at the same time.

**[Download the latest version](https://github.com/qntn-dev/wirey-releases/releases/latest)**

## What you can do with it

- **Connect with one switch.** Click the radar icon and flip the switch next to a tunnel. The icon gets a dot for every tunnel that is on.
- **See what is happening.** Each tunnel shows its last contact with the server, your address in the tunnel and how much traffic went through.
- **Reach every network by name.** Names of one company go to that company's DNS server. The rest of your internet keeps using your own.
- **Work in networks that look alike.** If a remote network uses the same addresses as the one you are in, Wirey gives the remote one a stand-in range and shows it to you.
- **Choose what goes through the tunnel.** Only the remote network, or all of your internet traffic.
- **Edit tunnels in normal fields** instead of a page of text.

Private keys stay on your own computer: in the Keychain on a Mac, encrypted for your Windows account on Windows.

## Install

| System | Needs | How |
| --- | --- | --- |
| Mac | macOS 27, Apple silicon | Open the `.pkg`. macOS refuses the first time: go to **System Settings > Privacy & Security** and choose **Open Anyway**. |
| Windows | Windows 10 (2004) or later, x64 or ARM64 | Open the `-setup.exe`. If Windows warns about an unknown publisher, choose **More info > Run anyway**. |

Installing asks for an administrator once. After that, switching tunnels does not.

## Add a tunnel

Click the radar icon and choose **Import**. Pick one or more `.conf` files, or a `.zip` with several of them. You get these files from whoever runs the VPN.

## Updates

Wirey looks for a new version once a day and shows it in its panel. Click **Update** and confirm. Tunnels that were on come back by themselves. Wirey only installs updates that carry our own signature.

## Something wrong?

[Report a problem](https://github.com/qntn-dev/wirey-releases/issues) with your Wirey version, your system and what you see. Leave out configuration files, keys and client details: everyone can read this page.

---

Wirey uses [wireguard-go](https://git.zx2c4.com/wireguard-go) and parts of [wireguard-apple](https://git.zx2c4.com/wireguard-apple). WireGuard is a registered trademark of Jason A. Donenfeld. Wirey is not made or endorsed by the WireGuard project.
