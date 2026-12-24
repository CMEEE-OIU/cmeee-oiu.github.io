---
title: Digital Image Processing with Python — CMEEE
---

# Digital Image Processing with Python

**CMEEE Engineering Community · Omdurman Islamic University**

A hands-on introduction to classical digital image processing. You will learn how images are represented as arrays, implement common transformations and filters, and finish with an object-counting pipeline. All samples are generated from simple synthetic scenes, so no internet image downloads, camera, or GPU are required.

**Duration:** 14–20 hours (ten lessons). **Prerequisites:** basic Python, lists, functions, loops and conditional statements.  
**Libraries:** NumPy for numerical arrays, Pillow for image I/O, and Matplotlib for plots. OpenCV is a useful next step but is not required.

[Download ten Python examples, utilities, requirements and sample results](digital-image-processing-examples.zip).

![Six results produced by the course scripts: original, noise, median filter, binary threshold, Sobel edges, and counted objects](digital-image-processing-preview.png)

## Environment setup

Use Python 3.10 or newer. Extract the example ZIP to a local folder and open a terminal in it.

```sh
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell alternative:
# .\.venv\Scripts\Activate.ps1

python -m pip install -r requirements.txt
python lesson01_pixels.py
```

If your platform uses `python3` rather than `python`, use that executable to create the environment. If you cannot activate the environment, run its Python executable directly. Every script creates PNG outputs in the `outputs/` directory. Open results with any image viewer. The ZIP contains one shared utility file; keep it beside the scripts. Each example is independently runnable; no other lesson's output is required.

## Learning outcomes

- Inspect image shape, coordinate convention, color channels and pixel types.
- Apply point transformations, histogram equalization and spatial filtering.
- Segment images with global/Otsu thresholds and binary morphology.
- Compute Sobel gradients and visualize edges.
- Crop, resize and rotate images with correct interpolation.
- Label connected regions, calculate areas and bounding boxes, and validate object counts.

## Course outline

1. Images as arrays: reading, writing and coordinates
2. RGB channels and grayscale conversion
3. Brightness, contrast, inversion and gamma
4. Histograms and contrast stretching
5. Spatial filters: mean, Gaussian and median
6. Global and Otsu thresholding
7. Binary morphology: erosion, dilation, opening and closing
8. Sobel edge detection
9. Geometric transformations and interpolation
10. Capstone: count objects in a synthetic inspection image

## Shared utility file

The following helper is included as `dip_utils.py` in the archive. It creates the course’s reproducible input scenes, clips pixel values, saves images, and provides small-array window and morphology operations. Read it once; the subsequent examples import the functions they need.

```python
"""CMEEE Digital Image Processing: shared small-image utilities."""
from pathlib import Path
import numpy as np
from PIL import Image, ImageDraw

OUT = Path(__file__).resolve().parent / "outputs"
OUT.mkdir(exist_ok=True)

def scene_rgb():
    """Create a reproducible 180 x 240 RGB scene without external files."""
    image = Image.new("RGB", (240, 180), (35, 42, 50))
    draw = ImageDraw.Draw(image)
    draw.rectangle((18, 24, 82, 90), fill=(220, 70, 55))
    draw.ellipse((112, 20, 210, 95), fill=(60, 205, 110))
    draw.rectangle((35, 118, 205, 158), fill=(75, 125, 235))
    return np.asarray(image).copy()

def objects_gray():
    """Return a grayscale scene with three separated bright objects."""
    image = Image.new("L", (240, 180), 25)
    draw = ImageDraw.Draw(image)
    draw.rectangle((20, 30, 69, 79), fill=205)
    draw.ellipse((100, 25, 159, 84), fill=230)
    draw.rectangle((170, 115, 219, 154), fill=190)
    return np.asarray(image).copy()

def gray(rgb):
    """Approximate luma with RGB weights; compute in float, then round."""
    return to_u8(np.asarray(rgb, dtype=np.float32) @
                 np.array([0.299, 0.587, 0.114], dtype=np.float32))

def to_u8(a):
    """Clip to legal 8-bit intensity range before converting."""
    return np.clip(np.rint(a), 0, 255).astype(np.uint8)

def save(name, array):
    """Save grayscale or RGB pixel array as PNG in outputs/."""
    pixels = np.asarray(array)
    if pixels.dtype == np.bool_:
        pixels = pixels.astype(np.uint8) * 255
    path = OUT / name
    Image.fromarray(to_u8(pixels)).save(path)
    print(f"Saved {path.name}")
    return path

def windows(a, k=3, mode="edge"):
    """Centered k x k neighborhoods with padded edges, for small arrays."""
    if k < 1 or k % 2 == 0:
        raise ValueError("Use a positive odd window size")
    padded = np.pad(a, k//2, mode=mode)
    return np.lib.stride_tricks.sliding_window_view(padded, (k, k))

def erode(mask):
    """Foreground survives if all pixels in the 3x3 neighborhood are set."""
    return windows(mask, mode="constant").all(axis=(-2, -1))

def dilate(mask):
    """Foreground appears if any pixel in the 3x3 neighborhood is set."""
    return windows(mask, mode="constant").any(axis=(-2, -1))

def open_mask(mask):
    """Opening = erosion followed by dilation."""
    return dilate(erode(mask))

def close_mask(mask):
    """Closing = dilation followed by erosion."""
    return erode(dilate(mask))
```

