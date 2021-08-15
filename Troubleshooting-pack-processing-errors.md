PackSquash strives to be correct and robust, handling every pack as it should according to technical standards and conventions. However, that doesn't mean that errors can't occur while processing pack files due to various reasons. This wiki page lists pack processing errors that, while not being caused by a defect in PackSquash, may nonetheless happen to you, along with their meaning, probable causes and possible solutions.

When a pack file processing error happens, recent PackSquash versions (from v0.3.0 onwards) print a error message to the standard error stream that starts with an exclamation mark (!), in the following format, and halt the generation of the pack ZIP file with another error message (otherwise, if it did not halt, there would be missing assets that may break your pack):

```
! assets/minecraft/textures/blocks/block.png: PNG decode error: invalid signature
```

Of course, if you have found an error that you believe that may be common and is not in this list, or a defect in how PackSquash deals with valid packs, please open an issue so this list may be updated, or the PackSquash bug fixed.

## `PNG decode error: invalid signature`
### Meaning
PackSquash couldn't find the signature bytes (i.e. data) that mark a PNG file as being encoded in the PNG format.

### Probable causes
* The file is not an actual PNG image. For instance, the file could be a JPEG image, but with its extension changed to `.png`. Although many image viewers will automatically detect the image type and display it without problems, PackSquash and Minecraft are **only** able to deal with PNG files. You can check whether an image is encoded in PNG by opening it with a PNG file manipulation program, using a website like [checkfiletype.com](https://checkfiletype.com/), running the Unix `file` command on it, or any other method you prefer.
* If the file is indeed a PNG image, it is corrupt, or encoded in a very unconventional way.

### Possible solutions
* Re-export the image to PNG with a program that generates known-good PNG files.


## `Pack processing error: Error while performing a ZIP file operation: ZIP file timestamp error: Invalid stick parity bit. Did the system ID or PackSquash build change?`
### Meaning
The options allow PackSquash to reuse previously generated ZIP files, and while reading such a ZIP file to set up the cache it found that the some timestamp metadata it contains is invalid.

### Probable causes
* As the error message points out, maybe the system identifier was changed, or you have updated or downgraded PackSquash. Any of these circumstances may end up generating a different encryption key for the timestamp metadata, and this renders the timestamps unreadable. The system identifier may change if you use PackSquash in different environments, or certain system changes are done. You can read the [system identifiers documentation](https://github.com/ComunidadAylas/PackSquash/wiki/Generated-ZIP-file-reuse-feature-design#system-identifiers) for more details.
* Some ZIP obfuscation options were changed, and those changes rendered the ZIP file unable to be read back as expected.
* The ZIP file has been modified by an external program, and the timestamp metadata can no longer be reliably used by PackSquash.

### Possible solutions
* Make sure that the system identifier is kept constant across executions: do not optimize a pack with the same ZIP file across different devices, do not perform any action that may change the system identifier of your device, and discard any generated ZIP files if you update or downgrade PackSquash. If you need to use the same pack across different devices, you will need to set the `PACKSQUASH_SYSTEM_ID` environment variable to a fixed value on all of them, so they share the same system identifier, providing the PackSquash version is the same. Please read the [system identifiers documentation](https://github.com/ComunidadAylas/PackSquash/wiki/Generated-ZIP-file-reuse-feature-design#system-identifiers) for more details.
* If the ZIP file was modified by an external program, make sure it is no longer modified, and discard the ZIP file.
* Revert any modifications to the options that may have changed how the ZIP file is generated.
* Move, rename or delete the generated ZIP file, so PackSquash no longer can use it as a cache and will generate a ZIP file from scratch. This will not necessarily prevent this error from happening in the future, however. Changing the output ZIP file path to another value also has the same effect.
* Avoid using the cache feature, by changing the appropriate options. This will trivially avoid this error, but the performance hit can be huge.