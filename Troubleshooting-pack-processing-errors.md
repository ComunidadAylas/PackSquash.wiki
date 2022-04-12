PackSquash strives to be correct and robust, handling every pack as it should according to technical standards and conventions. However, that doesn't mean that errors can't occur while processing pack for various reasons. This wiki page describes pack processing errors that, while not being caused by a defect in PackSquash, may nonetheless happen to you, along with their meaning, probable causes, and possible solutions.

Of course, if you find an error that you believe to be common and is not in this list or a defect in how PackSquash deals with valid packs, please open an issue, so this list may be updated or the PackSquash bug fixed.

## Table of contents

- [Types and characteristics of pack processing errors](#types-and-characteristics-of-pack-processing-errors)
- [Common pack processing errors](#common-pack-processing-errors)
	- [`PNG decode error: invalid signature`](#png-decode-error-invalid-signature)
		- [Meaning](#meaning)
		- [Probable causes](#probable-causes)
		- [Possible solutions](#possible-solutions)
	- [`PNG decode error: invalid image width`](#png-decode-error-invalid-image-width)
	- [`PNG decode error: invalid image height`](#png-decode-error-invalid-image-height)
	- [`PNG decode error: image width exceeds user limit`](#png-decode-error-image-width-exceeds-user-limit)
	- [`PNG decode error: image height exceeds user limit`](#png-decode-error-image-height-exceeds-user-limit)
	- [`Invalid PNG: The texture width or height exceeds the configured maximum size`](#invalid-png-the-texture-width-or-height-exceeds-the-configured-maximum-size)
		- [Meaning](#meaning-1)
		- [Probable causes](#probable-causes-1)
		- [Possible solutions](#possible-solutions-1)
	- [`Pack processing error: Error while performing a ZIP file operation: ZIP file timestamp error: Invalid stick parity bit. Did the system ID or PackSquash build change?`](#pack-processing-error-error-while-performing-a-zip-file-operation-zip-file-timestamp-error-invalid-stick-parity-bit-did-the-system-id-or-packsquash-build-change)
		- [Meaning](#meaning-2)
		- [Probable causes](#probable-causes-2)
		- [Possible solutions](#possible-solutions-2)
	- [`GStreamer error message (more info with GST_DEBUG): Your GStreamer installation is missing a plug-in.`](#gstreamer-error-message-more-info-with-gst_debug-your-gstreamer-installation-is-missing-a-plug-in)
		- [Meaning](#meaning-3)
		- [Probable causes](#probable-causes-3)
		- [Possible solutions](#possible-solutions-3)
	- [`GStreamer error message (more info with GST_DEBUG): GStreamer error: negotiation problem.`](#gstreamer-error-message-more-info-with-gst_debug-gstreamer-error-negotiation-problem)
		- [Meaning](#meaning-4)
		- [Probable causes](#probable-causes-4)
		- [Possible solutions](#possible-solutions-4)
	- [`Invalid PNG: The file is smaller than expected. Is it invalid or corrupt?`](#invalid-png-the-file-is-smaller-than-expected-is-it-invalid-or-corrupt)
		- [Meaning](#meaning-5)
		- [Probable causes](#probable-causes-5)
		- [Possible solutions](#possible-solutions-5)
	- [`Pack processing error: Error while performing a ZIP file operation: I/O error: Access is denied. (os error 5)`](#pack-processing-error-error-while-performing-a-zip-file-operation-io-error-access-is-denied-os-error-5)
		- [Meaning](#meaning-6)
		- [Probable causes](#probable-causes-6)
		- [Possible solutions](#possible-solutions-6)

## Types and characteristics of pack processing errors

In recent PackSquash versions (from v0.3.0 onwards), there are two types of pack processing errors: those that occur while processing a pack file and those that occur while a pack file is not being processed (usually, when the result ZIP file is being generated). When such errors happen, PackSquash prints error messages to the standard error stream that start with an exclamation mark (!) and halts the generation of the pack ZIP file (otherwise, PackSquash would risk outputting a pack ZIP file in an inconsistent state).

When a pack file processing error happens, an error message like this is shown. Note the relative pack file path at the beginning, followed by a textual description of what went wrong when processing that file:

```
! assets/minecraft/textures/blocks/block.png: PNG decode error: invalid signature
```

The other type of pack processing errors output similar error messages, but they substitute the path shown above with a textual description of the phase where the error occurred.

## Common pack processing errors

### `PNG decode error: invalid signature`
#### Meaning
PackSquash couldn't find the signature bytes (i.e., data) that mark a PNG file as being encoded in the PNG format.

#### Probable causes
* The file is not an actual PNG image. For instance, the file could be a JPEG image, but with its extension changed to `.png`. Although many image viewers will automatically detect the image type and display it without problems, PackSquash and Minecraft are **only** able to deal with PNG files. You can check whether an image is encoded in PNG by opening it with a PNG file manipulation program, using a website like [checkfiletype.com](https://checkfiletype.com/), running the Unix `file` command on it, or any other method you prefer.
* If the file is indeed a PNG image, it is corrupt or encoded in a very unconventional way.

#### Possible solutions
* Re-export the image to PNG with a program that generates known-good PNG files.


### `PNG decode error: invalid image width`
### `PNG decode error: invalid image height`
### `PNG decode error: image width exceeds user limit`
### `PNG decode error: image height exceeds user limit`
### `Invalid PNG: The texture width or height exceeds the configured maximum size`
#### Meaning
A PNG image has a resolution too wide or high for PackSquash, according to the value of the [`maximum_width_and_height`](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files#maximum_width_and_height) option.

#### Probable causes
* The image exceeds the configured width and height limit.
* The image is corrupt.

#### Possible solutions
* Reduce the resolution of the affected image with a suitable image manipulation program so that its width and height fall under the limit. Minecraft avoids referencing raw pixel coordinates and offsets in resource pack files, but be careful to update files that do not and therefore might be sensitive to the resolution change, like a custom shader.
* Increase the value of the [`maximum_width_and_height`](https://github.com/ComunidadAylas/PackSquash/wiki/Options-files#maximum_width_and_height) option for the affected file. However, you should be aware that doing so has some drawbacks, including potentially making your pack not work on certain devices. Please read the documentation of the referenced option for more information.
* Check that other image manipulation programs can open the file. If not, restore a known-good backup of the file.


### `Pack processing error: Error while performing a ZIP file operation: ZIP file timestamp error: Invalid stick parity bit. Did the system ID or PackSquash build change?`
#### Meaning
The options allow PackSquash to reuse previously generated ZIP files, and while reading such a ZIP file to set up the cache, it found that some timestamp metadata it contains is invalid.

From PackSquash v0.3.1 onwards, this error can no longer happen because its cause is automatically corrected, after showing the following warning: `The previous ZIP file could not be read. It will not be used to speed up processing. Was the file last modified by PackSquash? Cause: ZIP file timestamp error: Invalid stick parity bit. Did the system ID or PackSquash build change?`.

#### Probable causes
* As the error message points out, maybe the system identifier was changed, or you have updated or downgraded PackSquash. Any of these circumstances may end up generating a different encryption key for the timestamp metadata, and this renders the timestamps unreadable. The system identifier may change if you use PackSquash in different environments or certain system changes are done. You can read the [system identifiers documentation](https://github.com/ComunidadAylas/PackSquash/wiki/Generated-ZIP-file-reuse-feature-design#system-identifiers) for more details.
* Some ZIP obfuscation options were changed, and those changes rendered the ZIP file unable to be read back as expected.
* The ZIP file has been modified by an external program, and the timestamp metadata can no longer be reliably used by PackSquash.

#### Possible solutions
* Make sure that the system identifier is kept constant across executions: do not optimize a pack with the same ZIP file across different devices, do not perform any action that may change the system identifier of your device, and discard any generated ZIP files if you update or downgrade PackSquash. If you need to use the same pack across different devices, you will need to set the `PACKSQUASH_SYSTEM_ID` environment variable to a fixed value on all of them, so they share the same system identifier, providing the PackSquash version is the same. Please read the [system identifiers documentation](https://github.com/ComunidadAylas/PackSquash/wiki/Generated-ZIP-file-reuse-feature-design#system-identifiers) for more details.
* If the ZIP file was modified by an external program, make sure it is no longer modified, and discard the ZIP file.
* Revert any modifications to the options that may have changed how the ZIP file is generated.
* Move, rename or delete the generated ZIP file, so PackSquash no longer can use it as a cache and will generate a ZIP file from scratch. This will not necessarily prevent this error from happening in the future, however. Changing the output ZIP file path to another value also has the same effect.
* Avoid using the cache feature by changing the appropriate options. This will trivially avoid this error, but the performance hit can be huge.
* Update PackSquash to v0.3.1 or newer. More recent PackSquash versions handle this error by themselves, ignoring the previous ZIP file.


### `GStreamer error message (more info with GST_DEBUG): Your GStreamer installation is missing a plug-in.`
#### Meaning
PackSquash tried to process an audio file using the GStreamer library, but the library notified that such operation could not continue due to missing installation components. As the error message points out, setting the [`GST_DEBUG` environment variable](https://gstreamer.freedesktop.org/documentation/gstreamer/running.html) to a suitable value enables verbose logging of the inner workings of GStreamer, which can be useful to exactly know what plugin is missing if you are savvy enough to interpret such logs.

#### Probable causes
* The GStreamer components (more precisely, plugins) that PackSquash requires were not correctly installed.

#### Possible solutions
* Reinstall GStreamer following the [installation guide](https://github.com/ComunidadAylas/PackSquash/wiki/Installation-guide). Make sure you follow the instructions to the letter, especially the steps related to GStreamer installation.


### `GStreamer error message (more info with GST_DEBUG): GStreamer error: negotiation problem.`
#### Meaning
The audio encoder used by PackSquash does not support the combination of channel count and sampling frequency an audio file is being transcoded to.

#### Probable causes
* An audio file is not Ogg Vorbis and was encoded with less common values for these parameters. Other audio formats might support less conventional values, but PackSquash has to convert them to Ogg Vorbis for Minecraft to read them.
* You have recently updated PackSquash to v0.3.1, and some audio files in your pack are encoded with less common values for these parameters. Since v0.3.1, PackSquash does not change the sampling frequency of audio files whose resampling frequency is bigger than their original sampling frequency to save space. Previously, audio files were always resampled to the specified frequency, and the error was rarer because few people changed the default resampling frequency, which is well-supported by the audio encoder for mono and stereo audio.

#### Possible solutions
* Change the sampling frequency of the audio file, and maybe the `sampling_frequency` option too, until you find a combination that works well for you. Frequencies closer to the 32-48 kHz range tend to work better.
* Upmix or downmix the audio by changing the `channels` option. Sometimes a sampling frequency is supported on stereo sounds but not on mono or vice versa. Upmixing or downmixing audio changes how Minecraft applies sound positioning effects, though.
* If the audio file is already Ogg Vorbis, disable the `transcode_ogg` option. However, this approach might negatively affect the file size of the generated ZIP file.


### `Invalid PNG: The file is smaller than expected. Is it invalid or corrupt?`
#### Meaning
A PNG file is corrupt or not fully standards-compliant, and PackSquash could not find or guarantee the absence of data it expected.

#### Probable causes
* The PNG file is internally corrupt and can't be opened by other PNG manipulation programs.
* There are trailing bytes at the end of the PNG file that are not part of the image data. This is a violation of the PNG format standard, which increases file sizes for no reason. Most PNG manipulation programs will ignore those extra bytes, but a few do not.

#### Possible solutions
* Re-export the image to PNG with a program that generates known-good PNG files.
* If you have the know-how, use tools like `pngcheck` and hexadecimal editors to fix the underlying cause directly. This is an advanced procedure that might corrupt the PNG file even more if done incorrectly.


### `Pack processing error: Error while performing a ZIP file operation: I/O error: Access is denied. (os error 5)`
#### Meaning
While writing the result ZIP file to the filesystem, a Windows API call returned a [`ERROR_ACCESS_DENIED` error code](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/18d8fbe8-a967-4f1c-ae50-99ca8e491d2d). The precise error message might change depending on the operating system version, regional configuration, and whether an external program is performing [DLL injection](https://en.wikipedia.org/wiki/DLL_injection) on the PackSquash process to [hook](https://en.wikipedia.org/wiki/Hooking) the API calls it uses (this is usually done by antivirus, DRM and anti-cheat software, and by malware).

On POSIX-like operating systems (for example, Linux and macOS) the equivalent error has a [different numeric code](https://github.com/torvalds/linux/blob/d999ade1cc86cd2951d41c11ea769cb4452c8811/include/uapi/asm-generic/errno-base.h#L17), and software that intrusively modifies the operation of other software is different and much less prevalent. On these platforms, the last components of the error message will be radically different.

#### Probable causes
* Your operating system user does not have enough permission in the folder where the output ZIP file would be to write and modify the folder itself and the files contained within it.
* External software is modifying the usual operation of the OS API calls used. As mentioned above, the most likely culprits are antivirus, DRM and anti-cheat software, and malware.

#### Possible solutions
* Make sure that your operating system user has enough permissions in the folder where you want to store the ZIP file generated by PackSquash.
* Repeatedly change the value of the output file path option to another folder until you find one that works.
* Remove any malware from your device.
* Temporarily disable or uninstall any antivirus, DRM, and/or anti-cheat software. If you manage to pinpoint the problem to a particular piece of external software, please contact its authors so they can fix this likely undesired effect of their hooks. Alternatively, you can also contact the PackSquash developers, so they can initiate the corresponding due process for you and at least document the problems with such software (but keep in mind that PackSquash will not fix other programs).
    - An user reported that a particular version of the Avast antivirus caused this error.