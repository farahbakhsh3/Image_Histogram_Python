# Image Histogram Python

Small Python examples that calculate and plot intensity histograms for sample images. The repository contains separate scripts for RGB channel histograms and grayscale intensity histograms.

## Scripts

### Colored images

Run:

```bash
python colored_images_histogram.py
```

The script reads `04.jpg` from the current working directory, displays the image, counts values for the three color channels, and plots separate red, green, and blue histograms with 256 bins per channel.

### Grayscale images

Run:

```bash
python grayed_images_histogram.py
```

The script reads `01.jpg`, converts the image to grayscale with scikit-image, scales it to 8-bit integer values, and plots a 256-bin intensity histogram alongside the original and grayscale images.

Run both commands from the repository root. The input image filenames are currently fixed in the scripts.

## Dependencies

The scripts use:

- Python 3
- NumPy
- Matplotlib
- scikit-image
- tqdm (used by the colored-image script)

Install the runtime packages with:

```bash
python -m pip install numpy matplotlib scikit-image tqdm
```

## Repository contents

- `colored_images_histogram.py` — per-channel RGB histogram.
- `grayed_images_histogram.py` — grayscale histogram.
- `01.jpg` through `04.jpg` — sample images used by the scripts.
- `LICENSE` — GNU General Public License v3.0.

## Notes and limitations

- The scripts are standalone examples rather than an installable package.
- Input paths and output behavior are hard-coded; plots are displayed interactively and are not saved automatically.
- The colored-image implementation assumes a three-channel RGB image with integer channel values in the range 0–255. Grayscale, RGBA, floating-point, or other image formats are not handled explicitly by that script.
- The repository does not include automated tests or a dependency lock file.

## License

Distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
