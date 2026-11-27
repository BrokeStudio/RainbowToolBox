# File System Explorer

The File System Explorer creates, mounts and modifies RNBWFS images used to represent Rainbow storage devices during development and emulation.

It is available from both the graphical application and the command-line interface.

Images conventionally use `.esp.fs` for ESP flash content and `.sd.fs` for SD card content. The target is stored in the image header; it is not inferred from the file name.

## Graphical interface

The graphical explorer can:

- create and mount RNBWFS images
- add files and create folders
- rename, move and remove entries
- inspect file contents with the hexadecimal viewer
- extract files to the host file system
- save modified images safely

When creating an image, choose ESP flash or SD card from the **Create drive** submenu before selecting its destination file.

Mounted drives display their target as **Drive (ESP)** or **Drive (SD)**. If an existing destination is selected during creation, the graphical file browser asks for confirmation before replacing it. An image that is already mounted cannot be replaced.

RNBWFS images can also be mounted by dropping them on the application while the File System Explorer is selected.

## Command-line interface

The `filesystem` command is also available through the shorter `fs` alias:

```console
RainbowToolbox fs create <image.fs> --target <esp|sd>
RainbowToolbox fs list <image.fs>
RainbowToolbox fs add <image.fs> <source-file> [internal-path]
RainbowToolbox fs mkdir <image.fs> <internal-path>
RainbowToolbox fs extract <image.fs> <internal-file> [-o <destination>]
RainbowToolbox fs remove <image.fs> <internal-path> [--recursive]
RainbowToolbox fs validate <image.fs>
```

Run the following command for the complete generated help:

```console
RainbowToolbox fs --help
```

### Create an image

```console
RainbowToolbox fs create game.esp.fs --target esp
```

The target is mandatory and selects either the ESP flash or SD card file system. For example, create an SD card image with:

```console
RainbowToolbox fs create game.sd.fs --target sd
```

The image file name is used as its drive name. The command refuses to replace an existing file.

### List an image

```console
RainbowToolbox fs list game.esp.fs
```

The complete file-system tree is displayed with file sizes.

### Add a file

Add a file to the image root:

```console
RainbowToolbox fs add game.esp.fs config.bin
```

Add it below an internal folder while keeping its host file name:

```console
RainbowToolbox fs add game.esp.fs level01.bin /levels/world1/
```

Add it with a different internal path and name:

```console
RainbowToolbox fs add game.esp.fs config.bin /data/settings.bin
```

Missing parent folders are created automatically.

### Create a folder

```console
RainbowToolbox fs mkdir game.esp.fs /levels/world1
```

All missing parent folders are created automatically.

### Extract a file

Extract using the internal file name in the current directory:

```console
RainbowToolbox fs extract game.esp.fs /data/config.bin
```

Select a destination path:

```console
RainbowToolbox fs extract game.esp.fs /data/config.bin -o exported-config.bin
```

### Remove an entry

```console
RainbowToolbox fs remove game.esp.fs /data/config.bin
```

A non-empty folder requires the recursive option:

```console
RainbowToolbox fs remove game.esp.fs /levels --recursive
```

### Validate an image

```console
RainbowToolbox fs validate game.esp.fs
```

The command checks the image signature, version, target, entry structure, paths, conflicts and data boundaries. It also rejects missing end markers, folder entries that are not actually empty and trailing data, then displays the file count, folder count and total file-data size.

## Internal paths

Internal paths:

- always begin with `/`
- use `/` as separator
- contain one or more components and do not end with `/`
- do not contain empty components and have no separate depth limit
- have a maximum encoded length of 120 bytes, including separators
- use components from 1 through 19 ASCII bytes
- allow ASCII letters, digits, `_`, `-` and `.` in each component
- do not use `.` or `..` as components and do not end a component with `.`

Extensions are optional, may contain multiple dots and have no separate length limit.

Name case is preserved. Names are case-sensitive in ESP flash images and case-insensitive in SD card images.

File data is limited to 2,147,483,647 bytes per file. Zero-length files are supported.

Examples:

```text
/config.bin
/levels/world1/map.bin
/gfx/tiles.chr
```

## Safe image updates

The GUI and CLI rebuild modified images through a temporary file. The original image is renamed to a backup before the temporary image takes its place. If finalization fails, the original image is restored.

## RNBWFS file format

The binary image layout, entry encoding, internal path rules and validation requirements are documented in the [official Rainbow file system image format specification](https://github.com/BrokeStudio/rainbow-net/blob/master/NES/rainbow-file-system-format.md).
