# MTK-SuperBuilder

MTK-SuperBuilder is a Python command-line tool for unpacking and rebuilding Android `super.img` files. Android stores logical partitions such as `system`, `vendor` and `product` in this image, along with their layout metadata.

Use `import` to extract a raw `super.img` into a firmware folder. If you already have `super_def.json` and the partition images, start with `info` or `validate`. You can then preview the `lpmake` command with `generate` or run it with `build`.

## Run from the repository

Use Python 3.11 or newer. The script uses only the Python standard library.

```bash
git clone https://github.com/Against-All-Odds-07/MTK-SuperBuilder.git
cd MTK-SuperBuilder
```

Show the available commands and global options.

```bash
python3 superbuilder.py -h
```

```text
usage: superbuilder.py [-h] [-v] {info,validate,generate,build,import} ...
```

Running `python3 superbuilder.py` alone returns `the following arguments are required: command`. Choose one command from the list. The brackets mark optional arguments.

| Global option | How to use it |
| --- | --- |
| `-h`, `--help` | Show general help. Put it after a command to see that command's options. |
| `-v`, `--verbose` | Enable debug logging. Put it **before** the command. |

```bash
python3 superbuilder.py build -h
```

```bash
python3 superbuilder.py -v validate ./firmware
```

### Optional Linux installation

To use `superbuilder` from any directory, install the script on your `PATH`.

```bash
sudo install -m 755 superbuilder.py /usr/local/bin/superbuilder
```

If you're already running as root, use this instead.

```bash
install -m 755 superbuilder.py /usr/local/bin/superbuilder
```

After installation, `superbuilder -h` is equivalent to `python3 superbuilder.py -h`.

## Commands

| Command | Required argument | What it does |
| --- | --- | --- |
| `info` | `firmware_dir` | Display the layout from the JSON file. |
| `validate` | `firmware_dir` | Check partition entries, image sizes and group limits. |
| `generate` | `firmware_dir` | Validate the layout and print the `lpmake` command. |
| `build` | `firmware_dir` | Validate the layout, write `build.sh` and run `lpmake` unless you use `--dry-run`. |
| `import` | `super_img` | Extract a raw image and create a firmware folder. |

Replace `./firmware` with the folder containing `super_def.json`. If that file is absent, the script uses the first `super_def*.json` match. For each image path, it looks in the firmware folder first, then tries the path as written.

### info

```bash
python3 superbuilder.py info ./firmware
```

Shows metadata size and slot count, block devices, group limits, partition names, sizes and attributes. Sizes are in bytes. Use `info -h` for help. This command takes no additional flags.

### validate

```bash
python3 superbuilder.py validate ./firmware
```

Checks for duplicate partition names, duplicate image paths, undefined groups and size overruns. It rounds partition sizes up to the block size before checking group and device limits.

**Empty slot options for `validate` and `build`**

| Option | When the script cannot find a partition image |
| --- | --- |
| Neither flag | A zero-size entry triggers an error. An entry with a positive configured size can still pass validation, so check the image path. |
| `--create-empty-slots` | Keep a zero-size entry as an empty partition. |
| `--skip-empty-slots` | Omit the entry, even if it has a positive configured size. This takes priority if both flags are present. |

If `system_b` is intentionally empty, keep it with `--create-empty-slots`. Pass the same flag to `build` because validation doesn't change the JSON file.

```bash
python3 superbuilder.py validate ./firmware --create-empty-slots
```

### generate

```bash
python3 superbuilder.py generate ./firmware -o rebuilt.img
```

Prints the command without running `lpmake` or writing files. Use `-o FILE` / `--output FILE` to change the target name from `super.img`. The `--sparse` flag has the [same limitation as in `build`](#build). If your layout needs either empty slot flag, use `build --dry-run --print-cmd` instead.

### build

**Preview the command and write the build script**

```bash
python3 superbuilder.py build ./firmware -o rebuilt.img --dry-run --print-cmd
```

**Build and verify the result**

The shorter example in `-h` uses the default output name, `super.img`. This example uses `rebuilt.img` to keep the original separate.

```bash
python3 superbuilder.py build ./firmware -o rebuilt.img --print-cmd --verify
```

**Build with intentionally empty slots**

```bash
python3 superbuilder.py build ./firmware -o rebuilt.img --create-empty-slots --print-cmd
```

| Option | Behavior |
| --- | --- |
| `-o FILE`, `--output FILE` | Set the output filename for `build` or `generate`. Both default to `super.img`. Use a different name to preserve the original. |
| `--skip-empty-slots` | Omit partitions with missing images. |
| `--create-empty-slots` | Keep zero-size partitions with missing images. |
| `--unsparse` | Use `simg2img` to convert sparse **inputs** to temporary raw files before the build. |
| `--dry-run` | Write or replace `build.sh` in the firmware folder. Skip input conversion, image creation, verification and the build report. |
| `--print-cmd` | Print the command. The build still runs unless you add `--dry-run`. |
| `--sparse` | Pass `-F` to `lpmake` in both `build` and `generate`. See the limitation below. |
| `--verify` | Run `lpdump` after building and compare partition groups and sizes with the expected layout. |

> [!WARNING]
> The current script maps `--sparse` to `-F`. [AOSP lpmake](https://android.googlesource.com/platform/system/extras/+/refs/heads/main/partition_tools/lpmake.cc) uses `-F` for `--force-full-image` and `-S` for `--sparse`. The script's flag does not request sparse output from AOSP `lpmake`.

A successful build writes `build_report.json` in the firmware folder. With `--verify`, the script writes the report only after verification passes.

### import

```bash
python3 superbuilder.py import ./super.img -o ./firmware_workspace
```

For `import`, `-o DIR` / `--output DIR` selects a **directory**. It defaults to `./imported_project`. Choose a fresh folder so existing images cannot get mixed into the generated layout.

The command reads metadata with `lpdump`, extracts partitions into `IMAGES/` with `lpunpack` and writes `super_def.json`. Inspect the result using the same folder.

```bash
python3 superbuilder.py info ./firmware_workspace
```

## Android tools

Make sure the tools for your command are on your `PATH`.

| Operation | External tools |
| --- | --- |
| `info`, `validate`, `generate`, `build --dry-run` | None |
| `build` | `lpmake` |
| `build --unsparse` with sparse inputs | `lpmake` and `simg2img` |
| `build --verify` | `lpmake` and `lpdump` |
| `import` | `lpdump` and `lpunpack` |
