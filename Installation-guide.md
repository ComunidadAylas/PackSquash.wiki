Each PackSquash release is officially available for a plethora of platforms and is distributed in several ways. This document explains how to get started with PackSquash on any supported platform.

# Table of contents
- [🤔 Choosing a PackSquash distribution flavor](#-choosing-a-packsquash-distribution-flavor)
- [▶️ PackSquash GitHub action](#️-packsquash-github-action)
- [🪟 Windows installation](#-windows-installation)
- [🐧 Linux installation](#-linux-installation)
	- [Via APT packages](#via-apt-packages)
	- [Via the PackSquash AppImage](#via-the-packsquash-appimage)
- [🍎 macOS installation](#-macos-installation)
- [🔨 Building PackSquash from source](#-building-packsquash-from-source)
- [✨ Unstable PackSquash builds](#-unstable-packsquash-builds)

# 🤔 Choosing a PackSquash distribution flavor

Each PackSquash distribution is more suitable than others for a particular scenario. The following flowchart suggests how to decide the most convenient way to get and use a PackSquash release.

<p align="center"><img src="https://svgshare.com/i/fPC.svg" alt="PackSquash distribution flavor selection flowchart"></p>

# ▶️ PackSquash GitHub action

If your pack lives on a GitHub repository, [the official PackSquash action](https://github.com/marketplace/actions/packsquash) makes it easier and more convenient to validate, optimize and deploy your pack. You can set up any necessary repositories and workflows without leaving your web browser, too. Check out the previous link to start using the action.

# 🪟 Windows installation

Currently, for Windows platforms, PackSquash is distributed as an executable for x64 CPUs (64-bit PCs), which relies on an existing installation of the GStreamer libraries. Thus, if GStreamer was not previously installed, PackSquash will not execute correctly, showing errors pointing to missing libraries or when trying to process audio files.

The following steps describe how to get PackSquash, set up GStreamer, and start optimizing packs on a compatible Windows computer:

1. Download the pre-built executable for Windows from the [releases page](https://github.com/ComunidadAylas/PackSquash/releases).
2. Download the 1.20.1 GStreamer runtime installer (MinGW) from its official source, [here](https://gstreamer.freedesktop.org/data/pkg/windows/1.20.1/mingw/gstreamer-1.0-mingw-x86_64-1.20.1.msi). Disregard any Windows warnings about it not recognizing the installer as a trusted application. You may need to click on a text labeled _More Information_ or similar to execute it anyway. If you are not satisfied with disregarding that warning and have the know-how, you might want to check that the SHA256 hash of the installer you downloaded matches the [well-known one](https://gstreamer.freedesktop.org/data/pkg/windows/1.20.1/mingw/gstreamer-1.0-mingw-x86_64-1.20.1.msi.sha256sum).
3. Run the GStreamer installer. Select a **complete install** when prompted. This option installs libraries that PackSquash does not use, but it is more error and future-proof.
4. After the installation finishes, add the following text, exactly as it is, to the contents of your `Path` user variable:
```
%GSTREAMER_1_0_ROOT_MINGW_X86_64%bin
```
5. Now, you can run the executable you downloaded in step 1. **However, for the executable to actually do something useful with your pack, it is necessary to pass it some options, which are usually contained in a separate text file**. Please check out the [options file documentation](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files) for more details, which includes examples you can use as templates for your configuration.

If you are not sure how to do step 4, please follow these instructions:

1. Open a Run prompt with the Windows key + R combination, and type `%windir%\System32\SystemPropertiesAdvanced.exe`. Then press Enter or click the accept button.
2. In the _System Properties_ window that has just opened, click the _Environment variables..._ button.
3. You should see a window with two lists: the top one is for user variables, and the other for system variables. Click the _Path_ variable (or _PATH_; the case may vary) in the user variables list. Then click the _Edit..._ button.
4. Click on _New_ and type the appropriate content for the `Path` user variable, `%GSTREAMER_1_0_ROOT_MINGW_X86_64%bin`.
5. Click the accept button in the three windows opened in the previous steps to save the changes.

If you have installed GStreamer, double-checked the above instructions were followed to the letter, and PackSquash still does not work, showing an error about missing DLLs, try moving the PackSquash executable to `%GSTREAMER_1_0_ROOT_MINGW_X86_64%bin` (usually `C:\gstreamer\1.0\mingw_x86_64\bin`), and launching it from there. **You may need administrator privileges, so this is not the recommended fix. Use it only as a last resort if all else fails**.

# 🐧 Linux installation

On Linux, the official PackSquash binaries are available for x64 (64-bit PC) and AArch64/ARM64 CPU architectures. You may choose between the binary packages described below depending on the particular Linux userspace flavor you use and your needs.

## Via APT packages

APT packages are the recommended means of installing PackSquash on Debian-based GNU/Linux distros because they integrate with the operating system and its package management infrastructure, facilitating efficient installation, uninstallation, and updates. However, the PackSquash APT packages are distributed in a separate APT repository that must be added to the system list of package sources.

To add the PackSquash APT repository to the system list of package sources, run the following composite command as root, which you can copy and paste in a root shell:

```
mkdir -p /usr/local/share/keyrings && \
wget -O /usr/local/share/keyrings/packsquash.key https://comunidadaylas.github.io/PackSquash-apt-repo/public.key && \
echo 'deb [signed-by=/usr/local/share/keyrings/packsquash.key] https://comunidadaylas.github.io/PackSquash-apt-repo/debian stable main' > /etc/apt/sources.list.d/packsquash.list
```

After the previous command completes successfully, installing PackSquash is as easy as running the following commands as root. The APT package manager will take care of satisfying any dependencies:

```
# apt update
# apt install packsquash
```

If everything goes fine, then PackSquash can be run using the `packsquash` command. Otherwise, if some dependency can't be satisfied, check that you are not using a too old or incompatible distro. Currently, PackSquash APT packages target Debian Bullseye, so they work on any distro that is binary and package-compatible with it, such as:

- Debian Bullseye (11) itself and newer versions.
- Ubuntu Focal Fossa (20.04) and newer versions.
- Linux Mint Ulyana (20) and newer versions.
- Pop_OS! 20.04 and newer versions.
- Raspberry Pi OS 2021-10-30 (Bullseye-based) and newer versions.
- Armbian v20.02.2 and newer versions.
- Other distros based on a compatible version of the listed distros (Devuan, Kubuntu, Xubuntu, Lubuntu, Trisquel, Kali Linux...).

The `packsquash` command will read options from its standard input stream or, if a path to an options file was passed as a parameter, from that file. The [options file documentation](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files) describes the options format.

## Via the PackSquash AppImage

PackSquash is also distributed as an [AppImage](https://appimage.org/), a portable, self-contained, and single-file Linux application package format that can run on any modern Linux environment. No installation or system changes are required to use an AppImage. However, distro-native packages usually provide better system integration and greater storage space efficiency.

To start using PackSquash via this method, download the corresponding AppImage for your CPU architecture from the [releases page](https://github.com/ComunidadAylas/PackSquash/releases). Then make the file executable and run it:

```
$ chmod +x ./PackSquash-*.AppImage
$ ./PackSquash-*.AppImage
```

The last command should greet you with PackSquash output. The AppImage file effectively becomes the PackSquash executable, accepting the usual parameters and [options](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files). Any modern glibc-based distro with the FUSE library installed works right off the bat, irrespectively of package managers. Some compatible distros include:

- Arch Linux.
- Fedora and RedHat Enterprise Linux.
- Gentoo.
- openSUSE.

Environments not based on a modern GNU C library (glibc) version or with the FUSE library unavailable, such as Alpine Linux and Docker containers, will not be able to execute the AppImage out of the box, as those components are required for automatically mounting it. In such cases, it is still possible to extract the AppImage contents beforehand in a supported environment, copy them to the unsupported one, and then run the extracted PackSquash executable directly.

For more information about using AppImages, please refer to the ["Running AppImages" page of the AppImage documentation](https://docs.appimage.org/user-guide/run-appimages.html).

# 🍎 macOS installation

PackSquash distributes binaries for Intel-based (x64 CPU) macOS on a best-effort basis only, as this port lacks any regular hands-on testing by the head developer. However, some users and contributors reported that PackSquash runs well on older Intel-based Macs. Newer Macs based on Apple Silicon (ARM CPUs) should be compatible via Rosetta 2 emulation, but performance may be worse, and there might be unforeseen complications getting them to run PackSquash.

To try out PackSquash on macOS, please follow these steps:

1. Download the macOS executable from the [releases page](https://github.com/ComunidadAylas/PackSquash/releases).
2. Download the 1.20.1 GStreamer runtime package from its official source, [here](https://gstreamer.freedesktop.org/data/pkg/osx/1.20.1/gstreamer-1.0-1.20.1-universal.pkg).
3. Install the GStreamer package downloaded in the previous step. You can do that by clicking on it or running `installer` on a terminal:
```
$ sudo installer -pkg gstreamer-1.0-1.20.1-universal.pkg -target /
```
4. If all goes according to plan, you are ready to run PackSquash from a terminal. Remember that your user needs the execute permission on the file you downloaded in step 1 to run it. You can give that permission with the `chmod +x` command.

Like on the Windows and Linux versions, you will need to pass options to PackSquash to make it do something useful. How to do this is described in the [options files](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files) page.

# 🔨 Building PackSquash from source

Generating a PackSquash executable yourself for your system can be an adequate way to tailor it to your needs or get it running in an unsupported environment, but this is not for the fainthearted or unfamiliar with software development. The [contributing guidelines](https://github.com/ComunidadAylas/PackSquash/blob/master/CONTRIBUTING.md) explain the technologies used by the project and how to build it.

# ✨ Unstable PackSquash builds

As dictated by good software engineering practices, a CI service builds each revision of the PackSquash source code, generating the distribution artifacts for that revision. So, if you want to try out the latest PackSquash changes without waiting for a new release, you can go to the [GitHub Actions build workflow page](https://github.com/ComunidadAylas/PackSquash/actions/workflows/build.yml) and download distribution artifacts for any recent commit (you need to be logged in to GitHub to do so). These artifacts are drop-in replacements for those downloaded from the release page, so they have an identical installation procedure.

Please consider that the unstable PackSquash builds are so-called and not yet released for a reason: they may contain undocumented, untested, experimental, or breaking changes, unsuitable for production usage. However, they are great for trying out the latest features, checking if an issue was fixed, and giving feedback to developers.
