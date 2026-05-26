
<img width="512" height="512" alt="Untitled" src="https://github.com/user-attachments/assets/d29a9365-9f41-4664-beab-8a738cfa1668" />

## Floretions

A floretion base vector is a word of fixed length `n` in the alphabet

```text
{1, 2, 4, 7}
```

with the digit-symbol correspondence

```text
1 ↔ i,   2 ↔ j,   4 ↔ k,   7 ↔ e
```

where `e` is the unit. The number of digits is the **order** of the floretion. For example, octal `1427` is written as `ikje`.

Floretion multiplication is performed digit by digit using the quaternion multiplication table, with local signs collected into one global sign. For order `1`, this recovers the quaternion group.

Useful links:

- Online calculator: [www.floretions.com](https://www.floretions.com)
- Current paper: [arXiv:2605.20265](https://arxiv.org/html/2605.20265)

## Basic example

Given two whole numbers, e.g. `791` and `636`, two questions to ask first are:

1. Are these floretions?
2. How is multiplication defined?

### Steps

1. Convert each number to octal:

   ```text
   791 → 1427
   636 → 1174
   ```

2. Check that all octal digits are in the set `{1, 2, 4, 7}`.

3. Check that both words have the same order. Both `1427` and `1174` have four octal digits, so they are both order `4`.

4. Convert digits to symbols:

   ```text
   1427 → ikje
   1174 → iiek
   ```

5. Multiply column-wise using quaternion multiplication:

   ```text
   ikje · iiek
   = (i · i)(k · i)(j · e)(e · k)
   = (-e)(j)(j)(k)
   = -ejjk
   ```

## Why the data directories matter

Several parts of the project use precomputed data files.

The multiplication tables use NumPy arrays of indices and signs. These replace repeated symbolic basis multiplication with array indexing, sign changes, and dot products.

The centralizer commands use separate precomputed center files:

```text
Cb(b)   centralizer basis vectors c such that c*b = b*c
Cp(b)   the part of Cb(b) where the common product c*b = b*c is positive
Cn(b)   the part of Cb(b) where the common product c*b = b*c is negative
```

These files live under directories of the form:

```text
data/centers/order_<n>/pos/
data/centers/order_<n>/neg/
data/centers/order_<n>/both/
```

The modes mean:

```text
pos   Cp(b)
neg   Cn(b)
both  Cb(b)
```

Each file stores a dictionary like:

```python
{
    "base_dec": [center_base_dec_1, center_base_dec_2, ...],
    ...
}
```

The filenames include the order, segment number, and octal range:

```text
centers_order_<n>_segment_<seg>.<start_oct>-<end_oct>.npy
```

For example, a small-order file might cover the full logical range from `11111` to `77777`.

`flo_to_centers.py` should be run before relying on `Cn`, `Cp`, or `Cb`, because it creates the center directory tree in the exact format expected by the loader. If stale center files are left over from an older format, the calculator or command-line tests may load incorrect or incomplete data.

Approximate generation times vary by machine:

```text
order 6: about 10 minutes
order 7: about 30 minutes
order 8: about 2–3 hours
```

## Generate centralizer files

From the project root:

```bash
python - <<'PY'
from flo_to_centers import save_centers_singlefile, save_centers_segmented

modes = ["pos", "neg", "both"]

# Small / medium orders: one range-named file per order/mode.
for n in range(1, 7):
    for mode in modes:
        print(f"Generating order={n}, mode={mode}")
        save_centers_singlefile(n, mode=mode, fmt="npy")

# Larger orders: segmented files.
# Adjust total_segments only if your loader/config expects a different split.
for mode in modes:
    print(f"Generating order=7, mode={mode}")
    save_centers_segmented(7, mode=mode, total_segments=64, fmt="npy")

for mode in modes:
    print(f"Generating order=8, mode={mode}")
    save_centers_segmented(8, mode=mode, total_segments=256, fmt="npy")
PY
```

## Check that center directories are present for orders 1–8

```bash
python - <<'PY'
from pathlib import Path
from lib.floretion_utils.floretion_centers import centers_dir

missing = []
modes = ["pos", "neg", "both"]

for n in range(1, 9):
    for mode in modes:
        d = Path(centers_dir(n, mode))
        files = sorted(d.glob("*.npy"))
        status = "OK" if files else "MISSING"
        print(f"{status:7} order={n} mode={mode:4} dir={d} files={len(files)}")
        if not files:
            missing.append((n, mode, str(d)))

if missing:
    raise SystemExit(f"\nMissing center data: {missing}")

print("\nAll center directories have at least one .npy file.")
PY
```

## Test multiplication for orders 1–8

This test multiplies sparse example floretions at each order. Sparse examples are chosen so that even high orders are quick.

```bash
python - <<'PY'
from floretion import Floretion

def word(pattern, n):
    return (pattern * ((n + len(pattern) - 1) // len(pattern)))[:n]

for n in range(1, 9):
    a = word("ij", n)
    b = word("ke", n)

    X = Floretion.from_string(a)
    Y = Floretion.from_string(b)
    Z = X * Y

    print(f"order {n}: {a} * {b} = {Z.as_floretion_notation()}")
PY
```

## Test the centralizer commands

For order 2, a basic sanity check is:

```bash
python - <<'PY'
from flo_to_flask import parse_input_to_floretion

Cn = parse_input_to_floretion("Cn(ii)", 2)
Cp = parse_input_to_floretion("Cp(ii)", 2)
Cb = parse_input_to_floretion("Cb(ii)", 2)

print("Cn(ii) =", Cn.as_floretion_notation())
print("Cp(ii) =", Cp.as_floretion_notation())
print("Cb(ii) =", Cb.as_floretion_notation())

Z = Cn * Cp
print("Cn(ii) * Cp(ii) =", Z.as_floretion_notation())
PY
```

Expected centralizer membership, up to display order:

```text
Cn(ii) = ie + jk + kj + ei
Cp(ii) = ii + jj + kk + ee
Cb(ii) = ii + ie + jj + jk + kj + kk + ei + ee
Cn(ii) * Cp(ii) = _0_
```

## Write `Cn(iiiiii)` to a PNG

This example computes `Cn(iiiiii)` and renders it using the neighbor color mode `edges-vertices`.

```bash
python - <<'PY'
import cv2
from flo_to_flask import parse_input_to_floretion
from triangleize import Triangleize

order = 6
expr = "Cn(" + "i" * order + ")"

F = parse_input_to_floretion(expr, order)
print(expr, "terms =", int((F.coeff_vec_all != 0).sum()))

T = Triangleize(F)
T.plot_floretion(
    title=expr,
    color_mode="edges-vertices",
    neighbor_match_coeff=False,
)

out = "Cn_iiiiii_edges_vertices.png"
cv2.imwrite(out, T.img)
print("wrote", out)
PY
```

The resulting image file should appear in the current working directory:

```text
Cn_iiiiii_edges_vertices.png
```

## Notes

The online calculator currently exposes color modes for coefficient-based rendering and neighbor-count rendering. In the neighbor modes, active triangles are colored by how many active neighbors they have, using either edges, vertices, or both.

For interactive experimentation, use:

[www.floretions.com](https://www.floretions.com)

For the mathematical background, see:

[arXiv:2605.20265](https://arxiv.org/html/2605.20265)
