# MTK-SuperBuilder

MTK-SuperBuilder is a Python command-line tool for unpacking and rebuilding Android `super.img` files. Android stores logical partitions such as `system`, `vendor` and `product` in this image, along with their layout metadata.

If you have a raw `super.img`, use `import` to extract the partition images and save the layout as `super_def.json`. If your firmware already includes that file and the images, you can go straight to `validate`.

When you're ready to rebuild, MTK-SuperBuilder reads the layout and generates the `lpmake` command for you. Use `generate` to review the command or `build` to run it and create a new image.

## Get started

### Linux

You'll need Python 3.11 or newer. The script uses only the Python standard library.

```bash
git clone https://github.com/Against-All-Odds-07/MTK-SuperBuilder.git
cd MTK-SuperBuilder
sudo install -m 755 superbuilder.py /usr/local/bin/superbuilder
superbuilder --help
```

<details>
<summary>Already running as root?</summary>

Run this from the repository folder.

```bash
install -m 755 superbuilder.py /usr/local/bin/superbuilder
```

</details>

### Run directly with Python

To skip the system-wide install, run the script from the repository folder.

```bash
python3 superbuilder.py --help
```

Replace `superbuilder` in the examples below with `python3 superbuilder.py` and use the path to your firmware folder.

### Android tools

You can inspect a layout, validate images and preview a command with Python alone. Add these tools to your `PATH` as needed.

| Task | Required tools |
| --- | --- |
| Unpack a raw `super.img` | `lpdump` and `lpunpack` |
| Build a new image | `lpmake` |
| Check the result with `--verify` | `lpdump` |
| Convert sparse inputs to raw images with `--unsparse` | `simg2img` |

## Prepare your firmware folder

### Already have the partition images?

Keep the images where `super_def.json` expects them. For example, if `system_a` points to `IMAGES/system.img`, your folder might look like this.

```text
firmware/
  super_def.json
  IMAGES/
    system.img
    vendor.img
    product.img
```

Pass the **firmware folder** to the tool. It looks for `super_def.json` first, then tries other names matching `super_def*.json`, such as `super_def.00011011.json`.

### Only have `super.img`?

Import a raw image into a fresh folder. This step needs `lpdump` and `lpunpack`.

```bash
superbuilder import ./super.img -o ./firmware
```

You'll get the extracted partitions in `firmware/IMAGES/` and a layout in `firmware/super_def.json`.

## Check the layout and rebuild

Run these commands from the directory that contains your `firmware` folder.

### Inspect the layout

```bash
superbuilder info ./firmware
```

Check the partition names, sizes and group limits. Sizes are in bytes.

### Validate the images

```bash
superbuilder validate ./firmware
```

The validator checks for duplicate partition names, undefined groups, oversized images and group size limits. It also checks the total allocation against the available space in `super`.

If validation flags a missing image such as `system_b`, check [Empty A/B slots](#empty-ab-slots) before continuing.

### Preview the build

Print the `lpmake` command without writing any files.

```bash
superbuilder generate ./firmware -o rebuilt.img
```

### Build the image

```bash
superbuilder build ./firmware -o rebuilt.img --print-cmd
```

The command prints the build arguments and runs `lpmake`. After a successful build, you'll have three files.

| File | Contents |
| --- | --- |
| `rebuilt.img` | The new super image |
| `firmware/build.sh` | The generated build script |
| `firmware/build_report.json` | A record of the build |

## Empty A/B slots

Some layouts include an entry like `system_b` with no image and a size of zero. Check the paths in `super_def.json` first. Use `--create-empty-slots` only when those entries are intentionally empty.

**Validate the layout**

```bash
superbuilder validate ./firmware --create-empty-slots
```

**Preview a build with empty slots**

This dry run writes or replaces `firmware/build.sh` and skips `lpmake`.

```bash
superbuilder build ./firmware -o rebuilt.img \
  --create-empty-slots --dry-run --print-cmd
```

**Build with empty slots**

```bash
superbuilder build ./firmware -o rebuilt.img \
  --create-empty-slots --print-cmd
```

## All build options

```bash
superbuilder build --help
```
