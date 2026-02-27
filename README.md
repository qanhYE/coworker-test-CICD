# AI Co-Worker Chrome Extension

[![Version](https://img.shields.io/badge/version-1.0.5-blue.svg)](app/manifest.json)
[![Node](https://img.shields.io/badge/node-%3E%3D18-green.svg)](package.json)
[![License](https://img.shields.io/badge/license-Private-red.svg)](LICENSE)

## Overview

AI Co-Worker is a powerful Chrome extension that enables AI-powered browser automation. The extension provides a visual workflow builder (Mindflow), AI browser agents, and a comprehensive HTTP API for external control. It integrates with Google Drive for data storage and supports various automation tasks including web scraping, form filling, and task automation.

### Key Features

- 🤖 **AI Browser Agent**: Automate browser tasks using natural language commands
- 📊 **Mindflow Visual Builder**: Create custom automation workflows with a drag-and-drop interface
- 🔌 **Expose API**: HTTP API for external applications to control the browser
- ☁️ **Google Drive Integration**: Store and sync data with Google Drive
- 🎯 **Smart Automation**: Click, type, scroll, extract data, and more
- 📝 **Blockly Support**: Visual programming with Blockly blocks
- 🔄 **Session Management**: Track and manage automation sessions
- 📸 **Screenshot & DOM Access**: Capture screenshots and access page DOM

### Documentation

- 📖 **[User Guide (Vietnamese)](HUONG_DAN_SU_DUNG.md)** - Comprehensive usage guide in Vietnamese
- 🌐 **Support Center**: https://conductify.ai/help
- 🏪 **AI Marketplace**: Access pre-built AI agents and workflows

## Architecture

The code under `app/` is the working source. The `dist/` directory holds the built, production-ready extension that is loaded in Chrome or submitted to the Chrome Web Store.

## Quick Start

### Prerequisites

- **Node.js** ≥ 18 (LTS recommended). Earlier versions are untested.
- **npm** (bundled with Node.js).
- **Gulp CLI** (optional). Either install globally with `npm install --global gulp-cli` or use `npx`.

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd aicoworker
```

2. Install dependencies:
```bash
npm install
```

3. Build the extension:
```bash
npm run build
```

4. Load in Chrome:
   - Open `chrome://extensions`
   - Enable **Developer mode**
   - Click **Load unpacked** and select the `dist/` directory

## Development

### Build Commands

- **Build:** `npm run build` or `npx gulp build` - Generates minified assets in `dist/`
  - Copies static assets
  - Transpiles ES2015+ code from `app/scripts.babel/` to `app/scripts/`
  - Optimizes JavaScript with Terser
  - Minifies CSS and HTML

- **Watch mode:** `npx gulp watch` - Recompiles on changes and triggers livereload
  - Edit files in `app/scripts.babel/` during watch
  - Output is written to `app/scripts/`

- **Clean:** `npx gulp clean` - Removes build artifacts

- **Lint:** `npm run lint` - Runs ESLint on source files

### Development Workflow

For day-to-day development, you can load the `app/` folder directly to avoid rebuilding. However, production tests should always use the `dist/` output to catch bundling issues.

### Project Structure

```
aicoworker/
├── app/                      # Source files
│   ├── scripts.babel/        # ES2015+ source code (transpiled)
│   │   ├── blockly/          # Blockly visual programming
│   │   ├── content/          # Content scripts
│   │   ├── core/             # Core functionality
│   │   ├── features/         # Feature modules (Expose API, etc.)
│   │   ├── google/           # Google services integration
│   │   ├── libs/             # Library modules
│   │   └── ui/               # UI components
│   ├── scripts/              # Generated runtime scripts
│   ├── manifest.json         # Extension manifest (Manifest V3)
│   ├── panel.html            # Side panel UI
│   ├── popup.html            # Popup UI
│   └── options/              # Options page
├── dist/                     # Built extension (load this in Chrome)
├── run_chrome_scripts/       # Chrome launcher scripts for debugging
├── gulpfile.babel.js         # Build configuration
└── package.json              # Dependencies and scripts
```

## Usage

### Basic Usage

1. **Open Side Panel**: Click the extension icon or right-click on a page
2. **AI Co-Worker Chat**: Interact with AI to automate tasks
3. **Mindflow**: Create visual workflows for automation
4. **AI Browser Agent**: Use natural language to control the browser

### Expose API

The extension provides an HTTP API for external control. See the [User Guide](HUONG_DAN_SU_DUNG.md#api-và-tự-động-hóa) for detailed API documentation.

**Quick Start:**
1. Open side panel → Expose API tab
2. Generate or enter `serverId` and `secretKey`
3. Start the server
4. Use the endpoint URL to make API calls

**Example:**
```bash
curl https://chat.aicoworker.net/proxy/YOUR_SERVER_ID/status
```

### Google Drive Integration

1. Open extension popup → Settings
2. Click "Connect to Google Drive"
3. Authorize and select a folder
4. Data will be synced automatically

## Updating the Extension

### Making Changes

1. Edit source files in `app/scripts.babel/` or `app/`
2. Run `npm run build` to regenerate the distribution
3. Reload the extension in Chrome (`chrome://extensions` → Reload)

### Updating from Remote

If you receive updates from another branch or release:
1. Pull the latest changes
2. Run `npm install` to update dependencies
3. Run `npm run build` to rebuild
4. Reload the extension in Chrome

## Distribution

### Packaging for Chrome Web Store

1. Ensure `dist/` is up to date: `npm run build`
2. Package the extension: `npx gulp package`
   - Creates a versioned zip file: `ai-corworker-<version>.zip`
   - Version is read from `dist/manifest.json`
   - Output is written to `package/` directory
3. Upload to Chrome Web Store or distribute as needed

### Version Management

- Version is defined in `app/manifest.json`
- Update version before packaging
- Follow semantic versioning (major.minor.patch)

## Development Tools

### Chrome Launcher Scripts

Helper scripts to launch Chrome with debugging flags:
- **Linux/macOS**: `run_chrome_scripts/start_chrome_aiworker.sh`
- **Windows**: `run_chrome_scripts/start_chrome_aiworker.bat`

These scripts:
- Close existing Chrome instances
- Launch Chrome with debugging flags
- Load the extension automatically

**Note**: Update the script to point to your Chrome installation path if needed.

### Debugging

- **Extension Console**: `chrome://extensions` → Details → Inspect views
- **Background Script**: Service worker console
- **Content Scripts**: Page console (F12)
- **Side Panel**: Right-click in panel → Inspect

## Troubleshooting

### Common Issues

**Dependency Issues**
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
```

**Build Errors**
- Check Babel/Browserify stack traces
- Ensure syntax is supported by `@babel/preset-env`
- Verify all imports are correct
- Check `gulpfile.babel.js` for task configuration

**Permission Errors**
- Verify `dist/manifest.json` has required permissions
- Delete and reload the extension
- Check Chrome console for permission warnings

**Extension Not Loading**
- Ensure `dist/` directory is built (`npm run build`)
- Check `dist/manifest.json` is valid
- Verify Chrome version supports Manifest V3
- Check for errors in `chrome://extensions`

**API Not Working**
- Verify Expose API server is running
- Check `serverId` and `secretKey` are correct
- Ensure endpoint URL is accessible
- Check network connectivity to relay server

### Getting Help

- 📖 Check the [User Guide](HUONG_DAN_SU_DUNG.md) for detailed documentation
- 🌐 Visit [Support Center](https://conductify.ai/help)
- 📝 Review `gulpfile.babel.js` and `package.json` for configuration details
- 🔍 Check browser console and extension service worker logs

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

Private - All rights reserved

## Links

- 🌐 [Support Center](https://conductify.ai/help)
- 🏪 [AI Marketplace](https://market.conductify.ai)
- 📖 [User Guide (Vietnamese)](HUONG_DAN_SU_DUNG.md)

---

**Version**: 1.0.5  
**Last Updated**: 2024

"# coworker-test-CICD" 
