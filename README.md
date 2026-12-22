# MTK-SuperBuilder

MTK-SuperBuilder helps you unpack and rebuild Android’s `super.img`, which holds dynamic partitions like `system`, `vendor`, and `product`.

Say you’ve replaced `system.img` with a larger one. Will it still fit? Point MTK-SuperBuilder at your firmware folder and it’ll check the new image against the limits in `super_def.json`. It also puts together the full `lpmake` command for you, so you can review it before you rebuild.

## Get started

**On Windows**, download [`super.exe` from Releases](https://github.com/Against-All-Odds-07/MTK-SuperBuilder/releases/latest) and run `.\super.exe --help` in PowerShell from the folder where you saved it.

**For the Python version**, you’ll need Python 3.11 or newer. There’s nothing to install with `pip`.

```bash
git clone https://github.com/Against-All-Odds-07/MTK-SuperBuilder.git
cd MTK-SuperBuilder
python3 superbuilder.py --help
```

The examples below use `python3 superbuilder.py`. If you prefer the shorter `superbuilder` command on Linux, you can install the script system-wide with `sudo install -m 755 superbuilder.py /usr/local/bin/superbuilder`.

Python alone is enough to inspect a layout, validate it, and preview a build. For other tasks, add the tools you need to your `PATH`.

| What you want to do | Tools you’ll need |
| --- | --- |
| Build a new image | `lpmake` |
| Unpack an existing image | `lpdump` and `lpunpack` |
| Check the result with `--verify` | `lpdump` |
| Convert sparse inputs to raw images with `--unsparse` | `simg2img` |

## Prepare your firmware folder

### Already have the partition images?

Keep the images where `super_def.json` expects them. In this example, the `system_a` entry points to `IMAGES/system.img`.

```text
firmware/
  super_def.json
  IMAGES/
    system.img
    vendor.img
    product.img
```

Point the tool at the **firmware folder** so it can resolve those paths. It looks for `super_def.json` first, then tries other names matching `super_def*.json`, such as `super_def.00011011.json`.

### Only have `super.img`?

Start with a raw `super.img` and choose a fresh output folder.

```bash
python3 superbuilder.py import ./super.img -o ./firmware
```

This extracts the partitions into `firmware/IMAGES/` and creates `firmware/super_def.json` from the image metadata.

## Check the layout and rebuild

Run these commands from the repository folder. Replace `./firmware` with the path to your firmware folder.

```bash
python3 superbuilder.py info ./firmware
python3 superbuilder.py validate ./firmware
```

`info` lists the partitions, their groups, and the size limits. `validate` catches duplicate entries, undefined groups, and images that are too large for their partitions. If it flags a missing image like `system_b`, see [Empty A/B slots](#empty-ab-slots).

`generate` shows you the `lpmake` command without writing any files.

```bash
python3 superbuilder.py generate ./firmware -o rebuilt.img
```

When you’re ready, build the image. This example names the output `rebuilt.img` to keep your original `super.img` intact.

```bash
python3 superbuilder.py build ./firmware -o rebuilt.img --print-cmd
```

`--print-cmd` shows the command before `build` runs it. After a successful build, you’ll find `rebuilt.img` in your current directory and both `build.sh` and `build_report.json` in the firmware folder.

## Empty A/B slots

Some layouts list a partition like `system_b` with no image and a size of zero. If that’s intentional, use `--create-empty-slots` to keep the entry. Check the image paths first so you don’t mistake a missing file for an empty slot.

```bash
python3 superbuilder.py validate ./firmware --create-empty-slots
python3 superbuilder.py build ./firmware -o rebuilt.img --create-empty-slots --dry-run --print-cmd
```

A dry run creates or replaces `firmware/build.sh` but skips `lpmake`. Remove `--dry-run` to build the image.

For the full list of build options, run `python3 superbuilder.py build --help`.
