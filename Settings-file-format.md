The settings files accepted by PackSquash are [TOML v0.5.0](https://toml.io/en/v0.5.0) documents that contain specific [keys](https://toml.io/en/v0.5.0#keys) and [tables](https://toml.io/en/v0.5.0#table). TOML is meant to be easy for humans to write and shares some similarities with the more well-known format INI, with the advantages that TOML has an authoritative specification and is more expressive.

The only required element in a PackSquash configuration file is [resource_pack_directory](https://github.com/ComunidadAylas/PackSquash/wiki/Settings-file-format#resource_pack_directory). Unless otherwise noted, the rest of settings are optional, and if not specified PackSquash will use default values, which should be fine for most cases.

## General settings
General settings ([key and value pairs](https://toml.io/en/v0.5.0#keyvalue-pair)) that affect global PackSquash operation are put outside of any table (i.e. before any table begins). Currently, PackSquash accepts the following general options:

#### resource_pack_directory
##### Type: [String](https://toml.io/en/v0.5.0#string)
##### Default value: none (required)

The absolute or relative path to the resource pack directory that will be compressed. If your path contains quotations, backslashes and other special characters defined by the TOML specification, you will need to escape them.

Example:

```toml
resource_pack_directory = "C:\\path\\to\\resource\\pack"
```

#### skip_pack_icon
##### Type: [Boolean](https://toml.io/en/v0.5.0#boolean)
##### Default value: `false`

If true, the `pack.png` file that contains the resource pack icon will not be included in the result ZIP file. As of Minecraft 1.16.3, the icon of server resource packs is not displayed, so this optimization does not have any drawbacks in this case.

Example:

```toml
skip_pack_icon = true
```

#### strict_zip_spec_compliance
##### Type: [Boolean](https://toml.io/en/v0.5.0#boolean)
##### Default value: `true`

If false, PackSquash will generate ZIP files that, while readable as normal by the current Minecraft resource pack ZIP file parser and not outright forbidden by the ZIP specification, are rather unconventional and may be rejected by some programs.

Currently, the effects of disabling this setting are obfuscating some metadata in a way that intentionally confuses WinRAR, 7-Zip and other common extraction programs, with the expectation of slowing down casual ripping attempts and very slightly improve compressibility of the ZIP file. In the future, this might be used to improve how duplicate files are compressed.

Example:

```toml
strict_zip_spec_compliance = false
```

#### compress_already_compressed_files
##### Type: [Boolean](https://toml.io/en/v0.5.0#boolean)
##### Default value: `false`

If true, PackSquash will try to recompress files that are already compressed by design when adding them to the result ZIP file. The default behavior is not doing this, because this usually wastes both in-game loading time and PackSquash processing time when compared to the marginal savings achieved. Currently, the "already compressed by design" file formats that PackSquash generates are OGG and PNG.

Example:

```toml
compress_already_compressed_files = true
```

#### ignore_system_and_hidden_files
##### Type: [Boolean](https://toml.io/en/v0.5.0#boolean)
##### Default value: `true`

If false, PackSquash will skip and not print progress messages for system (i.e. clearly not for use with Minecraft) and hidden (i.e. whose name starts with a dot) files and folders. If disabled, PackSquash will try to process them anyway, skipping them from the result ZIP file with a message if they do not match a recognized resource pack file type.

Example:

```toml
ignore_system_and_hidden_files = false
```

#### allowed_mods
##### Type: [Array](https://toml.io/en/v0.5.0#array) of [String](https://toml.io/en/v0.5.0#string)
##### Default value: `[]` (empty array)

The list of Minecraft modifications for which PackSquash should process the files they add on resource packs, instead of just treat them as unknown "junk" files and discard them. By default, because the allowed mods array is empty, no files added by modifications will be stored in the output ZIP file. The following modifications are supported:

* `OptiFine`: adds `.properties` files

Example:

```toml
allowed_mods = ["OptiFine"]
```

#### threads
##### Type: [Integer](https://toml.io/en/v0.5.0#integer)
##### Default value: system dependent

The maximum number of concurrent threads that PackSquash will use to process the resource pack files. Higher numbers can spawn more threads, so if your computer has enough physical CPU threads, several files can be processed at once, improving the speed substantially. However, you might want to use a lower number of threads due to memory or power consumption concerns. By default PackSquash uses as many threads as physical CPU threads.

Example:

```toml
threads = 1
```

#### output_file_path
##### Type: [String](https://toml.io/en/v0.5.0#string)
##### Default value: `resource_pack.zip`

The absolute or relative path to the ZIP file that PackSquash will generate. By default a file named `resource_pack.zip` is generated on the current working directory, which normally is the directory PackSquash was launched from.

Example:

```toml
output_file_path = "C:\\path\\to\\result\\resource\\pack\\zip\\file"
```