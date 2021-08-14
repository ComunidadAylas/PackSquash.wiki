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