---

## 01 — Images as arrays: reading, writing and coordinates

**Goal:** Inspect an RGB image as a NumPy array and change selected pixels.

### Key concept

An 8-bit grayscale image normally has shape (height, width); RGB has shape (height, width, 3). Indexing is [row, column, channel], so y comes before x. In this course Pillow represents RGB in red, green, blue order. PNG preserves exact 8-bit pixels.

### Python example: `lesson01_pixels.py`

```python
from PIL import Image
from dip_utils import scene_rgb, save

# Create a repeatable example; save and then read it as an image file.
rgb = scene_rgb()
path = save("01_original.png", rgb)

with Image.open(path) as im:
    print("Mode:", im.mode, "Width/height:", im.size)

print("Array shape:", rgb.shape, "type:", rgb.dtype)
print("Pixel at y=30, x=25:", rgb[30, 25].tolist())

# copy() keeps the original image unchanged.
changed = rgb.copy()
changed[0:20, 0:40] = [255, 255, 0]  # Yellow 20-by-40 patch
save("01_modified.png", changed)

assert tuple(changed[0, 0]) == (255, 255, 0)
assert changed.shape == rgb.shape
```

Run: `python lesson01_pixels.py`.

**Expected result:** Mode RGB, width/height (240, 180), array shape (180, 240, 3). The modified image has a yellow top-left patch.

**Practice challenge:** Change the patch location and color. Explain why [30,25] means row 30, column 25.

---

## 02 — RGB channels and grayscale conversion

**Goal:** Separate RGB channels and calculate approximate grayscale intensity.

### Key concept

Grayscale represents one intensity per pixel. A simple luma approximation is Y = 0.299R + 0.587G + 0.114B (display-oriented weights); this is not calibrated physical luminance. Work in float during arithmetic and convert to uint8 after clipping.

### Python example: `lesson02_grayscale.py`

```python
from dip_utils import scene_rgb, gray, save

rgb = scene_rgb()
save("02_red.png", rgb[:, :, 0])
save("02_green.png", rgb[:, :, 1])
save("02_blue.png", rgb[:, :, 2])

# gray() computes the weighted sum and clips/rounds to uint8.
g = gray(rgb)
save("02_gray.png", g)
print("RGB:", rgb.shape, "Gray:", g.shape)
assert g.shape == rgb.shape[:2]
```

Run: `python lesson02_grayscale.py`.

**Expected result:** Three channel images and one grayscale image. Different colors may have different brightness despite equal maximum channel values.

**Practice challenge:** Calculate grayscale for [255,0,0], [0,255,0], [0,0,255]. Compare with generated single-color patches.

---

## 03 — Brightness, contrast, inversion and gamma

**Goal:** Apply point operations safely without uint8 overflow.

### Key concept

For a linear transformation, g = clip(a × f + b, 0, 255). Inversion is 255 − f. Gamma mapping uses 255 × (f/255)^gamma; gamma below 1 brightens midtones and gamma above 1 darkens midtones. Casting to float avoids unintended wraparound.

### Python example: `lesson03_intensity.py`

```python
import numpy as np
from dip_utils import scene_rgb, gray, to_u8, save

g = gray(scene_rgb())
f = g.astype(np.float32)
linear = to_u8(1.3 * f + 25)             # contrast and brightness
negative = to_u8(255 - f)
gamma = to_u8(255 * (f / 255.0) ** 0.6)  # brighter midtones

save("03_original.png", g)
save("03_linear.png", linear)
save("03_negative.png", negative)
save("03_gamma.png", gamma)

assert linear.min() >= 0 and linear.max() <= 255
```

