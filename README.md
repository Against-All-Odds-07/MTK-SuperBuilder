# ![MTK-SuperBuilder — Inspect, validate and rebuild Android super.img](docs/images/partitions.svg)

<p align="center">
  <a href="https://github.com/Against-All-Odds-07/MTK-SuperBuilder/releases/latest"><strong>Download for Windows</strong></a>
  &nbsp; · &nbsp; <a href="#linux">Install on Linux</a>
  &nbsp; · &nbsp; <a href="#check-the-layout-and-rebuild">Build guide</a>
  &nbsp; · &nbsp; <a href="#empty-ab-slots">Empty A/B slots</a>
  &nbsp; · &nbsp; <a href="LICENSE">MIT license</a>
</p>

**Will a bigger `system.img` still fit?** MTK-SuperBuilder checks each image against its partition size, adds up the partitions in each group, and checks the total against the space available in `super`.

You can start with a raw `super.img` or a folder containing `super_def.json` and your partition images. Review the generated `lpmake` command before you build, then save the result under a new name so you can keep the original.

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

### Windows

Download [`super.exe` from Releases](https://github.com/Against-All-Odds-07/MTK-SuperBuilder/releases/latest). Open PowerShell in the folder where you saved it.

```powershell
.\super.exe --help
```

The examples below use the Python CLI. Check the Windows executable's help for the command names and flags available in your release.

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

Here's a sample run. The three partitions take up 4.5 GiB of the 5 GiB allowed in `main_a`.

![Sample validation output. The main_a group allocates 3 GiB to system_a, 1 GiB to vendor_a and 512 MiB to product_a, leaving 512 MiB free. All three checks pass.](docs/images/validation.svg)

**Why can an image still be too large?** In this example, a 3.25 GiB `system.img` exceeds the 3 GiB allocation for `system_a`. The group's remaining 512 MiB doesn't automatically enlarge that partition.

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
