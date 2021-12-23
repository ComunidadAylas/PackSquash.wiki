You can install PackSquash on a device you have control of. The instructions to do so are detailed in the sections below.

Alternatively, if your pack lives in a GitHub repository, you can use [the official PackSquash action](https://github.com/marketplace/actions/packsquash), which makes it much easier to squash your packs in a GitHub Actions workflow environment.

# Prerrequisites
Before you begin, please note that **the pre-built executables and packages only work with these platforms**:

- **Windows** for x64 CPUs (64-bit PC).
- **Linux** for x64 and AArch64/ARM64 CPUs.
- **macOS** for Intel-based Macs (with a x64 CPU). Devices based on Apple Silicon, which use ARM CPUs, should be compatible via Rosetta 2 emulation.

Moreover, macOS and Linux AArch64 support is limited to a best-effort: PackSquash is known to build successfully, and even passes all automated tests in the case of macOS, but those platforms lack hands-on testing on the computer of a repository maintainer. If you need support for other architectures (e.g. MIPS, 32-bit x86), operating systems (e.g. BSD variants, Android) or even less common standard C library implementations (e.g. musl) you will have to build PackSquash from source yourself, and tests whether it works. Fortunately, [Cargo](https://doc.rust-lang.org/cargo/index.html) should make this relatively easy if you have the know-how. If you think that your platform is relevant enough to be supported by PackSquash, feel free to submit a PR with GitHub Actions support for it.

# Installation instructions

PackSquash needs GStreamer libraries to function, and those will very likely not be installed on your system. Therefore, **it may not work properly the first time you use it on your computer, showing errors that point to missing libraries when you launch it or when it tries to process audio files**. Once these libraries are installed properly, you should be able to run PackSquash fine no matter where it is located on your filesystem.

PackSquash also requires some explicit configuration to be done before it does anything, to know what pack to optimize and how. This is done via [options files](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files), which can be separate plain text files, written in programs like Notepad, or be directly fed into the PackSquash standard input stream.

In order to get PackSquash running, please follow the instructions below for your operating system.

## Windows

1. Download the pre-built executable for Windows from the [releases page](https://github.com/ComunidadAylas/PackSquash/releases) (or build one yourself, if you know what you are doing).
2. Download the 1.18.0 GStreamer runtime installer (MinGW) from its official source, [here](https://gstreamer.freedesktop.org/data/pkg/windows/1.18.4/mingw/gstreamer-1.0-mingw-x86_64-1.18.4.msi). If Windows tells you that it doesn't recognize the installer as a trusted application, and you aren't sure of what you should do, disregard the warning (you may need to click on a text labeled _More Information_ or similar) and execute it anyway. If you understand what a hash is and don't trust HTTPS to validate that you've received the intended installer, you can compare the SHA256 hash of the installer you downloaded with the [official](https://gstreamer.freedesktop.org/data/pkg/windows/1.18.4/mingw/gstreamer-1.0-mingw-x86_64-1.18.4.msi.sha256sum).
3. Run the installer. Make sure to select a **complete install** when prompted (this option installs libraries that PackSquash doesn't use, but it will definitely have you covered if a future version needs to use more libraries).
4. When the installation finishes, you will need to add the following text to the contents of your `Path` user variable, as it is:
```
%GSTREAMER_1_0_ROOT_MINGW_X86_64%bin
```
5. Now you can run the executable you downloaded on step 1. **However, for the executable to actually do something useful with your pack, it is necessary to pass it some options, which are usually contained in a separate text file**. Please check out the [options file documentation](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files) for more details, which includes examples you can use as templates for your own configuration.

If you are not sure how to do step 4, please follow these instructions:

1. Open a Run prompt with the Windows key + R key combination, and type `%windir%\System32\SystemPropertiesAdvanced.exe`. Then press Enter or click the accept button.
2. In the _System Properties_ window that has just opened, click the _Environment variables..._ button.
3. You should see a window with two lists: the top one is for user variables, and the other for system variables. Click the _Path_ variable (or _PATH_; the case may vary) in the user variables list, and then click the _Edit..._ button.
4. Now click on _New_ and type the previously mentioned text.
5. Click the accept button in the three windows that were just opened to save the changes.

If you've installed GStreamer, double checked that you followed the above instructions to the letter and PackSquash still does not work, showing an error about missing DLLs, try moving the PackSquash executable to `%GSTREAMER_1_0_ROOT_MINGW_X86_64%bin` (usually `C:\gstreamer\1.0\mingw_x86_64\bin`), and launching it from there. **You may need administrator privileges to do this, so this is not the recommended fix. Use it only as a last resort if all else fails.**

## Linux

### Debian, Ubuntu and probably most derivatives

The recommended way to get PackSquash in these distros is to use the official PackSquash APT repository, because integrating this repository with the package management infrastructure of your distro makes it easier to install PackSquash with whatever APT frontend you like most, set up its dependencies on GStreamer and system components correctly, and stay updated at your convenience.

To add the official PackSquash APT repository to the list of package sources of your system, run the following composite command as root, which you can copy and paste in a root shell:

```
mkdir -p /usr/local/share/keyrings && \
wget -O /usr/local/share/keyrings/packsquash.key https://comunidadaylas.github.io/PackSquash-apt-repo/public.key && \
echo 'deb [signed-by=/usr/local/share/keyrings/packsquash.key] https://comunidadaylas.github.io/PackSquash-apt-repo/debian stable main' > /etc/apt/sources.list.d/packsquash.list
```

After the previous command completes successfully, installing PackSquash and its dependencies should be as easy as running the following commands as root:

```
# apt update
# apt install packsquash
```

If everything goes fine, you can then run PackSquash by using the `packsquash` command.

Otherwise, if some dependency can't be satisfied, check that you are not using a distribution that is too old (PackSquash builds target the latest stable Debian release, and work on distros that ship newer, but compatible versions of packages), or has renamed some packages.

If the packages were renamed, or for some reason you don't want to use the APT repository, please proceed as if you were using [other distro](#other-distros).

### Other distros

1. Download the pre-built executable for Linux from the [releases page](https://github.com/ComunidadAylas/PackSquash/releases) (or build one yourself, if you know what you are doing).
2. Make sure that you have installed the packages PackSquash depends on. You can get the list of Debian/Ubuntu packages PackSquash depends on [here](https://raw.githubusercontent.com/ComunidadAylas/PackSquash-apt-repo/apt-repo/debian/dists/stable/main/binary-amd64/Packages) (look for the line that starts with `Depends`). You will likely need to search the names for the equivalent packages in your distribution.
3. Now you should be ready to run PackSquash. Remember that your user needs permission to run the PackSquash executable you downloaded in step 1 (you can give such permission with the `chmod +x (executable path)` command).

If you're a user of a Linux distro that falls in this category, feel free to add a section to this page with concrete instructions for your distribution.

## macOS
1. Download the pre-built executable for macOS from the [releases page](https://github.com/ComunidadAylas/PackSquash/releases) (or build one yourself, if you know what you are doing).
2. Use [Homebrew](https://brew.sh) to install GStreamer packages, by running the following command:
```
$ brew install gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad
```
3. Now you should be ready to run PackSquash from a terminal. Remember that your user needs permission to run the PackSquash executable you downloaded in step 1 (you can give such permission with the `chmod +x (executable path)` command).