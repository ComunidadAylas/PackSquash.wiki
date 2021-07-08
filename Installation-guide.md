You can install PackSquash on a device you have control of. Alternatively, if your pack lives in a GitHub repository and you only want to integrate PackSquash in a GitHub Actions workflow, you may use [an alternative method](#on-a-github-actions-workflow).

# On your device

Before you begin, please note that **the pre-built executables available in this repository only work with these platforms**:

- **Windows** for x64 CPUs (64-bit PC edition).
- **Linux** for x64 and AArch64/ARM64 CPUs.
- **macOS** for Intel-based Macs (with a x64 CPU). Devices based on Apple Silicon, which use ARM CPUs, should be compatible via Rosetta 2 emulation.

However, macOS and Linux AArch64 support is limited to a best-effort: PackSquash is known to build successfully, and even passes all automated tests in the case of macOS, but those platforms lack hands-on testing on the computer of a repository maintainer. If you need support for other architectures (e.g. MIPS, 32-bit x86), operating systems (e.g. BSD variants, Android) or even less common standard C library implementations (e.g. musl) you will have to build PackSquash from source yourself. Fortunately, [Cargo](https://doc.rust-lang.org/cargo/index.html) should make this relatively easy if you have the know-how. If you think that your platform is relevant enough to be supported by PackSquash, feel free to submit a PR with GitHub Actions support for it.

After you have downloaded or built the appropriate executable depending on your platform, you should be warned that PackSquash needs GStreamer libraries to function, and those will very likely not be installed on your system. Therefore, **PackSquash may not work properly the first time you use it on your computer, showing errors that point to missing libraries when you launch it or when it tries to process audio files**. Once these libraries are installed properly, you should be able to run PackSquash fine from a terminal or command prompt no matter where it is located on your filesystem.

In order to install the needed GStreamer components and fix these errors, please follow the instructions below for your operating system.

## Windows
1. Download the 1.18.0 GStreamer runtime installer (MinGW) from its official source, [here](https://gstreamer.freedesktop.org/data/pkg/windows/1.18.0/mingw/gstreamer-1.0-mingw-x86_64-1.18.0.msi). If Windows tells you that it doesn't recognize the installer as a trusted application, and you aren't sure of what you should do, disregard the warning (you may need to click on a text labeled _More Information_ or similar) and execute it anyway. If you understand what a hash is and don't trust HTTPS to validate that you've received the intended installer, you can compare the SHA256 hash of the installer you downloaded with the [official](https://gstreamer.freedesktop.org/data/pkg/windows/1.18.0/mingw/gstreamer-1.0-mingw-x86_64-1.18.0.msi.sha256sum).
2. Run the installer, and select a **complete install** (this option installs libraries that PackSquash doesn't use, but it will definitely have you covered if a future version needs to use more libraries).
3. When the installation finishes, you will need to add the following text to the contents of your `Path` user variable, as it is:
```
%GSTREAMER_1_0_ROOT_MINGW_X86_64%bin
```
If you are not sure how to do that, please follow these instructions:
1. Open a Run prompt with the Windows key + R combination, and type `%windir%\System32\SystemPropertiesAdvanced.exe`. Then press Enter or click the accept button.
2. In the _System Properties_ window that has just opened, click the _Environment variables..._ button.
3. You should see a window with two lists: the top one is for user variables, and the other for system variables. Click the _Path_ variable (or _PATH_; the case may vary) in the user variables list, and then click the _Edit..._ button.
4. Now click on _New_ and add type the previously mentioned text.
5. Click the accept button in the three windows that we have just opened to save the changes, and you're done.

If you've installed GStreamer, double checked that you followed the above instructions to the letter and PackSquash still does not work, showing an error about missing DLLs, try moving the PackSquash executable to `%GSTREAMER_1_0_ROOT_MINGW_X86_64%bin` (usually `C:\gstreamer\1.0\mingw_x86_64\bin`), and launching it from there. **You may need administrator privileges to do this, so this is not the recommended fix. Use it only as a last resort if all else fails.**

## Linux
### Debian and Ubuntu (and probably most derivatives as well, like Linux Mint)
Run the following command as root:

```
# apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-good gstreamer1.0-plugins-bad
```

### Other distros
Install the GStreamer library package and essential plugins using your distribution package manager. If you're a user of a Linux distro that falls in this category, feel free to add a section to this page with concrete instructions for your distribution.

## macOS
Use [Homebrew](https://brew.sh) to install GStreamer packages, by running the following command:

```
$ brew install gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad
```

# On a GitHub Actions workflow

Please check out the [official PackSquash action](https://github.com/marketplace/actions/packsquash), which makes it much easier to squash your packs in this environment.