
# Setting up the Touch Screen - Surface Pro 7

When the system restarts in Ubuntu, perform any needed updates and install needed files with the commands:
```
sudo apt update && sudo apt upgrade -y
sudo apt install git meson build-essential dkms pkg-config cmake systemd -y
```
Once the system is up-to-date, we can start installing the packages for the Intel Touch Host Controller (ITHC). Once we install that for the touch screen to function, we'll install the Multi-Touch capabilities and the Intel Precision Touch and Stylus (IPTSD). The Multi-Touch allows the screen to register multiple fingers, like three fingers to switch workspaces. The IPTSD will allow you to use a stylus, especially for drawing.

So, to start the installation for the touch screen, perform the following commands:

# ITHC Linux
```
cd Downloads
git clone https://github.com/quo/ithc-linux.git
cd ithc-linux
sudo make dkms-install
sudo modprobe ithc
```

You will need to edit GRUB so that the touch screen will enable after booting, so edit the file '/etc/default/grub'. Find the following line and add the information shown in the second line:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```
replace with:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet intremap=nosid splash"
```
Now, to update the GRUB files, you need to run 'sudo update-grub'.

# IPTSD
This is the userspace touch processing daemon for Microsoft Surface devices using Intel Precise Touch technology.

The daemon will read incoming HID reports containing raw capacitive touch data, stylus coordinates and DFT pen measurements, and create standard input events from it using uinput devices.

## Installing
IPTSD is included in the linux-surface repository. This is the recommended way of installing it.

**Important:** Support on Debian based distributions only goes back to Debian 11 / Ubuntu 22.04.

If you want to try out changes that are not yet released, GitHub Actions builds Arch Linux, Debian and Fedora packages for every commit. You'll need to be signed in to GitHub, then go to https://github.com/linux-surface/iptsd/actions, select the latest successful workflow and download the artifact named <your distro>-latest.

## Building
```
sudo apt install -y libcurl4-openssl-dev libssl-dev meson ninja-build libcli11-dev libeigen3-dev libfmt-dev libinih-dev libinireader0 libgsl-dev libspdlog-dev cmake make libcairomm-1.16-dev libsdl2-dev

git clone https://github.com/linux-surface/iptsd

cd iptsd

meson setup build

ninja -C build

sudo ninja -C build install
```

We next need to create a file and put specific information in it. So, try the command 'sudo nano /lib/systemd/system/iptsd.service'. Add the following lines into the text file that may not exist:
```
[Unit]
Description=Intel Precise Touch & Stylus Daemon
Documentation=https://github.com/linux-surface/iptsd

[Service]
Type=simple
ExecStart=/usr/local/bin/iptsd

[Install]
WantedBy=default.target
```

After saving the file, try the following commands:
```
sudo systemctl enable iptsd
sudo systemctl start iptsd
```
You should be able to use three fingers to swipe the workspace from right to left. You can also swipe the workspace up to see the Activities, or down to see the Desktop.

## Post-Installation

Congratulations! You now have a Surface device running Linux.

After you've completed the installation process described above, there are a few things you may want to consider:

- You should subscribe to [Announcements and updates](https://github.com/linux-surface/linux-surface/issues/96)
- You should install CPU microcode firmware for the latest CPU updates.
  - Debian/Ubuntu: `intel-microcode` or `amd64-microcode`
  - Arch: `intel-ucode` or `amd-ucode`
- You should also install `linux-firmware` if you have not done so yet.
  Each device may need some additional firmware packages (depending on the distribution), please have a look at the device specific page for that.
- Wireless problems caused by mwifiex should be significantly reduced in recent kernels.
  If you're still having problems with wifi randomly failing, consider opening a new issue and check mwifiex related sections in the mean time:
  - [[Marvell 88W8897 Quirks|Marvell-88W8897-quirks]]
  - [[Known Issues and FAQ|Known-Issues-and-FAQ]]
- If you have issues with lower quality audio, you likely need to adjust your PulseAudio config: in `/etc/pulse/daemon.conf` set `speex-float-5`.
- You may want to look at the additional [[Utilities and Packages|Utilities-and-Packages]].
  - If using a Surface Book 2:
    - `surface-dtx-daemon`, allowing you to better control the clipboard detachment system
	- `surface-control`, allowing control of the dGPU
- Camera support is still a work in progress. Some devices (specifically Surface Book and Book 2, Pro 4, 5, and 6, as well as the Go and Go 2) require you to build and install `libcamera` for that to work. See [[Camera Support|Camera-Support]] for details.

### Setting your clock to localtime to fix dual-boot time skew

Windows stores the hardware clock as localtime, whereas Linux and other OS-es typically use UTC. When dual-booting this can
cause the time to skew. The easiest way to fix this is by configuring Linux to use localtime:

```bash
sudo timedatectl set-local-rtc 1
```
```bash
sudo hwclock --systohc --localtime
```

### Touch controls
The touchscreen on older surface devices is called Intel Precise Touch & Stylus, or short IPTS. Newer devices call it Intel Touch Host Controller, or short ITHC. All Intel-based devices from Surface Pro 4 upwards use IPTS or ITHC, except for the Surface Go lineup.

To calibrate your touchscreen, you can follow this guide: https://github.com/linux-surface/iptsd/wiki/Calibrating-iptsd

If you want to use touchscreen gestures (touch scroll, pinch zoom etc), you'll need to know a few things:

- You should make sure that you are running a Wayland desktop session, instead of an X11 / Xorg session. Wayland has native
  support for touch inputs, while Xorg essentially emulates a mouse pointer when you touch the screen. You can select the
  session type at your system's login screen.
- It is important, that your applications run on Wayland as well. If your desktop runs on Wayland, but the applications use the XWayland 
  compatibility layer, the X11 protocol becomes the limiting factor again. To check whether an application runs on X11 or Wayland, run `xkill` 
  in a terminal window and then click on the window of the application. If it closes, the app runs on X11, if nothing happens it runs on 
  Wayland.
- Any gesture functionality is dependent on the software you are running. This includes both, the application (e.g. Firefox) and the desktop
  environment (e.g. GNOME). The driver can only provide a set of input coordinates to the applications. By default, the system will
  behave as if you've clicked at the point of a single touch, or mouse-button dragged when you single-finger drag.

#### Firefox
Firefox supports touch inputs by default if it runs on Wayland. However, if you are running an X11 session, add `MOZ_USE_XINPUT2=1` to `/etc/environment`. To improve the zoom behavior you can enable `apz.allow_zoom` in `about:config`.

#### Visual Studio Code
Visual Studio Code uses the command-line switch `--touch-events`. One way to enable this is by editing `/usr/share/applications/code.desktop` and adding the switch to the `Exec` lines. 


## you can try compiling the Kernel manually
[Compiling Kernel](https://github.com/linux-surface/linux-surface/wiki/Compiling-the-Kernel-from-Source)

Thanks to all the Work done by the [Linux Surface Project](https://github.com/linux-surface/linux-surface/)
