## Setup
```bash
git clone https://github.com/KanashiiDev/discord-music-rpc.git
cd discord-music-rpc
npm install
```

- **Start backend server**

  ```bash
  npm start
  ```

- **Start Electron app**

  ```bash
  npm run start:app
  ```

---

## Available NPM Scripts

### Start & Development

- **`npm start`**<br>
  Starts the Node.js backend server.

- **`npm run start:app`**<br>
  Launches the Electron application for desktop testing.

---

### Application Build

#### Windows

- **`npm run build:win`**<br>
  Builds a Windows 64-bit installer.

#### macOS

- **`npm run build:mac`**<br>
  Builds macOS app (Intel 64-bit).

- **`npm run build:mac:arm64`**<br>
  Builds macOS app (Apple Silicon).

- **`npm run build:mac:all`**<br>
  Builds both Intel and Apple Silicon versions.

- **`npm run build:mac:universal`**<br>
  Builds a universal macOS binary.

#### Linux

- **`npm run build:linux`**<br>
  Builds Linux app (64-bit, all formats).

- **`npm run build:linux:arm64`**<br>
  Builds Linux app (ARM64).

- **`npm run build:linux:all`**<br>
  Builds both x64 and ARM64 versions.

#### Linux Specific Formats

- **`npm run build:appImage`** / **`:arm64`** / **`:all`**<br>
  Builds AppImage format.

- **`npm run build:deb`** / **`:arm64`** / **`:all`**<br>
  Builds DEB package (Debian/Ubuntu).

- **`npm run build:rpm`** / **`:arm64`** / **`:all`**<br>
  Builds RPM package (Fedora/RHEL).

- `npm run build:ubuntu` = `build:deb`
- `npm run build:debian` = `build:deb`
- `npm run build:fedora` = `build:rpm`

---

### Browser Extension Build

- **`npm run build:chrome`**<br>
  Builds the Chrome extension.

- **`npm run build:firefox`**<br>
  Builds the Firefox extension.

- **`npm run build:extensions`**<br>
  Builds both Chrome and Firefox extensions.

---

### Browser Extension Packaging (ZIP)

- **`npm run pack:chrome`**<br>
  Packages Chrome extension as ZIP.

- **`npm run pack:firefox`**<br>
  Packages Firefox extension as ZIP.

- **`npm run pack:extensions`**<br>
  Packages both Chrome and Firefox extensions.

---

### Combined Build & Package

- **`npm run build-and-pack`**<br>
  Builds and packages both Chrome and Firefox extensions.

- **`npm run build-and-pack:chrome`**<br>
  Builds and packages Chrome extension only.

- **`npm run build-and-pack:firefox`**<br>
  Builds and packages Firefox extension only.

---

### Additional Commands

- **`npm run pack`**<br>
  Creates an unpacked Electron application directory (no installer).

- **`npm run clean`**<br>
  Removes build artifacts from `dist/` folder.

* **`npm run lint`**<br>
  Runs ESLint across the entire project to detect code quality issues.

* **`npm run lint:fix`**<br>
  Automatically fixes ESLint issues where possible.

* **`npm run lint:strict`**<br>
  Runs ESLint and fails if **any warnings** are found.

* **`npm run prettier:check`**<br>
  Checks code formatting using Prettier without making changes.

* **`npm run prettier:write`**<br>
  Formats all supported files using Prettier.

- **`npm run prepare-release`**<br>
  Builds extensions and prepares release files.