Run: `python lesson03_intensity.py`.

**Expected result:** The linear image is brighter with higher contrast; negative inverts intensity; gamma 0.6 brightens midtones. Saturated pixels cannot be restored simply by reversing an operation.

**Practice challenge:** Try gamma 2.0 and a brightness offset of −30. Compare the output with the original.

---

## 04 — Histograms and contrast stretching

**Goal:** Analyze intensity distribution and expand a narrow range.

### Key concept

A histogram counts pixels at each intensity. For 8-bit grayscale it has 256 bins. Linear stretch maps the image minimum to 0 and maximum to 255; a constant image needs special handling to avoid division by zero. Histogram equalization remaps intensities by a cumulative distribution function (CDF); it may emphasize noise.

### Python example: `lesson04_histogram.py`

```python
import numpy as np
import matplotlib
matplotlib.use("Agg")  # Save plots without requiring a desktop window
import matplotlib.pyplot as plt
from dip_utils import gray, scene_rgb, save, to_u8, OUT

# Construct a deliberately low-contrast grayscale input.
g = to_u8(70 + 0.35 * gray(scene_rgb()).astype(np.float32))
lo, hi = int(g.min()), int(g.max())

stretched = g.copy() if hi == lo else to_u8(
    (g.astype(np.float32) - lo) * 255.0 / (hi - lo)
)

hist = np.bincount(g.ravel(), minlength=256)
cdf = hist.cumsum()
nonzero = cdf[hist > 0]
den = int(cdf[-1] - nonzero[0])
equalized = g.copy() if den == 0 else to_u8(
    255.0 * (cdf[g] - nonzero[0]) / den
)

save("04_low_contrast.png", g)
save("04_stretched.png", stretched)
save("04_equalized.png", equalized)

fig, ax = plt.subplots(figsize=(8, 4))
for name, a in [("Original", g), ("Stretched", stretched),
                ("Equalized", equalized)]:
    ax.plot(np.bincount(a.ravel(), minlength=256), label=name)
ax.set(xlabel="Intensity (0–255)", ylabel="Pixel count")
ax.legend()
fig.tight_layout()
fig.savefig(OUT / "04_histograms.png", dpi=130)
plt.close(fig)

assert hist.sum() == g.size
assert den == 0 or (stretched.min() == 0 and stretched.max() == 255)
```

Run: `python lesson04_histogram.py`.

**Expected result:** Histograms before and after stretching/equalization, plus three images. The low-contrast values use fewer bins; stretched intensities span the full range.

**Practice challenge:** Apply the algorithms to a constant gray array. Explain the special case and why equalization cannot create detail from identical pixel values.

---

## 05 — Spatial filters: mean, Gaussian and median

**Goal:** Compare denoising and preservation of boundaries.

### Key concept

Spatial filtering uses neighboring pixels, unlike point operations. A mean filter averages a selected neighborhood. A weighted Gaussian-like 3×3 filter emphasizes center and near-center neighbors. A median filter is useful for isolated salt-and-pepper noise. Padding defines how border neighborhoods are handled; edge padding repeats border pixels.

### Python example: `lesson05_filters.py`

```python
import numpy as np
from dip_utils import objects_gray, windows, to_u8, save

clean = objects_gray()
rng = np.random.default_rng(7)
noisy = clean.copy()
r = rng.random(clean.shape)
noisy[r < 0.03] = 0
noisy[r > 0.97] = 255

# Shape: (height, width, 3, 3). Read-only overlapping window view.
w = windows(noisy.astype(np.float32))
mean = to_u8(w.mean(axis=(-2, -1)))
kernel = np.array([[1, 2, 1], [2, 4, 2], [1, 2, 1]],
                  dtype=np.float32) / 16.0
gaussian = to_u8((w * kernel).sum(axis=(-2, -1)))
median = to_u8(np.median(w, axis=(-2, -1)))

for name, a in [("clean", clean), ("noisy", noisy), ("mean", mean),
                ("gaussian", gaussian), ("median", median)]:
    save(f"05_{name}.png", a)

# Compare average absolute error relative to the known synthetic clean image.
def mae(a):
    return np.abs(a.astype(float) - clean.astype(float)).mean()

print("MAE noisy, mean, median:", mae(noisy), mae(mean), mae(median))
assert mae(median) < mae(noisy)
```

