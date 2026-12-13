# EasyKVM releases

[EasyKVM](https://easykvm.app) lets two computers share a monitor, keyboard, mouse,
audio and clipboard. Press `Ctrl+Alt+Q` on Windows or `Control+Option+Q` on Mac
to switch. Press it again to return.

**[Download the latest stable release](https://github.com/patriktjaderqvist/easykvm-releases/releases/latest)** ·
[Installation guide](https://easykvm.app/download.html) ·
[Troubleshooting](https://easykvm.app/troubleshooting.html)

| Platform | Download | Installation |
| --- | --- | --- |
| macOS 13 or later, Apple silicon | [EasyKVM-mac.zip](https://github.com/patriktjaderqvist/easykvm-releases/releases/latest/download/EasyKVM-mac.zip) | Unzip the signed and notarized app and move it to Applications. |
| Windows 10 or 11, x64 | [EasyKVM-windows.zip](https://github.com/patriktjaderqvist/easykvm-releases/releases/latest/download/EasyKVM-windows.zip) | Extract the ZIP and open EasyKVM.exe. Windows may show a SmartScreen warning. |

This repository contains official builds and update feeds. The source code is private.
Both apps update in place. You can opt into beta releases in Settings.

## Pair your computers

1. Install EasyKVM on both computers and connect them to the same local network.
   You can pair a Mac and a PC, two PCs or two Macs. Either computer can host.
2. Select **Create** on the host. For a new trial, verify your email with the
   **eight-digit code** we send you. If you already have a license, enter it instead.
3. Select **Join** on the other computer. Enter the separate **six-digit pairing code**
   shown on the host within five minutes.
4. Choose which devices to switch on the host. On macOS, allow Accessibility for
   keyboard and mouse control. Forwarding Mac audio also requires Screen Recording permission.

The **7-day free trial** starts when you verify your email on the host. No card is required.
A [license](https://easykvm.app/buy.html) costs **$29.99 once** and covers both platforms
for one user. Only the host needs a license. The other computer can join without an account.
We offer a [14-day refund](https://easykvm.app/terms.html).

## Switch a shared monitor

Connect each computer directly to a different input on the monitor. Each computer
sends its own video signal to the display. Keyboard, mouse, audio and clipboard
data travel over your local network. See our [privacy policy](https://easykvm.app/privacy.html)
for details on trial verification, licensing and optional feedback.

- **Direct switching** uses DDC/CI. Enable it in the monitor menu. If the monitor
  does not respond, try a direct cable connection without a dock or adapter.
- **Automatic input switching** works with monitors that scan for a live signal.
  Enable **Auto Input** on the monitor and **Monitor** in EasyKVM. In **Settings → General**,
  turn on **Use automatic input switching** on the Windows PC that controls the monitor,
  or on the host for two Macs. EasyKVM wakes the destination displays and puts all
  displays on the other computer to sleep. Both computers stay awake, but the screen may lock.
- **Peripherals only** works with separate screens or a monitor you switch manually.
  Turn off **Monitor** on the host and leave **Mirror peripherals** on.

Test switching in both directions during the trial. For help with input codes and
switching back, see the [monitor guide](https://easykvm.app/switch-monitor-input-with-keyboard-shortcut.html).

## Compare EasyKVM

[Synergy](https://easykvm.app/synergy-alternative.html) ·
[Barrier / Input Leap](https://easykvm.app/barrier-alternative.html) ·
[Deskflow](https://easykvm.app/deskflow-alternative.html) ·
[ShareMouse](https://easykvm.app/sharemouse-alternative.html) ·
[Logitech Flow](https://easykvm.app/logitech-flow-alternative.html) ·
[Mouse Without Borders](https://easykvm.app/mouse-without-borders-alternative.html) ·
[Multiplicity](https://easykvm.app/multiplicity-alternative.html) ·
[vs a hardware KVM switch](https://easykvm.app/kvm-switch-for-two-computers.html) ·
[vs remote desktop](https://easykvm.app/kvm-vs-remote-desktop.html)

## Support

[Contact form](https://easykvm.app/contact.html) or [support@easykvm.app](mailto:support@easykvm.app).
Issues are not tracked here, since this repository only carries the builds.

An [Avendavi](https://avendavi.com) product, made in Sweden.
