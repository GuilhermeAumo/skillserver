<div align="center">
  <img src="pkg/web/ui/images/logo.png" alt="SkillServer Logo" width="200">
</div>

An MCP/REST server with WebUI serving as a centralized skills database for AI Agents. It manages "Skills" (directory-based with SKILL.md files) stored in a local directory, following the [Agent Skills specification](https://agentskills.io).

## Features

- **MCP Server**: Provides tools for AI agents to list, search, read skills, and access skill resources
- **Web Interface**: Local web UI for creating, editing, and organizing skills with resource management
- **Git Synchronization**: Automatically syncs with Git repositories (skills from repos are read-only)
- **Full-Text Search**: Powered by Bleve for fast skill searching
- **Resource Management**: Support for scripts, references, and assets directories per skill
- **Agent Skills Spec Compliant**: Full support for the Agent Skills specification format

<img width="580" alt="Screenshot 2026-01-28 at 11-08-16 skillserver" src="https://github.com/user-attachments/assets/c8db8890-b888-4354-8e7e-0d2a8c37af04" />

## Installation

### From Source

```bash
git clone https://github.com/mudler/skillserver
cd skillserver
make build
```

### Using Docker

```bash
docker pull ghcr.io/mudler/skillserver:latest
```

## Configuration

SkillServer supports both **environment variables** and **command-line flags**. Flags take precedence over environment variables.

### Environment Variables

| Variable | Alternative | Default | Description |
|----------|-------------|---------|-------------|
| `SKILLSERVER_DIR` | `SKILLS_DIR` | `./skills` | Directory to store skills |
| `SKILLSERVER_PORT` | `PORT` | `8080` | Port for the web server |
| `SKILLSERVER_GIT_REPOS` | `GIT_REPOS` | (empty) | Comma-separated Git repository URLs |
| `SKILLSERVER_MCP_TRANSPORT` | (none) | `stdio` | MCP transport to expose: `stdio` or `http` (Streamable HTTP) |
| `SKILLSERVER_MCP_HTTP_PATH` | (none) | `/mcp` | URL path at which the MCP Streamable HTTP handler is mounted (when transport is `http`) |
| `SKILLSERVER_ENABLE_LOGGING` | (none) | `false` for `stdio`, `true` for `http` | Enable logging to stderr (disabled by default on `stdio` to avoid interfering with the MCP protocol) |

### Command-Line Flags

| Flag | Description |
|------|-------------|
| `--dir` | Directory to store skills (overrides `SKILLSERVER_DIR` or `SKILLS_DIR`) |
| `--port` | Port for the web server (overrides `SKILLSERVER_PORT` or `PORT`) |
| `--git-repos` | Comma-separated list of Git repository URLs (overrides `SKILLSERVER_GIT_REPOS` or `GIT_REPOS`) |
| `--mcp-transport` | MCP transport: `stdio` (default) or `http` (Streamable HTTP, mounted on the web server at `--mcp-http-path`). Overrides `SKILLSERVER_MCP_TRANSPORT` |
| `--mcp-http-path` | URL path to mount the MCP Streamable HTTP handler at when `--mcp-transport=http` (default `/mcp`). Overrides `SKILLSERVER_MCP_HTTP_PATH` |
| `--enable-logging` | Enable logging to stderr (overrides `SKILLSERVER_ENABLE_LOGGING`). Default: false for `stdio` transport, true for `http` transport |

## Usage

### Basic Usage

```bash
# Using defaults
./skillserver

# Using environment variables
export SKILLSERVER_DIR=/path/to/skills
export SKILLSERVER_PORT=9090
./skillserver

# Using command-line flags
./skillserver --dir /path/to/skills --port 9090

# Using both (flags override env vars)
export SKILLSERVER_PORT=8080
./skillserver --port 9090  # Will use 9090

# Enable logging (useful for debugging, but disabled by default to avoid interfering with MCP stdio)
./skillserver --enable-logging
# Or using environment variable
export SKILLSERVER_ENABLE_LOGGING=true
./skillserver
```

### With Git Synchronization

```bash
# Using environment variable
export SKILLSERVER_GIT_REPOS="https://github.com/user/repo1.git,https://github.com/user/repo2.git"
./skillserver

# Using command-line flag
./skillserver --git-repos "https://github.com/user/repo1.git,https://github.com/user/repo2.git"
```

Note: there is no specific layout that the repository needs to follow. The only requirements is that in every skill you have a `SKILL.md` file, and that gets scanned automatically.

See [here](https://github.com/anthropics/skills) for an example repository.

### Docker Usage

```bash
# Using environment variables
docker run -p 8080:8080 \
  -e SKILLSERVER_DIR=/app/skills \
  -e SKILLSERVER_PORT=8080 \
  -e SKILLSERVER_GIT_REPOS="https://github.com/user/repo.git" \
  -v $(pwd)/skills:/app/skills \
  ghcr.io/mudler/skillserver:latest

# Using command-line flags
docker run -p 8080:8080 \
  -v $(pwd)/skills:/app/skills \
  ghcr.io/mudler/skillserver:latest \
  --dir /app/skills --port 8080 --git-repos "https://github.com/user/repo.git"
```

## MCP Transports

SkillServer can expose its MCP interface over two transports:

- **stdio** (default): the MCP server runs on the main thread using stdin/stdout, the standard transport for locally spawned MCP subprocesses (Claude Desktop, Cline, Wiz, LocalAI, etc.). The web UI / REST API still run on `--port` alongside it.
- **http** (Streamable HTTP, [spec 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http)): the MCP server is exposed as an HTTP endpoint mounted on the same web server, at `--mcp-http-path` (default `/mcp`). This lets remote clients and sidecars connect to a long-running SkillServer over the network without spawning a subprocess.

Select the transport with `--mcp-transport=stdio|http` or `SKILLSERVER_MCP_TRANSPORT`.

### Streamable HTTP Example

```bash
./skillserver --mcp-transport=http --port=8080
# MCP endpoint:  http://localhost:8080/mcp
# Web UI / REST: http://localhost:8080/
```

With Docker:

```bash
docker run -i --rm -p 8080:8080 \
  -e SKILLSERVER_MCP_TRANSPORT=http \
  -e SKILLSERVER_DIR=/app/skills \
  -e SKILLSERVER_PORT=8080 \
  -v $(pwd)/skills:/app/skills \
  ghcr.io/mudler/skillserver:latest
```

Quick sanity check with `curl` (the MCP Streamable HTTP transport requires `Accept: application/json, text/event-stream`):

```bash
curl -N -X POST http://localhost:8080/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0.1"}}}'
```

The server responds with an SSE `message` event carrying the JSON-RPC result and returns an `Mcp-Session-Id` header that subsequent requests must echo back via the `Mcp-Session-Id` header.

## MCP Client Configuration

SkillServer runs as an MCP server over stdio by default, making it compatible with any MCP client. For clients that speak Streamable HTTP, point them at `http://<host>:<port>/mcp` when running with `--mcp-transport=http`. Examples below use the stdio transport.

**Note:** When running over stdio, logging is disabled by default to avoid interfering with the protocol — enable it only for debugging. On the http transport, logging is enabled by default.

### [Wiz](https://github.com/mudler/wiz)

Add SkillServer to your Wiz configuration file (typically `~/.config/wiz/config.yaml` or similar):

```yaml
mcp_servers:
  skillserver:
    command: docker
    args:
      - "run"
      - "-i"
      - "--rm"
      - "-v"
      - "/host/path/to/skills:/app/skills"
      - "ghcr.io/mudler/skillserver:latest"
    env:
      SKILLSERVER_DIR: "/app/skills"
      SKILLSERVER_PORT: "9090"
      # Optional: Git repositories to sync
      # SKILLSERVER_GIT_REPOS: "https://github.com/user/repo.git"
      # Enable logging for debugging (default: false, disabled to avoid interfering with MCP stdio)
      # SKILLSERVER_ENABLE_LOGGING: "true"
```

### [LocalAI](https://github.com/mudler/LocalAI)

Add SkillServer to your LocalAI MCP configuration (typically in your LocalAI model config file):

```yaml
mcp:
  stdio: |
    {
      "mcpServers": {
        "skillserver": {
          "command": "docker",
          "args": [
            "run", "-i", "--rm",
            "-v", "/host/path/to/skills:/app/skills",
            "-e", "SKILLSERVER_DIR=/app/skills",
            "-e", "SKILLSERVER_PORT=9090",
            "ghcr.io/mudler/skillserver:latest"
          ]
        }
      }
    }
```

With Git synchronization:

```yaml
mcp:
  stdio: |
    {
      "mcpServers": {
        "skillserver": {
          "command": "docker",
          "env": {
            "SKILLSERVER_DIR": "/app/skills",
            "SKILLSERVER_PORT": "9090",
            "SKILLSERVER_GIT_REPOS": "https://github.com/user/repo.git"
          },
          "args": [
            "run", "-i", "--rm",
            "-v", "/host/path/to/skills:/app/skills",
            "-e", "SKILLSERVER_DIR",
            "-e", "SKILLSERVER_PORT",
            "-e", "SKILLSERVER_GIT_REPOS",
            "ghcr.io/mudler/skillserver:latest"
          ]
        }
      }
    }
```

### Claude Desktop

Add SkillServer to your Claude Desktop MCP configuration (typically `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS or `%APPDATA%\Claude\claude_desktop_config.json` on Windows):

```json
{
  "mcpServers": {
    "skillserver": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-v", "/host/path/to/skills:/app/skills",
        "ghcr.io/mudler/skillserver:latest"
      ],
      "env": {
        "SKILLSERVER_DIR": "/app/skills",
        "SKILLSERVER_PORT": "9090",
        "SKILLSERVER_GIT_REPOS": "https://github.com/user/repo.git"
      }
    }
  }
}
```

### Cline / Other MCP Clients

Most MCP clients support stdio-based servers. Configure SkillServer using Docker:

```yaml
# Generic MCP client configuration
mcp_servers:
  skillserver:
    command: docker
    args:
      - "run"
      - "-i"
      - "--rm"
      - "-v"
      - "/host/path/to/skills:/app/skills"
      - "ghcr.io/mudler/skillserver:latest"
    env:
      SKILLSERVER_DIR: "/app/skills"
      SKILLSERVER_PORT: "9090"
```

**Using the binary directly** (if you prefer not to use Docker):

```yaml
mcp_servers:
  skillserver:
    command: /path/to/skillserver
    args: []  # Optional command-line arguments
    env:      # Optional environment variables
      SKILLSERVER_DIR: "/path/to/skills"
      SKILLSERVER_PORT: "9090"
```

## Skill Format

Skills follow the [Agent Skills specification](https://agentskills.io). Each skill is a directory containing:

- **SKILL.md** (required): Markdown file with YAML frontmatter containing:
  - `name` (required): Skill name matching directory name
  - `description` (required): Description of what the skill does
  - `license` (optional): License information
  - `compatibility` (optional): Environment requirements
  - `metadata` (optional): Additional metadata
  - `allowed-tools` (optional): Pre-approved tools

- **scripts/** (optional): Executable code (Python, Bash, JavaScript, etc.)
- **references/** (optional): Additional documentation files
- **assets/** (optional): Static resources (templates, images, data files)

Example structure:
```
my-skill/
├── SKILL.md
├── scripts/
│   └── process.py
├── references/
│   └── API.md
└── assets/
    └── template.docx
```

## API Endpoints

### REST API

#### Skills
- `GET /api/skills` - List all skills (local and from git repos)
- `GET /api/skills/:name` - Get skill content
- `POST /api/skills` - Create new skill
- `PUT /api/skills/:name` - Update skill (blocks read-only skills)
- `DELETE /api/skills/:name` - Delete skill (blocks read-only skills)
- `GET /api/skills/search?q=query` - Search skills

#### Resources
- `GET /api/skills/:name/resources` - List all resources (scripts, references, assets)
- `GET /api/skills/:name/resources/*` - Get/download a resource file
- `POST /api/skills/:name/resources` - Upload/create a resource (multipart/form-data or JSON)
- `PUT /api/skills/:name/resources/*` - Update a resource file
- `DELETE /api/skills/:name/resources/*` - Delete a resource

### MCP Tools

#### Skills
- `list_skills` - List all available skills (returns skill IDs for use with read_skill)
- `read_skill` - Read the full content of a skill by its ID
- `search_skills` - Search for skills by query string

#### Resources
- `list_skill_resources` - List all resources (scripts, references, assets) in a skill
- `read_skill_resource` - Read the content of a resource file (UTF-8 for text, base64 for binary, max 1MB)
- `get_skill_resource_info` - Get metadata about a resource without reading content

## Web Interface

The web UI provides a user-friendly interface for managing skills:

### Skill Management
- **Create Skills**: Create new skills with proper frontmatter validation
- **Edit Skills**: Edit skill content and metadata (read-only for git repo skills)
- **Delete Skills**: Delete local skills (read-only skills cannot be deleted)
- **Search**: Full-text search across all skills

### Resource Management
- **Upload Resources**: Upload files to scripts/, references/, or assets/ directories
- **View Resources**: Click text files to view/edit, binary files to download
- **Edit Resources**: Edit text-based resources (scripts, markdown references)
- **Delete Resources**: Remove resources from skills (read-only skills protected)

### Features
- **Read-Only Indicators**: Skills from git repositories are clearly marked and protected
- **Real-time Validation**: Skill name validation according to Agent Skills spec
- **Resource Browser**: Organized view of scripts, references, and assets per skill
- **Tabbed Interface**: Switch between skill content and resources

Access the web UI at `http://localhost:8080` (or your configured port).

## Development

### Building

```bash
make build
```

### Testing

```bash
make test
```

### Running

```bash
make run
```

### Docker Build

```bash
make docker-build
```

## License

MIT
