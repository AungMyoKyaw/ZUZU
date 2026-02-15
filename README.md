# ZUZU

> A Chrome extension for converting between Zawgyi and Unicode Myanmar text

[![code style: prettier][prettier]][prettier-url]
[![contributions welcome][contri]][contri-url]
[![License: MIT][license]][license-url]

<img src="./icon48.png" alt="ZUZU Chrome Extension" align="center">

## Features

- Auto-detect and convert between Zawgyi and Unicode
- One-click conversion with automatic copy to clipboard
- "Magic" mode - shows both Zawgyi and Unicode side by side
- Toggle between Zawgyi-first or Unicode-first conversion order
- Lightweight and fast

## Installation

Install from the Chrome Web Store: [ZUZU Extension][webstore-url]

## Usage

1. Click the ZUZU icon in your Chrome toolbar
2. Paste or type Myanmar text in the text area
3. Click **Convert** to auto-detect and convert the text
4. Click **Magic** to see both Zawgyi and Unicode versions
5. The converted text is automatically copied to your clipboard

### Options

- Click the heading to toggle between "Zg<=>Uni" and "Uni<=>Zg" modes
- Access extension options to set the default conversion order

## Development

### Prerequisites

- A Chromium-based browser (Chrome, Edge, Brave, etc.)

### Local Development

1. Clone the repository
   ```bash
   git clone https://github.com/AungMyoKyaw/ZUZU.git
   cd ZUZU
   ```

2. Load the extension in Chrome
   - Open `chrome://extensions/`
   - Enable "Developer mode"
   - Click "Load unpacked"
   - Select the ZUZU folder

### Project Structure

```
ZUZU/
  |-- manifest.json     # Chrome extension manifest
  |-- index.html        # Popup UI
  |-- options.html      # Options page
  |-- js/
  |   |-- index.js      # Main conversion logic
  |   |-- option.js     # Options page logic
  |   |-- jquery.min.js # jQuery library
  |   |-- clipboard.min.js # Clipboard library
  |-- css/
  |   |-- bootstrap.min.css # Bootstrap styles
  |-- icon16.png        # Extension icons
  |-- icon48.png
  |-- icon128.png
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see the [LICENSE](LICENSE) file for details.

## Author

Aung Myo Kyaw - [GitHub](https://github.com/AungMyoKyaw)

[webstore-url]: https://chrome.google.com/webstore/detail/zuzu/bihjcllopggkliknhhboemalejjkbhao
[contri]: https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square
[contri-url]: https://github.com/AungMyoKyaw/ZUZU/issues
[license]: https://img.shields.io/badge/License-MIT-brightgreen.svg?style=flat-square
[license-url]: https://opensource.org/licenses/MIT
[prettier]: https://img.shields.io/badge/code_style-prettier-ff69b4.svg?style=flat-square
[prettier-url]: https://github.com/prettier/prettier