Run: `python lesson05_filters.py`.

**Expected result:** Noise is visible as bright/dark specks. Median filtering removes most isolated specks; mean and Gaussian filtering blur both noise and edges.

**Practice challenge:** Try a 5×5 mean and median filter. Compare error and edge sharpness; discuss the cost of using larger neighborhoods.

---

## 06 — Global and Otsu thresholding

**Goal:** Segment bright objects using a binary mask.

### Key concept

Thresholding turns image intensities into a Boolean foreground mask. Global thresholding uses one fixed cutoff; Otsu’s method selects a cutoff maximizing between-class variance using the histogram. It works best when foreground and background form distinct intensity groups. Thresholding is not reliable under every lighting condition.

### Python example: `lesson06_thresholding.py`

```python
import numpy as np
from dip_utils import objects_gray, save

g = objects_gray()
fixed = g > 110  # Choose foreground brighter than background

hist = np.bincount(g.ravel(), minlength=256).astype(float)
prob = hist / hist.sum()
levels = np.arange(256)
w0 = np.cumsum(prob)
m0 = np.cumsum(prob * levels)
mu = m0[-1]
den = w0 * (1.0 - w0)
# Only thresholds with two nonempty classes are meaningful.
score = np.divide((mu*w0 - m0)**2, den,
                  out=np.full(256, -1.0), where=den > 0)
if np.all(score < 0):
    threshold = int(g.flat[0])  # constant image: no bright foreground
else:
    threshold = int(np.argmax(score))
otsu = g > threshold

save("06_input.png", g)
save("06_fixed.png", fixed)
save("06_otsu.png", otsu)
print("Otsu threshold:", threshold,
      "foreground pixels:", int(otsu.sum()))
assert fixed.any() and (~fixed).any()
assert np.array_equal(fixed, otsu)
```

Run: `python lesson06_thresholding.py`.

**Expected result:** Both binary masks segment the three bright objects in this particular scene. There can be many equally optimal thresholds.

**Practice challenge:** Change the threshold to 200 and count foreground pixels. Why might a fixed cutoff fail when illumination changes?

---

## 07 — Binary morphology: erosion, dilation, opening and closing

**Goal:** Remove small foreground particles and fill small background gaps.

### Key concept

For a 3×3 square neighborhood, erosion requires all nine pixels to be foreground; dilation requires any pixel to be foreground. Opening = erosion then dilation; closing = dilation then erosion. Use Boolean masks, and choose kernel size based on the objects and noise. A large kernel can destroy small valid objects or merge nearby ones.

### Python example: `lesson07_morphology.py`

```python
import numpy as np
from dip_utils import objects_gray, erode, dilate, open_mask, close_mask, save

mask = objects_gray() > 110
dirty = mask.copy()
# Add small isolated pixels, and a one-pixel hole inside a large object.
dirty[5, 5] = True
dirty[10, 225] = True
dirty[50, 40] = False

opened = open_mask(dirty)
closed = close_mask(opened)

save("07_dirty.png", dirty)
save("07_eroded.png", erode(dirty))
save("07_dilated.png", dilate(dirty))
save("07_opened.png", opened)
save("07_cleaned.png", closed)

assert not closed[5, 5]
assert closed[50, 40]
```

Run: `python lesson07_morphology.py`.

**Expected result:** Opening removes the isolated foreground specks; closing fills the small internal hole. Edges can change by a few pixels.

**Practice challenge:** Introduce a 5×5 gap; find whether the 3×3 closing fills it. Explain why changing kernel size can alter valid shapes.

---

## 08 — Sobel edge detection

**Goal:** Estimate horizontal and vertical gradients and visualize edges.

### Key concept

A gradient estimates change in intensity; edges are regions with large gradient magnitude. Sobel uses two 3×3 kernels. The example correlates, rather than flips, each kernel; this changes gradient sign relative to convolution but not the magnitude. Gradient calculations must use float or signed arithmetic, not uint8.

### Python example: `lesson08_edges.py`

