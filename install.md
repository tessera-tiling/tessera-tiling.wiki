# Installation and channels

[[Home]] · [[Platform support|Support]] · [[Start at login|start-at-login]] · [[FAQ|faq]]

Tessera arranges the windows of the window manager or operating system that you use. It does not replace that window manager. Find your system below and install Tessera. Then read the page for your system.

Each release package has the free core and the [[Tessera Pro|tessera-pro]] features. The Pro features stay locked until you activate a license key. You do not need a different package for Pro. The Flatpak is the exception: it cannot activate Pro.

| System | Profile page |
|---|---|
| Linux, XFCE on X11 | [[XFCE (X11)|profile-xfce-x11]] |
| Linux, GNOME on Wayland | [[GNOME (Wayland)|profile-gnome-wayland]] |
| Linux, KDE Plasma on Wayland | [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]] |
| macOS 27 or newer | [[macOS|profile-macos]] |
| Windows 11 | [[Windows|profile-windows]] |

XFCE on X11, GNOME and KDE Plasma on Wayland, macOS and Windows 11 are verified. See [[Platform support|Support]].

## Where the downloads come from

Download Tessera from [pkg.tesseratiling.app](https://pkg.tesseratiling.app/). That page lists all install methods and all files of the current release, with `SHA256SUMS` and its signature. The same files are on each GitHub release of `tessera-tiling/tessera-tiling`. Tessera is in beta. The current version is 1.0.0-beta.4.

| Channel | Status |
|---|---|
| APT repository for Debian and Ubuntu (`amd64`, `arm64`) | published on pkg.tesseratiling.app |
| RPM repository for Fedora (`x86_64`, `aarch64`) | published on pkg.tesseratiling.app |
| AUR (`tessera-tiling-bin`) | published |
| Homebrew tap (`tessera-tiling/homebrew-tessera-tiling`) | published |
| Flatpak, AppImage, tarball, `.dmg`, `.zip`, `.msi` | release files on pkg.tesseratiling.app |
| Flathub | Not published. Use the `.flatpak` release file. |
| winget (`TesseraTiling.Tessera`) | Not published. Use the `.msi`. |

## Linux

### Package repositories

Add the repository one time. Later releases then come with your system updates. On XFCE and GNOME, install `tessera-ui-gtk`. On KDE Plasma, install `tessera-ui-qt`. See [Which interface package](#which-interface-package).

Debian and Ubuntu (APT):

```sh
curl -fsSL https://pkg.tesseratiling.app/tessera.gpg \
  | sudo tee /usr/share/keyrings/tessera.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/tessera.gpg] https://pkg.tesseratiling.app/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/tessera.list
sudo apt update
sudo apt install tessera tessera-ui-gtk
```

Fedora (DNF):

```sh
sudo curl -fsSL https://pkg.tesseratiling.app/tessera.repo \
  -o /etc/yum.repos.d/tessera.repo
sudo dnf install tessera tessera-ui-gtk
```

Arch Linux (AUR): the package base `tessera-tiling-bin` makes three packages from the release files. They are `tessera-tiling-bin`, `tessera-tiling-ui-gtk-bin` and `tessera-tiling-ui-qt-bin`.

```sh
git clone https://aur.archlinux.org/tessera-tiling-bin.git
cd tessera-tiling-bin
makepkg -si
```

### Release files

Each Linux release has native packages and three portable files for each architecture (`x86_64`, `aarch64`). Download them from [pkg.tesseratiling.app](https://pkg.tesseratiling.app/):

| File | Install |
|---|---|
| `tessera_<version>_<arch>.deb`, `tessera-ui-gtk_*.deb`, `tessera-ui-qt_*.deb` | `sudo apt install ./tessera_*.deb ./tessera-ui-gtk_*.deb` |
| `tessera-<version>-*.rpm`, `tessera-ui-gtk-*.rpm`, `tessera-ui-qt-*.rpm` | `sudo dnf install ./tessera-[0-9]*.rpm ./tessera-ui-gtk-*.rpm` |
| `tessera-<version>-linux-<arch>.tar.gz` | unpack, then run `./tessera-<version>-linux-<arch>/tessera` |
| `tessera-<version>-linux-<arch>.AppImage` | `chmod +x` the file and run it |
| `tessera-<version>-linux-<arch>.flatpak` | `flatpak install --user ./tessera-<version>-linux-<arch>.flatpak`, then `flatpak run app.tesseratiling.Tessera` |

### Which interface package

The `tessera` package has the program and the layout worker. It has no interface. The interface is a plugin in a different package:

- `tessera-ui-gtk` is the GTK 4 and libadwaita interface. Use it on XFCE and GNOME.
- `tessera-ui-qt` is the Qt 6 and Kirigami interface. Use it on KDE Plasma. Install only `tessera` and `tessera-ui-qt`. Then your package manager installs no GTK packages.

Minimum versions:

- The GTK interface needs GTK 4.18. Its Adwaita style also needs libadwaita 1.5. Without libadwaita, Tessera uses plain GTK.
- The Qt interface needs Qt 6.8 and Kirigami 6.13.

Ubuntu 24.04 has GTK 4.14. Tessera does not support it. Debian 13 (trixie) has Qt 6.8, which is new enough.

The two plugin packages do not need each other. On Qt desktops (KDE, LXQt), Tessera uses the Qt plugin. On other desktops, it uses the GTK plugin. Tessera uses the other plugin only when it is the only plugin, or when you set `TESSERA_UI=qt` or `ui-style: qt`. If no plugin is installed, Tessera tells you which plugin library is missing.

### Portable files and the Flatpak

The tarball and the AppImage have the program, the layout worker and the two interface plugins. They use the GTK or Qt libraries of your system. The minimum versions above apply. The AppImage also needs FUSE 2 (`libfuse2`). Without FUSE 2, run it with `--appimage-extract-and-run`. These files do not install the desktop entry, the systemd user unit or the autostart entry.

The Flatpak runs in a sandbox. It has only the GTK plugin. In the Flatpak:

- The KWin and GNOME Shell integrations are unavailable.
- **Start at login** is not available. Preferences tells you why.
- The sandbox blocks access to files, devices and the network.
- You cannot activate Tessera Pro, because activation needs the network. For Pro, use a native package, the AppImage or the tarball.
- X11 is the only window connection. On Wayland, Tessera can arrange only XWayland windows.
- `xfconf-query` is not in the Flatpak. Tessera cannot find shortcut conflicts with XFCE.

The Flatpak needs the `org.gnome.Platform//51` runtime from Flathub. If you need these functions, use a native package or the tarball.

## macOS

> **Read this before you install.** The macOS release has an ad-hoc signature. Apple does not notarize it, unless the release notes say so. The first time you open Tessera, macOS blocks it. This applies to the `.dmg`, the `.zip` and the Homebrew cask.
>
> 1. Open Tessera one time. macOS refuses it.
> 2. Open **System Settings > Privacy & Security**. In **Security**, click **Open Anyway** for Tessera. See Apple's guide [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).
> 3. Give Tessera its permission in **Privacy & Security > System & App Protection Override**. On macOS 27.0 to 27.2, the name is **Device Control and Data Access**. Without this permission, Tessera cannot move windows. macOS shows strong warnings. "What Tessera accesses" on [[macOS|profile-macos]] tells you what Tessera does with the permission, and the steps.
> 4. After each update, give the permission again. The ad-hoc signature changes with each version, so macOS ignores the old permission. Remove Tessera from the list of the permission, then add it again.

Install with Homebrew:

```sh
brew install --cask tessera-tiling/tessera-tiling/tessera
```

Or download a release file from [pkg.tesseratiling.app](https://pkg.tesseratiling.app/):

| File | Install |
|---|---|
| `tessera-<version>-macos-universal.dmg` | Open it. Drag `Tessera.app` to `/Applications`. |
| `tessera-<version>-macos-universal.zip` | Unzip it. Move `Tessera.app` to `/Applications`. |

Do not run Tessera from the disk image or from Downloads. If you do, Tessera shows "Move Tessera to the Applications folder". In those places, the permission and the login item point to a temporary, read-only copy.

See [[macOS|profile-macos]] for the files and the uninstall steps.

## Windows

Download the `.msi` or the portable `.zip` from [pkg.tesseratiling.app](https://pkg.tesseratiling.app/). `<arch>` is `x86_64` or `aarch64`.

| File | Install |
|---|---|
| `tessera-<version>-windows-<arch>.msi` | Double-click it, or run `msiexec /i tessera-<version>-windows-<arch>.msi`. It installs Tessera for all users, so Windows asks for administrator permission. |
| `tessera-<version>-windows-<arch>.zip` | Right-click the file. Click **Properties > Unblock**. Then extract it. |

The Windows files have no Authenticode signature. On the first start, Windows SmartScreen shows "Windows protected your PC". Check the download as described below. Then click **More info > Run anyway**.

See [[Windows|profile-windows]].

## Check a download

Each release has `SHA256SUMS` and `SHA256SUMS.asc`. `SHA256SUMS.asc` is a GPG signature of `SHA256SUMS`, made with the Tessera release key. The checksum shows that the file has no damage. The signature shows who published the checksums.

1. Download your file, `SHA256SUMS` and `SHA256SUMS.asc` of the same release into one folder.
2. Import the release key and check the signature:

   ```sh
   curl -fsSL https://pkg.tesseratiling.app/tessera.gpg | gpg --import
   gpg --verify SHA256SUMS.asc SHA256SUMS
   ```

   If `gpg` does not report a good signature from the Tessera release key, stop. Do not install the file. Compare the key fingerprint with the fingerprint on [pkg.tesseratiling.app](https://pkg.tesseratiling.app/).
3. Check your file:

   ```sh
   sha256sum -c --ignore-missing SHA256SUMS
   ```

   On macOS, use `shasum -a 256 -c --ignore-missing SHA256SUMS`.

## Build from source

The source repository is `tessera-tiling/tessera-tiling`. You need Rust 1.100 or newer. On Linux, you need the development files of GTK 4.18, xkbcommon and D-Bus.

```sh
git clone https://github.com/tessera-tiling/tessera-tiling.git
cd tessera-tiling
git checkout 1.0.0-beta.4
cargo build -p tessera-app -p tessera-ui-plugin-gtk
TESSERA_UI_PLUGIN_DIR="$PWD/target/debug" target/debug/tessera
```

The GTK interface is a plugin file, `libtessera_ui_plugin_gtk.so`. The `tessera` program has no interface of its own. If you build only `tessera`, it reports that no interface is available. Tessera looks for the plugin in `TESSERA_UI_PLUGIN_DIR`. Without this variable, it looks in `/usr/lib/tessera`. Tessera refuses a plugin folder that other users or the group can write.

This command builds the free core. The build has no [[Tessera Pro|tessera-pro]] features, even with a license key. The release packages have them.

The source of the Pro features is in the folder `crates/tessera-pro/`. To build Tessera with the Pro features:

```sh
cargo build -p tessera-official -p tessera-worker -p tessera-ui-plugin-gtk
TESSERA_UI_PLUGIN_DIR="$PWD/target/debug" target/debug/tessera-official
```

`tessera-worker` builds the layout worker, which runs [[custom JavaScript layouts|custom-layouts]]. The Pro features still need a license key. This source is under the Elastic License 2.0. Build the combined program for your own use only, and do not pass it on. Read the [README of Tessera Pro](https://github.com/tessera-tiling/tessera-tiling/blob/beta/crates/tessera-pro/README.md) and [[Development|development]].

## Before the first start

Some systems need one more step:

- **GNOME (Wayland)**: Tessera needs its GNOME Shell extension. Click **Install…** in the welcome window, then log out and log in again. See [[GNOME (Wayland)|profile-gnome-wayland]].
- **KDE Plasma (Wayland)**: Tessera needs its KWin script. Click **Install…** in the welcome window. See [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]].
- **macOS**: give Tessera its permission. See [[macOS|profile-macos]].
- **XFCE (X11)** and **Windows 11**: no step is necessary.

## The first start

On a new installation, Tessera opens a welcome window. A picture compares free windows with the selected layout. Below it are five shortcuts to start with. No window moves before you answer.

- Click **Arrange my windows** to turn organization on.
- Click **Not now** to keep organization off. Tessera stays open. To turn organization on later, select **Arrange windows** in the [[tray menu|tray-and-hud]].

**Open Tessera when I log in** is selected at first. Clear it if you do not want this. Tessera applies it when you click one of the two buttons.

If a part is missing, for example the GNOME extension or the permission on macOS, the window names it. Its main button then helps you to add the part.

To go back to the original positions of the windows, select **Put my windows back** in the tray menu. If you already have a `tessera.yml`, the welcome window does not open.

```sh
tessera --preferences   # opens Preferences
tessera --autostart     # runs Tessera in the background
tessera --debug-info    # shows what Tessera sees. It changes nothing.
```

Only one Tessera runs in a session. If you start `tessera` again, Tessera does not start a second copy. To start Tessera at login, see [[Start at login|start-at-login]]. For problems, see [[FAQ|faq]].

## Uninstall

On GNOME and KDE Plasma, first remove the extension or the script. See [[GNOME (Wayland)|profile-gnome-wayland]] and [[KDE Plasma (Wayland)|profile-kde-plasma-wayland]].

Quit Tessera. Stop the user service if you use one. Then remove Tessera:

- **Debian or Ubuntu**: `sudo apt remove tessera tessera-ui-gtk tessera-ui-qt`
- **Fedora**: `sudo dnf remove tessera tessera-ui-gtk tessera-ui-qt`
- **Arch Linux**: `sudo pacman -Rns tessera-tiling-bin tessera-tiling-ui-gtk-bin tessera-tiling-ui-qt-bin`. Name only the packages that you installed.
- **Flatpak**: `flatpak uninstall app.tesseratiling.Tessera`
- **AppImage or tarball**: turn off **Start at login** and quit Tessera. Then delete the file or the extracted folder.
- **macOS**: turn off **Start at login** and quit Tessera. For Homebrew, run `brew uninstall --cask tessera`. Otherwise, move `Tessera.app` to the Trash. See [[macOS|profile-macos]].
- **Windows**: remove Tessera in **Settings > Apps > Installed apps**. For the portable `.zip`, delete the extracted folder. See [[Windows|profile-windows]].

Your configuration and your [[Tessera Pro|tessera-pro]] key stay on the computer. To release a seat, run `tessera license deactivate` before you uninstall.
