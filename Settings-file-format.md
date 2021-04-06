The settings files accepted by PackSquash are [TOML v0.5.0](https://toml.io/en/v0.5.0) documents that contain specific [keys](https://toml.io/en/v0.5.0#keys) and [tables](https://toml.io/en/v0.5.0#table). TOML is meant to be easy for humans to read and easy for programs to parse. It shares some similarities with the more well-known format INI, but TOML has an authoritative specification and is more expressive.

The only required element in a settings file is [resource_pack_directory](https://github.com/ComunidadAylas/PackSquash/wiki/Settings-file-format#resource_pack_directory). The next sections cover all the settings you can customize.

If this is too dense for you, or you aren't sure about how does some setting work, you may find the [examples](https://github.com/ComunidadAylas/PackSquash/wiki/Settings-file-format#full-examples) at the end of this document useful.

## General settings
General settings ([key and value pairs](https://toml.io/en/v0.5.0#keyvalue-pair)) that affect global PackSquash operation are put outside of any table (i.e. before any table begins). Currently, PackSquash accepts the following general options:

### resource_pack_directory
**Type**: [String](https://toml.io/en/v0.5.0#string)

**Default value**: none (**required**)

The absolute or relative path to the resource pack directory that will be compressed. If your path contains quotations, backslashes and other special characters defined by the TOML specification, you will need to escape them.

Example:

```toml
resource_pack_directory = "C:\\path\\to\\resource\\pack"
```

### skip_pack_icon
**Type**: [Boolean](https://toml.io/en/v0.5.0#boolean)

**Default value**: `false`

If true, the `pack.png` file that contains the resource pack icon will not be included in the result ZIP file. As of Minecraft 1.16.3, the icon of server resource packs is not displayed, so this optimization does not have any drawbacks in this case.

Example:

```toml
skip_pack_icon = true
```

### strict_zip_spec_compliance
**Type**: [Boolean](https://toml.io/en/v0.5.0#boolean)

**Default value**: `true`

If false, PackSquash will generate ZIP files that, while readable as normal by the current Minecraft resource pack ZIP file parser and not outright forbidden by the ZIP specification, are rather unconventional and may be rejected by some programs.

Currently, the effects of disabling this setting are obfuscating some metadata in a way that intentionally confuses WinRAR, 7-Zip and other common extraction programs, with the expectation of slowing down casual ripping attempts and very slightly improve compressibility of the ZIP file. In the future, this setting may also allow improving how duplicate files are compressed.

Example:

```toml
strict_zip_spec_compliance = false
```

### compress_already_compressed_files
**Type**: [Boolean](https://toml.io/en/v0.5.0#boolean)

**Default value**: `false`

If true, PackSquash will try to recompress files that are already compressed by design when adding them to the result ZIP file. The default behavior is not doing this, because this usually wastes both in-game loading time and PackSquash processing time when compared to the marginal savings achieved. Currently, the "already compressed by design" file formats that PackSquash generates are OGG and PNG.

Example:

```toml
compress_already_compressed_files = true
```

### ignore_system_and_hidden_files
**Type**: [Boolean](https://toml.io/en/v0.5.0#boolean)

**Default value**: `true`

If true, PackSquash will skip and not print progress messages for system (i.e. clearly not for use with Minecraft) and hidden (i.e. whose name starts with a dot) files and folders. If false, PackSquash will try to process those files and folders anyway, skipping them from the result ZIP file with a message if they do not match a recognized resource pack file type.

Example:

```toml
ignore_system_and_hidden_files = false
```

### allowed_mods
**Type**: [Array](https://toml.io/en/v0.5.0#array) of [String](https://toml.io/en/v0.5.0#string)

**Default value**: `[]` (empty array)

The list of Minecraft modifications for which PackSquash should process the files they add on resource packs, instead of just treat them as unknown "junk" files and discard them. By default, because the allowed mods array is empty, no files added by modifications will be stored in the output ZIP file. The following modifications are supported:

* `OptiFine`: adds `.properties` files. From version 0.3.0 onwards, it also adds `.jpm` and `.jem` for proper Custom Entity Models support.

Example:

```toml
allowed_mods = ["OptiFine"]
```

### threads
**Type**: [Integer](https://toml.io/en/v0.5.0#integer)

**Default value**: number of available physical CPU threads

The maximum number of concurrent threads that PackSquash will use to process the resource pack files. Higher numbers can spawn more threads, so if your computer has enough physical CPU threads, several files can be processed at once, improving the speed substantially. However, you might want to use a lower number of threads due to memory, power consumption or CPU time limitation concerns. This number is tentative, meaning that PackSquash or a library it uses might spawn extra threads for internal purposes.

Example:

```toml
threads = 1
```

### output_file_path
**Type**: [String](https://toml.io/en/v0.5.0#string)

**Default value**: `resource_pack.zip`

The absolute or relative path to the ZIP file that PackSquash will generate. By default a file named `resource_pack.zip` is generated on the current working directory, which normally is the directory PackSquash was launched from.

Example:

```toml
output_file_path = "C:\\path\\to\\result\\resource\\pack\\zip\\file"
```

### output_file_spooling_buffer_size
**Type**: [Integer](https://toml.io/en/v0.5.0#integer)

**Default value**: half of the available main memory reported by the operating system

**Available since version**: `0.3.0`

The size of the in-memory buffer that holds the generated output file, in MiB. Ideally, this buffer allows generating the output file with the least amount of disk operations possible, which normally are slower than working with main memory. However, if the output file grows bigger than this buffer, its contents will be rolled over to disk, and any successive operations in the buffer will be done on the disk. This avoids out of memory conditions, so that PackSquash can execute even under high memory pressure, at the cost of performance. The default value is meant to be an educated guess of the optimum value, taking into account the installed physical memory (RAM), the size of the pagination file or swap, the amount of memory currently used by other applications and that other applications may spawn or increase their memory demands while PackSquash executes.

If you run into out of memory errors while executing PackSquash, try decrementing this value to be able to use PackSquash. Conversely, if you observe that PackSquash disk usage suddenly rises notably and have enough available memory to spare, try incrementing this value for maximum performance. Older versions of PackSquash used a constant 64 MiB buffer, which should be a conservative amount nowadays for plenty of devices.

Example:

```toml
output_file_spooling_buffer_size = 64
```

## Per-file settings
PackSquash supports customizing how several resource pack file types are compressed, in a per-file basis, via [tables](https://toml.io/en/v0.5.0#table). Tables represent a group of settings that are applied to files whose relative path matches a [extended glob pattern syntax](https://docs.rs/globset/0.4.5/globset/#syntax) contained in the table name.

For matching, the path component separator is normalized to a forward slash (/), so the configuration files are operating system agnostic. Also, the `*` and `?` metacharacters can never match a path separator, and backslash escaping is disabled.

For example, you can match any files inside a "music" or "ambience" folder that have a non empty name and an audio file extension with the following pattern:

```glob
**/{music,ambience}/?*.{og[ga],mp3,wav,flac}
```

Another example that matches the same files as before, but only when they are in the "music" or "ambience" folders of a Minecraft resource pack assets folder is:

```glob
assets/*/sounds/{music,ambience}/?*.{og[ga],mp3,wav,flac}
```

Keep in mind that, if your pattern contains a dot, or characters that are not ASCII letters, ASCII digits, underscores, and dashes (A-Za-z0-9_-), you will need to put them in a string (i.e. between quotations) when specifying the table name in the settings file.

Of course, different file types require different settings. PackSquash will detect on the fly the file type the configuration you write is intended for. If several patterns match a single file, PackSquash will use the first one that customizes settings appropriate for the file type, and if no pattern is appropriate or no pattern matches, use default settings. There is a list of settings you can change per file type below.

### Audio files
You can customize how PackSquash transcodes the audio files of a resource pack with the following [key and value pairs](https://toml.io/en/v0.5.0#keyvalue-pair).

#### transcode_ogg
**Type**: [Boolean](https://toml.io/en/v0.5.0#boolean)

**Default value**: `true`

When true, OGG files will be reencoded again, to apply resampling, channel mixing, pitch shifting and bitrate reduction, which may degrade their quality, but normally saves significant space. If you change this setting, OGG files will be passed through to the result ZIP file, without any reencoding or modification. Non-OGG audio files will be reencoded no matter the value of this setting.

Example:

```toml
transcode_ogg = false
```

#### channels
**Type**: [Integer](https://toml.io/en/v0.5.0#integer)

**Default value**: number of channels of the input audio stream (before version 0.3.0: `1`)

Specifies the number of audio channels that the processed audio file will have in the result ZIP file. Values different to 1 (mono) or 2 (stereo) make little sense to use with current versions of Minecraft. As per [MC-146721](https://bugs.mojang.com/browse/MC-146721), Minecraft treats mono and stereo sounds differently when it comes to computing positional sound effects, so even though mono sounds are more space-efficient (because they contain half the samples), downmixing stereo sounds to mono or upmixing mono sounds to stereo has side effects.

Versions before 0.3.0 downmixed all sounds to mono by default, because it was thought that the space savings were significant enough to outweigh the side effects. However, further insights on the Vorbis codec used by PackSquash changed that perception, due to the high efficiency that [joint encoding](https://en.wikipedia.org/wiki/Joint_encoding) normally has, and it was decided that, following the [principle of least astonishment](https://en.wikipedia.org/wiki/Principle_of_least_astonishment), no channel mixing should be done by default. Nevertheless, this setting remains useful when extreme space savings are pursued, or the the side effects of this change are desired.

Example:

```toml
channels = 1
```

#### sampling_frequency
**Type**: [Integer](https://toml.io/en/v0.5.0#integer)

**Default value**: `32000`

Specifies the sampling frequency (i.e. number of samples per second) to which the input audio file will be resampled, in Hertz (Hz). As per the Nyquist-Shannon theorem, for a given sampling frequency of 𝑥 Hz only frequencies up to 𝑥 ÷ 2 Hz can be recreated without aliasing artifacts. Human speech typically employs frequencies up to 6 kHz, so a sampling frequency of 12 kHz saves space while still providing acceptable audio quality. However, other sounds (e.g. music) have a broader frequency spectrum, which goes up to 20 kHz (generally accepted upper limit of the human hearing range). Therefore, in any case, a frequency greater than 40 kHz (or 44.1 kHz, due to technical reasons) is wasteful for encoding audio that is going to be heard by humans and is not meant to be edited any further. The default value, 32000 Hz, is meant to sound faithful to original sounds that have a wide frequency spectrum while still providing significant savings, and to also sound vanilla-like (vanilla sounds are also sampled at 32 kHz).

Example:

```toml
sampling_frequency = 12000
```

#### target_pitch
**Type**: [Float](https://toml.io/en/v0.5.0#float) (decimal number)

**Default value**: `1.0`

**Available since version**: `0.2.1`

Sets the in-game pitch shift coefficient that will result in the audio being played back at the original speed, affecting the perceived pitch and tempo. This coefficient is specified as an argument to the [`playsound`](https://minecraft.gamepedia.com/Commands/playsound#Arguments) command and in other places where Minecraft accepts a pitch modifier number. For values smaller than 1, the audio stored in the resource pack ZIP will be sped up, so it has less duration and the generated file is smaller. Conversely, for values larger than 1, the audio file will be slowed down, be longer and thus bigger. A value that is exactly one does not modify the audio.

Changing the sampling frequency is a better way to save space than using this setting, and the effect on audio quality and file size that this setting has is similar to lowering or increasing the sampling rate by the same factor. However, because this setting requires the playback to be pitch shifted to sound at the original speed, the value of this setting can be used as a shared secret, which can slown down ripping attempts. Nevertheless, the offered protection is weak: there is a theoretical maximum of 2<sup>30</sup> keys (i.e. 32-bit IEEE 754 floating point numbers in (0, 2], the interval accepted by Minecraft), which by itself is not difficult to brute force, and further practical considerations reduce the key space significantly. Also, for people who have the know-how, it is not difficult to get the exact value used and bypass the brute forcing directly.

Example:

```toml
target_pitch = 0.5
```

#### minimum_bitrate
**Type**: [Integer](https://toml.io/en/v0.5.0#integer)

**Default value**: `40000`

Specifies the minimum bits per second (bps or bit/s) that the OGG encoder will try to use to represent the audio signal. Higher values mean higher quality, but also bigger size.

Example:

```toml
minimum_bitrate = 32000
```

#### maximum_bitrate
**Type**: [Integer](https://toml.io/en/v0.5.0#integer)

**Default value**: `96000`

Specifies the maximum bits per second (bps or bit/s) that the OGG encoder will try to use to represent the audio signal. Higher values mean higher quality, but also bigger size. The default value, 96 kbit/s, is a [somewhat common optimistic threshold](https://news.ycombinator.com/item?id=16262530) for [transparent quality](https://en.wikipedia.org/wiki/Transparency_(data_compression)).

Example:

```toml
maximum_bitrate = 48000
```

### PNG files
You can customize how PackSquash transcodes the PNG files of a resource pack with the following [key and value pairs](https://toml.io/en/v0.5.0#keyvalue-pair).

#### quantize_image
**Type**: [Boolean](https://toml.io/en/v0.5.0#boolean)

**Default value**: `true`

When true, [libimagequant](https://pngquant.org/lib/) will perform palette quantization on PNG images to reduce the number of different colors to a maximum of 256, in order to save space. This will be a lossy process if the input image has more than 256 colors. Note that this setting has no effect in textures that are 16x16 pixels or less (as they have at most 256 different colors). Due to the use of dithering and a palette specific to the input image, quality will normally be very good even when textures are big and have plenty of color variety.

Example:

```toml
quantize_image = false
```

## Full examples
This is a complete example settings file that can be used with PackSquash.

```
# PackSquash settings for a resource pack. Some settings are changed
# just for the sake of doing so and may not be what you want
# (normally you don't want to change the number of threads, for instance)

# Lines that start with # are comments, and PackSquash ignores them.
# You can also start a comment in the middle of a line with #, that
# spans until the end of the line

resource_pack_directory = "C:\\path\\to\\resource\\pack"
skip_pack_icon = true
strict_zip_spec_compliance = false
compress_already_compressed_files = true
ignore_system_and_hidden_files = false
allowed_mods = ["OptiFine"]
threads = 1
output_file_path = "C:\\path\\to\\result\\resource\\pack\\zip\\file"
output_file_spooling_buffer_size = 64

["assets/*/sounds/{music,ambience}/?*.{og[ga],mp3,wav,flac}"]
transcode_ogg = false
channels = 1
sampling_frequency = 12000
minimum_bitrate = 32000
maximum_bitrate = 48000

["**/*.png"]
quantize_image = false
```

This is a the minimal valid settings file. It only specifies the resource pack directory, and leaves the rest of settings set to their defaults.

```
resource_pack_directory = "C:\\path\\to\\resource\\pack"
```