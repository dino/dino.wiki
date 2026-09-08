> [!WARNING]
> **Dino on macOS is not officially supported yet** and
> building and installing it is not streamlined. This
> should change in the future. Dino *should* work and
> build fine for the most part but you may encounter issues.

# Building
The following instructions assume you are familiar with running commands in the terminal. If you aren't, it can be opened by searching “Terminal” in the Launchpad (F4) or Spotlight Search (⌘ + Space) on your Mac.

## Grabbing dependencies
You will need Xcode's command line tools and Homebrew, and some Homebrew formulae:
```sh
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
brew install adwaita-icon-theme gpgme icu4c libgpg-error libgee libsoup@2 cmake vala qrencode libxml2 gspell gst-plugins-base libomemo-c libcanberra gstreamer libadwaita
brew link icu4c --force # Needed for dino to find icu4c properly
```
Ensure you have ample storage space as these dependencies are fairly large. You can omit the first two commands if you have already installed Xcode's command line tools and Homebrew.

## Getting dino
You will need to clone the dino repository using `git clone` and then change your working directory to it:
```sh
git clone https://github.com/dino/dino.git
cd dino
```

## Installing dino
Configure dino's build process with `meson`:
```sh
# Needed for dino to find libomemo properly
export LDFLAGS="-L/opt/homebrew/lib $LDFLAGS"
export CFLAGS="-I/opt/homebrew/opt/libomemo-c/include $CFLAGS"
meson setup build              \
    -Dplugin-rtp-h264=enabled  \
    -Dplugin-rtp-vaapi=enabled \
    -Dplugin-rtp-vp9=enabled   \
    -Dplugin-rtp-msdk=enabled  \
    -Dplugin-omemo=enabled
```
Then, build and install dino with `meson`:
```sh
sudo meson install -C build
```

## Usage and updates
**You can now run dino by simply typing and running `dino` in a terminal.** At this time, there is no .app bundle for dino and you will have to run it through the terminal.

As for updating dino, you can `cd` into wherever you have cloned dino into. For example, if you ran `git clone` without changing the working directory, it will *most likely* be in your home directory:
```sh
cd ~/dino
git pull
sudo meson install -C build
```

## Known issues
If you have any issues with dino, you should [make an issue](https://github.com/dino/dino/issues).
* Encryption is not functional ([#1782](https://github.com/dino/dino/issues/1782))

<br>

## Installing with homebrew (Advanced)

You can also install dino through brew via `brew install ./dino.rb` with the following `dino.rb`:

<details>
<summary>dino.rb</summary>

```rb
class Dino < Formula
  desc "Dino is a modern XMPP client"
  homepage "https://dino.im"
  url "https://github.com/dino/dino.git"
  version "latest"

  depends_on "meson" => :build
  depends_on "ninja" => :build
  depends_on "adwaita-icon-theme"
  depends_on "libadwaita"
  depends_on "libomemo-c"
  depends_on "glib"
  depends_on "glib-networking"
  depends_on "gpgme"
  depends_on "icu4c"
  depends_on "libgpg-error"
  depends_on "libgcrypt"
  depends_on "gtk+3"
  depends_on "gtk4"
  depends_on "libgee"
  depends_on "libsoup"
  depends_on "libsoup@2"
  depends_on "sqlite"
  depends_on "cmake"
  depends_on "gettext"
  depends_on "ninja"
  depends_on "vala"
  depends_on "qrencode"
  depends_on "libxml2"
  depends_on "gspell"
  depends_on "gst-plugins-base"
  depends_on "srtp"
  depends_on "libnice"
  depends_on "zsh"

  def install
      system "meson", "setup", "build"
      system "meson", "compile", "-C", "build"
      # Required for running
      lib.install "build/libdino/libdino.0.dylib"
      lib.install "build/qlite/libqlite.0.dylib"
      lib.install "build/xmpp-vala/libxmpp-vala.0.dylib"
      lib.install "build/crypto-vala/libcrypto-vala.0.dylib"

      # Installed to be sure, might not be needed
      lib.install "build/crypto-vala/libcrypto-vala.dylib"
      lib.install "build/xmpp-vala/libxmpp-vala.dylib"
      lib.install "build/plugins/openpgp/openpgp.dylib"
      lib.install "build/plugins/ice/ice.dylib"
      lib.install "build/plugins/http-files/http-files.dylib"
      lib.install "build/plugins/rtp/rtp.dylib"
      lib.install "build/libdino/libdino.dylib"
      lib.install "build/qlite/libqlite.dylib"

      bin.install "build/main/dino"
  end

  test do
    system "#{bin}/dino", "--version"
  end
end
```

</details>

However, installing it this way will not give you updates, and it is far from ideal. A proper homebrew cask isn't available at this time which will hopefully change at some point.

## Developer notes
Guides to run virtualized macOS:
- VirtualBox: https://github.com/myspaghetti/macos-guest-virtualbox
- KVM/QEMU/libvirt: https://github.com/foxlet/macOS-Simple-KVM