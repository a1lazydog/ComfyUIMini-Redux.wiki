# Getting Started

This guide will help you set up and run ComfyUI Mini on your system.

## Prerequisites

Before you begin, make sure you have the following installed:

### Required Software

1. **ComfyUI** - The core AI image generation system
   - Minimum version: v0.2.2-50-7183fd1 (Sep. 18th release)
   - Download from: [ComfyUI GitHub](https://github.com/comfyanonymous/ComfyUI)
   - Follow the official ComfyUI installation guide

2. **Node.js** - JavaScript runtime
   - Version: 20.0.0 or higher
   - Download from: [Node.js official website](https://nodejs.org/)
   - Verify installation: `node --version`

3. **Package Manager** - NPM (comes with Node.js) or Yarn
   - NPM is recommended and tested
   - Yarn should work but hasn't been explicitly tested

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/a1lazydog/ComfyUIMini.git
cd ComfyUIMini
```

### Step 2: Install Dependencies

Using NPM (recommended):
```bash
npm install
```

Or using Yarn:
```bash
yarn install
```

### Step 3: Configure the Application

1. Copy the example configuration file:
   ```bash
   cp config/default.example.json config/default.json
   ```

2. Edit `config/default.json` to match your ComfyUI setup:
   ```json
   {
     "comfyUI": {
       "host": "localhost",
       "port": 8188,
       "protocol": "http"
     },
     "server": {
       "port": 3000,
       "host": "0.0.0.0"
     }
   }
   ```

### Step 4: Start ComfyUI

Make sure ComfyUI is running before starting ComfyUI Mini:

```bash
# Navigate to your ComfyUI directory
cd /path/to/ComfyUI

# Start ComfyUI (method depends on your installation)
python main.py
```

### Step 5: Start ComfyUI Mini

In a new terminal, start the ComfyUI Mini server:

```bash
# Navigate back to ComfyUI Mini directory
cd /path/to/ComfyUI Mini

# Start the development server
npm run dev
```

Or use the provided scripts:
- **Windows**: `scripts/start.bat`
- **Linux/Mac**: `scripts/start.sh`

## Accessing the Application

Once both ComfyUI and ComfyUI Mini are running:

1. **Local Access**: Open your browser and go to `http://localhost:3000`
2. **Network Access**: Other devices on your network can access via `http://[YOUR_PC_IP]:3000`

## Mobile Setup

### PWA Installation (Progressive Web App)

1. Open ComfyUI Mini in your mobile browser
2. Look for the "Add to Home Screen" option in your browser menu
3. Follow the prompts to install the PWA
4. The app will now work like a native mobile application

### Network Configuration

To access from mobile devices:

1. **Find your PC's IP address**:
   - Windows: `ipconfig` in Command Prompt
   - Linux/Mac: `ifconfig` or `ip addr` in Terminal

2. **Ensure both devices are on the same network**

3. **Access via mobile browser**: `http://[YOUR_PC_IP]:3000`

## Troubleshooting

### Common Issues

**ComfyUI not found**
- Ensure ComfyUI is running on the correct port (default: 8188)
- Check the configuration in `config/default.json`

**Cannot connect from mobile**
- Verify both devices are on the same network
- Check Windows Firewall settings
- Ensure the server is bound to `0.0.0.0` in config

**Port already in use**
- Change the port in `config/default.json`
- Or stop the process using the current port

**Node.js version issues**
- Update Node.js to version 20.0.0 or higher
- Use a Node version manager like `nvm` if needed

### Getting Help

If you encounter issues:

1. Check the [FAQ section](https://github.com/a1lazydog/ComfyUIMini?tab=readme-ov-file#faq) in the README
2. Review the console output for error messages
3. Ensure all prerequisites are met
4. Check that ComfyUI is working independently

## Next Steps

Once you have ComfyUI Mini running:

1. **Import Workflows**: Drag and drop JSON workflow files
2. **Configure Inputs**: Set up your preferred input values
3. **Generate Images**: Start creating with your workflows
4. **Browse Gallery**: View your generated images and videos
5. **Monitor Queue**: Track generation progress

## Configuration Options

For advanced users, you can customize various settings in `config/default.json`:

### Server Configuration
- `app_port`: The port number for the ComfyUI Mini server (default: 3000)
- `comfyui_url`: The URL where ComfyUI is running (default: "http://127.0.0.1:8188")
- `comfyui_ws_url`: WebSocket URL for real-time communication with ComfyUI (default: "ws://127.0.0.1:8188")
- `reject_unauthorised_cert`: Whether to reject unauthorized SSL certificates (default: true)

### Workflow Management
- `auto_convert_comfyui_workflows`: Enable/disable automatic workflow conversion (default: true)
- `hide_all_input_on_auto_covert`: Hide all inputs by default when auto-converting workflows (default: false)

### Gallery Features
- `enable_gallery_delete`: Enable the ability to delete images from the gallery (default: false)
- `output_dir`: Path to your ComfyUI output folder where generated images are stored

### Logging Options
The `optional_log` section controls detailed logging for debugging:
- `generation_finish`: Log when image generation completes (default: true)
- `queue_image`: Log queue image operations (default: false)
- `fetch_queue`: Log queue fetching operations (default: false)
- `fetch_history`: Log history fetching operations (default: false)

### Developer Settings
- `developer.min_comfyui_version`: Minimum required ComfyUI version (default: "v0.2.2-50-7183fd1")

### Example Configuration
```json
{
    "app_port": 3000,
    "comfyui_url": "http://127.0.0.1:8188",
    "comfyui_ws_url": "ws://127.0.0.1:8188",
    "reject_unauthorised_cert": true,
    "optional_log": {
        "generation_finish": true,
        "queue_image": false,
        "fetch_queue": false,
        "fetch_history": false
    },
    "auto_convert_comfyui_workflows": true,
    "hide_all_input_on_auto_covert": false,
    "enable_gallery_delete": false,
    "output_dir": "C:\\path\\to\\comfyui\\output\\folder",
    "developer": {
        "min_comfyui_version": "v0.2.2-50-7183fd1"
    }
}
```

**Note**: On Windows, use double backslashes (`\\`) in file paths, or forward slashes (`/`) which also work.