```python
import numpy as np
from dip_utils import objects_gray, windows, to_u8, save

g = objects_gray().astype(np.float32)
w = windows(g)
kx = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]],
              dtype=np.float32)
ky = np.array([[-1, -2, -1], [0, 0, 0], [1, 2, 1]],
              dtype=np.float32)

gx = (w * kx).sum(axis=(-2, -1))
gy = (w * ky).sum(axis=(-2, -1))
magnitude = np.hypot(gx, gy)

# Normalize only for viewing. Keep original gradient for measurements.
mx = magnitude.max()
view = to_u8(magnitude * 255.0 / mx) if mx > 0 else to_u8(magnitude)
edges = magnitude > 180

save("08_input.png", g)
save("08_magnitude.png", view)
save("08_edges.png", edges)
assert edges.any()
```

Run: `python lesson08_edges.py`.

**Expected result:** Bright boundaries in the gradient-magnitude image and a thresholded edge mask. Flat regions have near-zero gradients.

**Practice challenge:** Apply Sobel to the noisy image from Lesson 05 or a constant image. Compare results before and after smoothing.

---

## 09 — Geometric transformations and interpolation

**Goal:** Crop, resize and rotate an image with explicit coordinate conventions.

### Key concept

Cropping selects a region without resampling. Resizing and rotation require interpolation. Nearest-neighbor retains original categories, so it is suitable for binary or labeled masks. Bilinear interpolation blends neighboring pixels for visual image resizing; it can introduce intermediate intensities. Pillow size is (width, height), unlike NumPy’s (height, width).

### Python example: `lesson09_geometry.py`

```python
import numpy as np
from PIL import Image
from dip_utils import scene_rgb, save

rgb = scene_rgb()
im = Image.fromarray(rgb)
crop = rgb[20:100, 15:100]      # y range, then x range
small = im.resize((120, 90), Image.Resampling.BILINEAR)
large = small.resize((240, 180), Image.Resampling.NEAREST)
rotated = im.rotate(30, resample=Image.Resampling.BILINEAR,
                    expand=True, fillcolor=(35, 42, 50))

save("09_crop.png", crop)
save("09_small.png", np.asarray(small))
save("09_nearest_upscale.png", np.asarray(large))
save("09_rotated.png", np.asarray(rotated))
print("Crop shape:", crop.shape, "Rotated size:", rotated.size)
assert crop.shape == (80, 85, 3)
assert small.size == (120, 90)
```

Run: `python lesson09_geometry.py`.

**Expected result:** The cropped image has 80 rows and 85 columns. Downsampled image is 120×90, nearest-neighbor enlargement shows larger blocks; rotated image expands to contain the whole scene.

**Practice challenge:** Compare nearest-neighbor with bilinear when enlarging small. Why should a segmentation mask use nearest-neighbor?

---

## 10 — Capstone: count objects in a synthetic inspection image

**Goal:** Build a small inspection pipeline and verify detections against known labels.

### Key concept

Connected-component labeling groups neighboring foreground pixels. Four-connectivity uses left/right/up/down neighbors; eight-connectivity also uses diagonals. This algorithm uses a queue to visit each foreground component once, computes its area and bounding box, and rejects tiny components. Touching objects merge, and poor segmentation can split objects. This is a teaching prototype, not a validated industrial inspection system.

### Python example: `lesson10_object_count.py`

```python
from collections import deque
import numpy as np
from PIL import Image, ImageDraw
from dip_utils import objects_gray, open_mask, close_mask, save

g = objects_gray()
# Deterministic isolated bright specks in background.
g[5, 5] = 255
g[10, 225] = 255
g[160, 10] = 255
mask = close_mask(open_mask(g > 110))  # segment and clean

height, width = mask.shape
seen = np.zeros_like(mask, dtype=bool)
components = []

for y in range(height):
    for x in range(width):
        if not mask[y, x] or seen[y, x]:
            continue
        # Start one connected component at this foreground pixel.
        queue = deque([(y, x)])
        seen[y, x] = True
        area = 0
        x0 = x1 = x
        y0 = y1 = y

        while queue:
            cy, cx = queue.popleft()
            area += 1
            x0, x1 = min(x0, cx), max(x1, cx)
            y0, y1 = min(y0, cy), max(y1, cy)
            # Four-connected neighbors, inside image bounds.
            for ny, nx in ((cy-1,cx), (cy+1,cx), (cy,cx-1), (cy,cx+1)):
                if (0 <= ny < height and 0 <= nx < width
                        and mask[ny, nx] and not seen[ny, nx]):
                    seen[ny, nx] = True
                    queue.append((ny, nx))

        if area >= 100:  # Reject tiny regions
            components.append((area, (x0, y0, x1, y1)))

# Draw a colored box and index for every accepted component.
annotated = Image.fromarray(g).convert("RGB")
draw = ImageDraw.Draw(annotated)
for i, (area, box) in enumerate(components, start=1):
    draw.rectangle(box, outline=(20, 230, 90), width=2)
    draw.text((box[0], max(0, box[1]-12)), f"Object {i}",
              fill=(20, 230, 90))
    print(f"Object {i}: area={area} pixels, bbox={box}")

save("10_input.png", g)
save("10_mask.png", mask)
save("10_detected.png", np.asarray(annotated))
print("Object count:", len(components))
assert len(components) == 3  # Ground truth for this synthetic test
```

