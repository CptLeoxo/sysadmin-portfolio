# Headless VNC Desktop on Raspberry Pi OS (Bookworm)

A persistent, monitor-less graphical desktop for a Raspberry Pi: TigerVNC + XFCE, running as a systemd service under a regular user, started automatically on boot and reachable **only through an SSH tunnel**.

> **HAVEN'T BEEN TESTED! But teoretically should work on:** Raspberry Pi OS Bookworm (Debian 12), TigerVNC from the Debian repositories.

## What you get

- A virtual desktop that does not need a physical display or HDMI dummy plug.
- It belongs to a normal user (`pi` in this guide) and survives reboots.
- The VNC port is not exposed to the network; all traffic goes through SSH.
- It is independent of the built-in RealVNC/wayvnc server, which mirrors the *physical* screen. This one is a separate session on its own display.

```mermaid
flowchart LR
    A["Your PC<br/>VNC viewer"] -- "SSH tunnel (port 22)" --> B["Raspberry Pi"]
    B --> C["TigerVNC<br/>localhost:5901"]
    C --> D["XFCE session<br/>of user pi"]
```

**Display number = port offset:** display `:1` listens on `5900 + 1 = 5901`.

## Requirements

- Raspberry Pi running Raspberry Pi OS Bookworm (or another Debian 12 based system)
- SSH access and a user with `sudo`
- About 1 GB of free disk space for XFCE

## 1. Install packages

Install a lightweight desktop (XFCE), the standalone VNC server and the tools that provide `vncpasswd`.

```bash
sudo apt update
sudo apt install xfce4 xfce4-goodies tigervnc-standalone-server tigervnc-tools dbus-x11 -y
```

## 2. Switch to the target user

The VNC session must be configured by the user whose desktop you want to see, because its files live in that user's home directory.

```bash
sudo su - pi
```

From here until `exit`, you are working as `pi`. (On current Raspberry Pi OS the default username is whatever you chose in Raspberry Pi Imager. Use that instead of `pi` everywhere in this guide.)

## 3. Set the VNC password

```bash
vncpasswd
```

- The password must be 6-8 characters. VNC authentication only uses the first 8, so it is a weak secret on its own. That is the reason for the SSH tunnel below.
- When asked about a **view-only password**, answer `n`.

## 4. Create the startup script

Tell the VNC server which desktop to launch. Copy the file [`xstartup`](xstartup) from this folder, or create it by hand:

```bash
nano ~/.vnc/xstartup
```

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
```

## 5. Make it executable

Without the executable bit you will connect to a plain grey screen.

```bash
chmod +x ~/.vnc/xstartup
```

Leave the user session and return to your admin account:

```bash
exit
```

## 6. Autostart with systemd

Create the service template (also available as [`vncserver@.service`](vncserver@.service)):

```bash
sudo nano /etc/systemd/system/vncserver@.service
```

```ini
[Unit]
Description=TigerVNC headless desktop on display :%i
After=syslog.target network.target

[Service]
Type=forking
User=pi
Group=pi
WorkingDirectory=/home/pi

PIDFile=/home/pi/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver :%i -depth 24 -geometry 1920x1080 -localhost yes
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

What the important parts do:

| Line | Purpose |
|------|---------|
| `User=` / `Group=` | Runs the session as the target user, not as root |
| `%i` | Instance name from `vncserver@1`, used as the display number |
| `ExecStartPre=-...` | Removes a stale session; the `-` ignores errors if none exists |
| `-localhost yes` | Binds to loopback only, so the port is not reachable from the network |
| `-geometry` | Resolution of the virtual screen |

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable vncserver@1.service
sudo systemctl start vncserver@1.service
```

## 7. Verify

```bash
sudo systemctl status vncserver@1.service
ss -tlnp | grep 5901
```

You want `active (running)` and a listener on `127.0.0.1:5901` (not `0.0.0.0`).

## 8. Connect through an SSH tunnel

On your own computer:

```bash
ssh -L 5901:localhost:5901 pi@<raspberry-ip-or-hostname>
```

Keep that SSH session open, then point a VNC viewer (TigerVNC Viewer, Remmina, RealVNC Viewer) at:

```
localhost:5901
```

Enter the VNC password from step 3. Reboot the Pi to confirm that the desktop comes back on its own.

## Troubleshooting

| Symptom | Likely cause and fix |
|---------|----------------------|
| Grey screen after connecting | `~/.vnc/xstartup` is not executable (`chmod +x`), or `xfce4`/`dbus-x11` is missing |
| Service fails to start | `journalctl -u vncserver@1 -e` and the log in `~/.vnc/*.log` |
| "A VNC server is already running" | Stale lock files. Stop the service, then remove `/tmp/.X1-lock` and `/tmp/.X11-unix/X1` and start again |
| Cannot connect | Is the tunnel still open? Is `ss -tlnp` showing port 5901? |
| Wrong user's desktop | `User=` in the service file does not match the account where you ran `vncpasswd` |

## Security notes

- **Do not expose port 5901 directly.** VNC password authentication is weak and the default traffic is not encrypted. That is why this guide binds to localhost and uses SSH.
- If you really need LAN access without a tunnel, change `-localhost yes` to `-localhost no`, restrict the port with a firewall (`sudo ufw allow from <your-subnet> to any port 5901`), and only do this on a trusted network.
- Keep SSH hardened (key-based login, no root login, `ufw`), because it is now the only door.
- Never reuse the VNC password anywhere else.

## Uninstall

```bash
sudo systemctl disable --now vncserver@1.service
sudo rm /etc/systemd/system/vncserver@.service
sudo systemctl daemon-reload
rm -rf ~/.vnc   # as the target user
```
