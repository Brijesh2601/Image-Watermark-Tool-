# Image Watermark Tool 🖼️

A simple Python script to add watermarks to multiple images at once.

## Features

- Batch process multiple images in a folder
- Automatic watermark sizing (8% of image width)
- Watermark positioned in bottom-right corner
- Supports PNG and JPG formats
- Preserves original image quality

## Requirements

- Python 3.x
- Pillow (PIL)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/image-watermark-tool.git
cd image-watermark-tool
```

2. Install required dependencies:
```bash
pip install Pillow
```

## Usage

1. Run the script:
```bash
python watermark.py
```

2. Enter the folder path containing your images when prompted
3. Enter the path to your watermark image
4. Watermarked images will be saved in an `output` folder

## Example

```
Enter folder path: /path/to/your/images
Enter watermark image path: /path/to/watermark.png
✓ Saved: output/image1.jpg
✓ Saved: output/image2.png
✓ Processing complete! 2 images watermarked.
```

## How It Works

- The watermark is automatically resized to 8% of the base image width
- It's placed 20 pixels from the bottom-right corner
- Original images remain unchanged
- Output images are saved in an `output` subdirectory

## Supported Formats

- PNG
- JPG/JPEG

## License

MIT License - feel free to use this project however you'd like!

## Contributing

Pull requests are welcome! Feel free to submit issues for bugs or feature requests.
