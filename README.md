# Mask-extractor

A Python/Pillow tool that extracts the alpha (transparency) channel from PNG files and saves each one as a separate mask image. It saved a ton of time while texturing.

![mask-extractor demo](docs/mask_extractor.gif)

## Features

- Processes every `.png` file in the current directory in one run
- Saves masks to a `masks/` folder, created automatically
- Names output files `<original_name>_mask.png`

## Requirements

- Python 3.8+
- Pillow (listed in `requirements.txt`)

## Installation

```bash
git clone https://github.com/pawelgrabacki/mask-extractor.git
cd mask-extractor
pip install -r requirements.txt
```

## Usage

1. Place `src/mask_extractor.py` in the folder with your PNG files.
2. Run it:

```bash
python mask_extractor.py
```

3. Collect your masks from the `masks/` folder.

## Notes

- Only the top level of the current folder is scanned, not subfolders.
- Images without transparency produce solid white masks.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.