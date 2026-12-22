# MTK-SuperBuilder

MTK-SuperBuilder helps you unpack and rebuild Android’s `super.img`, which holds dynamic partitions like `system`, `vendor`, and `product`.

Say you’ve replaced `system.img` with a larger one. Will it still fit? Point MTK-SuperBuilder at your firmware folder and it’ll check the new image against the limits in `super_def.json`. It also puts together the full `lpmake` command for you, so you can review it before you rebuild.

## Get started

### Linux

You’ll need Python 3.11 or newer. The script uses only the Python standard library.

**Clone the repository**

```bash
git clone https://github.com/Against-All-Odds-07/MTK-SuperBuilder.git
cd MTK-SuperBuilder
```

**Install the `superbuilder` command**

```bash
sudo install -m 755 superbuilder.py /usr/local/bin/superbuilder
```

If you’re already running as root, use this command instead.

```bash
install -m 755 superbuilder.py /usr/local/bin/superbuilder
```

**Check the installation**

```bash
superbuilder --help
```

### Run directly with Python

You can also skip the system-wide install and run the script from the repository folder.

```bash
python3 superbuilder.py --help
```

For this option, replace `superbuilder` in the examples below with `python3 superbuilder.py`.

### Windows

Download [`super.exe` from Releases](https://github.com/Against-All-Odds-07/MTK-SuperBuilder/releases/latest). Open PowerShell in the folder where you saved it and check the available commands.

```powershell
.\super.exe --help
```

### Android tools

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
superbuilder import ./super.img -o ./firmware
```

This extracts the partitions into `firmware/IMAGES/` and creates `firmware/super_def.json` from the image metadata.

## Check the layout and rebuild

The examples use a folder named `firmware` in your current directory. If yours is somewhere else, replace `./firmware` with its path.

### Inspect the layout

See which partitions belong to each group and how much space they have.

```bash
superbuilder info ./firmware
```

### Validate the images

Check for duplicate entries, undefined groups, and images that are too large for their partitions.

```bash
superbuilder validate ./firmware
```

If you see a missing image error for a partition like `system_b`, check [Empty A/B slots](#empty-ab-slots).

### Preview the build

Print the `lpmake` command without writing any files.

```bash
superbuilder generate ./firmware -o rebuilt.img
```

### Build the image

This prints the command and runs it. The output goes to `rebuilt.img` so your original `super.img` stays intact.

```bash
superbuilder build ./firmware -o rebuilt.img --print-cmd
```

After a successful build, you’ll find `rebuilt.img` in your current directory and both `build.sh` and `build_report.json` in the firmware folder.

## Empty A/B slots

Some layouts list a partition like `system_b` with no image and a size of zero. Check the image paths first so you don’t mistake a missing file for an empty slot.

**Validate with empty slots**

If the empty entries are intentional, keep them with `--create-empty-slots`.

```bash
superbuilder validate ./firmware --create-empty-slots
```

**Try a dry run**

This creates or replaces `firmware/build.sh` but skips `lpmake`.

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