Run: `python lesson10_object_count.py`.

**Expected result:** Three accepted components, each with a measured area and bounding box. A bright box surrounds each object in 10_detected.png. The synthetic ground-truth count is 3.

**Practice challenge:** Add another separated shape to objects_gray() and update the expected count. Make two shapes touch and describe why the count changes. Try a different minimum area threshold.

---

## Capstone test plan

| Test image | Expected result |
|---|---|
| Default three separated bright objects | 3 accepted objects |
| Add isolated bright pixels | Still 3 after opening and minimum area filtering |
| Add one separated object larger than minimum area | 4 |
| Dark scene with no foreground | 0 |
| Two objects touch | They may merge into one component |
| Uniformly darker image | A fixed threshold may miss objects; adjust or evaluate Otsu |
| Tiny valid region | Can be discarded; choose minimum area carefully |

Submit source code, an input image you generated or have permission to process, results from each pipeline stage, object areas and bounding boxes, known ground-truth count, and a short explanation of errors and limitations. Do not treat this classroom prototype as a validated quality-control or safety system.

## Quick knowledge check

1. In NumPy, what does an RGB array shape (180, 240, 3) represent?
2. Why convert uint8 to floating-point before brightness multiplication?
3. What does a histogram bin count?
4. How do mean and median filters differ?
5. What assumption helps Otsu separate foreground from background?
6. What is the order of operations in opening?
7. Why compute Sobel gradients in a signed or floating-point type?
8. Which interpolation is appropriate for an integer label mask?
9. What kinds of objects can connected components merge?
10. Why compare object counts with known ground truth?

<details><summary>Answer key</summary>

1. Height 180, width 240, three color channels.
2. To avoid overflowing/wrapping the narrow integer representation.
3. Pixels within an intensity interval.
4. Mean averages neighboring values; median selects the middle sorted value and often resists impulse noise.
5. Foreground and background are distinct intensity groups.
6. Erosion then dilation.
7. Gradients may be negative and exceed 255.
8. Nearest-neighbor, to preserve integer category values.
9. Touching foreground objects connected according to the selected neighborhood.
10. A plausible-looking result may still overcount, miss objects or merge them; measured validation reveals errors.

</details>

## Troubleshooting

| Symptom | Check |
|---|---|
| ModuleNotFoundError | Activate the correct environment and install requirements.txt with its Python. |
| Wrong colors | Verify RGB channel order; OpenCV uses BGR by default for many read operations. |
| Unexpected dark or wrapped pixels | Use float/signed intermediate arithmetic, clip before converting to uint8. |
| Output folder appears empty | Run the script from the extracted folder; utilities save beside the source files in outputs/. |
| Object count incorrect | Inspect threshold mask, kernel size, connectivity, touching shapes and minimum area. |
| Filtering slow on large inputs | These explicit window examples target small educational images; use optimized libraries and chunking for larger inputs. |

## Next topics

OpenCV and SciPy optimized operations, color spaces (HSV, Lab), adaptive thresholding, frequency-domain filtering, convolution kernels, calibration, image registration, camera geometry, feature descriptors, segmentation metrics and supervised machine vision.

## References

- [NumPy array reference](https://numpy.org/doc/stable/reference/arrays.html)
- [NumPy sliding window views](https://numpy.org/doc/stable/reference/generated/numpy.lib.stride_tricks.sliding_window_view.html)
- [NumPy histogram](https://numpy.org/doc/stable/reference/generated/numpy.histogram.html)
- [Pillow Image module reference](https://pillow.readthedocs.io/en/stable/reference/Image.html)
- [Matplotlib documentation](https://matplotlib.org/stable/)

[Back to CMEEE](https://cmeee-oiu.github.io/)

