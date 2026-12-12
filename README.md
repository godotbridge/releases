# GodotBridge — Releases

The GodotBridge MCP server is published on [PyPI](https://pypi.org/project/godotbridge/).

## Quick install

```bash
pip install godotbridge
```

## Setup

1. **Install the Godot addon** — from the [Godot Asset Library](https://godotengine.org/asset-library/asset) (search "GodotBridge") or from [godotbridge/addon](https://github.com/godotbridge/addon)

2. **Install the MCP server** — with pip (see above)

3. **Register with your AI client:**

   **Claude Code:**
   ```bash
   claude mcp add godot-bridge -- godotbridge
   ```

   **Claude Desktop / Cursor / Windsurf:**
   ```json
   {
     "mcpServers": {
       "godot-bridge": {
         "command": "godotbridge"
       }
     }
   }
   ```

4. **Enable the plugin** in Godot: Project Settings > Plugins > GodotBridge > Enable

5. **Start building** — open a new AI session in your project folder

## Licensing

- **Lite (free)**: 96 tools across 14 categories — no license needed
- **Full ($29)**: All 345 tools across 36 categories — one-time purchase at [godotbridge.com](https://godotbridge.com)

Activate your license:
```bash
# Option A: environment variable (persistent)
set GODOT_MCP_LICENSE_KEY=YOUR-KEY-HERE

# Option B: via MCP tool (session only)
# Ask your AI: "activate_license with key YOUR-KEY-HERE"
```

## Links

- [Website](https://godotbridge.com)
- [Godot Addon](https://github.com/godotbridge/addon)
- [Report Issues](https://github.com/godotbridge/releases/issues)
