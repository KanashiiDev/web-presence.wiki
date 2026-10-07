## Setup

You need [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/) (which includes npm).

```bash
git clone https://github.com/KanashiiDev/web-presence.git
cd web-presence
npm install
```

- **Start the backend server**

  ```bash
  npm start
  ```

- **Start the Electron app**

  ```bash
  npm run start:app
  ```

---

## Available NPM Scripts

### Start & Development

| Command             | What it does                                          |
| ------------------- | ----------------------------------------------------- |
| `npm start`         | Starts the Node.js backend server                     |
| `npm run start:app` | Launches the Electron application for desktop testing |

---

### Desktop App Build

#### Windows

| Command             | What it does                      |
| ------------------- | --------------------------------- |
| `npm run build:win` | Builds a Windows 64-bit installer |

#### macOS

| Command                       | What it does                         |
| ----------------------------- | ------------------------------------ |
| `npm run build:mac`           | Builds the macOS app (Intel 64-bit)  |
| `npm run build:mac:arm64`     | Builds the macOS app (Apple Silicon) |
| `npm run build:mac:all`       | Builds both Intel and Apple Silicon  |
| `npm run build:mac:universal` | Builds a universal macOS binary      |

#### Linux

| Command                     | What it does                               |
| --------------------------- | ------------------------------------------ |
| `npm run build:linux`       | Builds the Linux app (64-bit, all formats) |
| `npm run build:linux:arm64` | Builds the Linux app (ARM64)               |
| `npm run build:linux:all`   | Builds both x64 and ARM64 versions         |

#### Linux-Specific Formats

Each format also has `:arm64` and `:all` variants (e.g., `build:deb:arm64`, `build:deb:all`).

| Command                  | What it does                       |
| ------------------------ | ---------------------------------- |
| `npm run build:appImage` | Builds AppImage                    |
| `npm run build:deb`      | Builds DEB package (Debian/Ubuntu) |
| `npm run build:rpm`      | Builds RPM package (Fedora/RHEL)   |

Aliases: `build:ubuntu` and `build:debian` run `build:deb`; `build:fedora` runs `build:rpm`.

---

### Browser Extension Build

| Command                    | What it does                              |
| -------------------------- | ----------------------------------------- |
| `npm run build:chrome`     | Builds the Chrome extension               |
| `npm run build:firefox`    | Builds the Firefox extension              |
| `npm run build:extensions` | Builds both Chrome and Firefox extensions |

### Browser Extension Packaging (ZIP)

| Command                   | What it does                          |
| ------------------------- | ------------------------------------- |
| `npm run pack:chrome`     | Packages the Chrome extension as ZIP  |
| `npm run pack:firefox`    | Packages the Firefox extension as ZIP |
| `npm run pack:extensions` | Packages both extensions              |

### Combined Build & Package

| Command                          | What it does                                           |
| -------------------------------- | ------------------------------------------------------ |
| `npm run build-and-pack`         | Builds and packages both Chrome and Firefox extensions |
| `npm run build-and-pack:chrome`  | Builds and packages the Chrome extension only          |
| `npm run build-and-pack:firefox` | Builds and packages the Firefox extension only         |

---

### Additional Commands

| Command                   | What it does                                                        |
| ------------------------- | ------------------------------------------------------------------- |
| `npm run pack`            | Creates an unpacked Electron application directory (no installer)   |
| `npm run clean`           | Removes build artifacts from the `dist/` folder                     |
| `npm run lint`            | Runs ESLint across the entire project to detect code quality issues |
| `npm run lint:fix`        | Automatically fixes ESLint issues where possible                    |
| `npm run lint:strict`     | Runs ESLint and fails if **any warnings** are found                 |
| `npm run prettier:check`  | Checks code formatting using Prettier without making changes        |
| `npm run prettier:write`  | Formats all supported files using Prettier                          |
| `npm run prepare-release` | Builds extensions and prepares release files                        |

---

## Built With

### Core Framework

- **[Electron](https://github.com/electron/electron)** - Cross-platform desktop application framework
- **[Electron Builder](https://github.com/electron-userland/electron-builder)** - Complete solution for packaging and distributing Electron applications

### System & Services

- **[Node.js](https://nodejs.org/)** - JavaScript runtime powering the backend services and build tooling
- **[Express](https://github.com/expressjs/express)** - Lightweight web server used for local RPC and extension communication
- **[cors](https://github.com/expressjs/cors)** - Middleware for enabling Cross-Origin Resource Sharing
- **[electron-updater](https://github.com/electron-userland/electron-builder/tree/master/packages/electron-updater)** - Auto-update solution for Electron applications
- **[electron-log](https://github.com/megahertz/electron-log)** - Persistent logging for Electron applications
- **[simple-json-db](https://github.com/nmaggioni/Simple-JSONdb)** - Lightweight JSON-based local storage for configuration and state

### Discord Integration

- **[@xhayper/discord-rpc](https://github.com/xhayper/discord-rpc)** - Discord Rich Presence client implementation

### UI Components

- **[CodeMirror](https://github.com/codemirror/codemirror5)** - In-browser code editor for advanced scripting
- **[SimpleBar](https://github.com/Grsmto/simplebar)** - Custom, cross-browser scrollbars
- **[Flatpickr](https://github.com/flatpickr/flatpickr)** - Lightweight date and time picker

### Build & Packaging

- **[Archiver](https://github.com/archiverjs/node-archiver)** - ZIP archive generation
- **[PostCSS](https://github.com/postcss/postcss)** & **[Autoprefixer](https://github.com/postcss/autoprefixer)** - CSS processing and automatic vendor prefixing
- **[Acorn](https://github.com/acornjs/acorn)** - JavaScript parser
- **[Pako](https://github.com/nodeca/pako)** - High-performance compression library
