# MTK-SuperBuilder

MTK-SuperBuilder unpacks and rebuilds Android's `super.img`. You can replace a partition image like `system.img` or `vendor.img`, and the tool puts the `lpmake` command together for you.

## Get started

Use Python 3.11 or newer.

```bash
git clone https://github.com/Against-All-Odds-07/MTK-SuperBuilder.git
cd MTK-SuperBuilder
python3 superbuilder.py -h
```

## 1. Prepare your firmware

**Have `super_def.json` and the partition images?** Go to step 2 and use your folder's path in place of `./firmware`.

**Have a raw `super.img`?** Place it next to `superbuilder.py`. With `lpdump` and `lpunpack` on your `PATH`, unpack it into a fresh folder.

```bash
python3 superbuilder.py import ./super.img -o ./firmware
```

You'll find the layout in `firmware/super_def.json`. Replace any images you want to change in `firmware/IMAGES/`.

## 2. Check the layout

List the partitions and their sizes, then check your images against the layout.

```bash
python3 superbuilder.py info ./firmware
python3 superbuilder.py validate ./firmware
```

## 3. Rebuild the image

Once validation passes, build a new image with `lpmake` on your `PATH`.

```bash
python3 superbuilder.py build ./firmware -o rebuilt.img
```

This saves **`rebuilt.img`** in your current directory and keeps the original `super.img` intact.

<details>
<summary>Preview the build and use advanced options</summary>

Use `generate` to see the `lpmake` command without writing any files.

```bash
python3 superbuilder.py generate ./firmware -o rebuilt.img
```

| Option | What it does |
| --- | --- |
| `-o`, `--output` | Set the output file for `build` or `generate` (default `super.img`), or the folder for `import` (default `./imported_project`). |
| `--print-cmd` | Print the command and continue the build. |
| `--dry-run` | Write `firmware/build.sh` without creating an image. |
| `--verify` | Check the finished image with `lpdump`. |
| `--unsparse` | Convert sparse input images to raw files with `simg2img` before building. |

The current `--sparse` option in `generate` and `build` passes `-F` to [AOSP lpmake](https://android.googlesource.com/platform/system/extras/+/refs/heads/main/partition_tools/lpmake.cc). Sparse output requires `-S`.

Put `-v` or `--verbose` before the command for debug logs. Use `python3 superbuilder.py build -h` to see all build options.

</details>

<details>
<summary>Handle empty A/B slots</summary>

If an image is missing, check its path in `super_def.json` first. If a partition like `system_b` is intentionally empty and has a size of zero, keep it with `--create-empty-slots`.

```bash
python3 superbuilder.py validate ./firmware --create-empty-slots
python3 superbuilder.py build ./firmware -o rebuilt.img --create-empty-slots
```

Use `--skip-empty-slots` with `validate` or `build` only if you want to omit every partition whose image is missing, even if it has a configured size.

</details>

<details>
<summary>Install the superbuilder command on Linux</summary>

```bash
sudo install -m 755 superbuilder.py /usr/local/bin/superbuilder
```

If you're already root, run this instead.

```bash
install -m 755 superbuilder.py /usr/local/bin/superbuilder
```

You can now use `superbuilder` in place of `python3 superbuilder.py` from any directory.

</details>
