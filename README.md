# Text to Colorgrid 🎨

Convert text, lyrics, or any message into a beautiful colorful grid image. Decode images back to the original text.

![Example Output](download.png)

## Features

- **Encode**: Transform any text into a visually unique color grid
- **Decode**: Extract hidden text from colorgrid images
- **Copy to Clipboard**: Share your colorgrids easily
- **Download PNG**: Save high-quality images
- **Unicode Support**: Works with international characters
- **Zero Dependencies**: Pure HTML/CSS/JavaScript

## How It Works

1. **Text → Bits**: Each character is converted to its 16-bit Unicode value
2. **Bits → Colors**: Every 3 bits maps to one of 8 colors
3. **Colors → Grid**: Colors are arranged in a square grid
4. **Header**: First 32 bits store the text length for accurate decoding

### Color Palette (8 colors = 3 bits each)

| Index | Color   | Binary |
|-------|---------|--------|
| 0     | White   | 000    |
| 1     | Black   | 001    |
| 2     | Red     | 010    |
| 3     | Green   | 011    |
| 4     | Blue    | 100    |
| 5     | Yellow  | 101    |
| 6     | Magenta | 110    |
| 7     | Cyan    | 111    |

## Setup

**No installation required!** Just open `index.html` in any modern browser.

```bash
# Option 1: Direct file open
# Just double-click index.html

# Option 2: Local server (optional, for development)
npx serve .
# or
python -m http.server 8000
```

## Usage

### Encoding Text

1. Open `index.html` in your browser
2. Paste your text/lyrics in the text area
3. Click "Generate Colorgrid"
4. Download or copy the image

### Decoding Images

1. Click the "Decode Image" tab
2. Upload a colorgrid image (drag & drop supported)
3. Click "Decode Image"
4. View the extracted text

## Sample Files

The project includes sample lyrics for testing:

- `yellowsubmarine-beatles.txt` - Yellow Submarine by The Beatles
- `photograph-nickelback.txt` - Photograph by Nickelback
- `howyouremindme-nickelback.txt` - How You Remind Me by Nickelback
- `onelastbreath-creed.txt` - One Last Breath by Creed

## Technical Details

- **Cell Size**: 4×4 pixels per color cell
- **Bits per Character**: 16 (Unicode support)
- **Bits per Color**: 3 (8 colors)
- **Grid Shape**: Square (padded with white)
- **Image Format**: PNG (lossless, important for decoding)

## Limitations

- **Lossy formats**: JPEG compression will break decoding
- **Scaling**: Resized images may not decode correctly
- **Maximum text**: ~16 million characters (32-bit length header)

## Browser Support

Works in all modern browsers:
- Chrome/Edge
- Firefox
- Safari
- Opera

## License

MIT License - Use freely for any purpose.

---

*Part of the dc-* collection of web tools*
