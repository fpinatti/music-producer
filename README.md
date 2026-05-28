# Music Creator Studio - YouTube & Suno.com Playwright Automation

A local web application that downloads YouTube videos, converts them to MP3 files, and automates uploading and song generation on Suno.com using Playwright.

## Prerequisites

1. **Node.js**: Version 18 or higher is required.
2. **ffmpeg**: Crucial for extracting MP3 audio from downloaded YouTube videos. 
   - **Debian/Ubuntu**: `sudo apt update && sudo apt install ffmpeg`
   - **macOS (Homebrew)**: `brew install ffmpeg`
   - **Windows (Chocolatey)**: `choco install ffmpeg`

## Getting Started

1. **Install Dependencies**:
   Navigate to the project folder and run:
   ```bash
   npm install
   ```

2. **Install Playwright Browsers**:
   Ensure Playwright has its browser binaries installed:
   ```bash
   npx playwright install chromium
   ```

3. **Start the Server**:
   Launch the Express backend:
   ```bash
   npm start
   ```
   You should see:
   ```
   ====================================================
   Music Producer Creator app listening on http://127.0.0.1:3000
   Security token generated and active.
   ====================================================
   ```

4. **Access the Dashboard**:
   Open your browser and navigate to:
   [http://127.0.0.1:3000](http://127.0.0.1:3000)

---

## How It Works

### Step 1: Download YouTube Audio
- Paste any YouTube video or share URL into the **YouTube Audio Downloader** panel.
- Click **Download & Extract MP3**.
- The app will automatically verify if `yt-dlp` is available on your path. If not found, it downloads the latest official `yt-dlp` executable safely into the `bin/` directory.
- `yt-dlp` fetches the audio track, and `ffmpeg` extracts it to a high-quality, uniquely named MP3 file inside the `downloads/` folder.
- Real-time download progress is streamed directly to the **Execution Terminal Output** panel in your browser via WebSockets.

### Step 2: Authenticate Suno.com
- Suno.com is protected by Cloudflare. To bypass bot-detection, we run a persistent browser context.
- Click **Open Suno to Authenticate** in the browser.
- A headful Chromium browser window will open at Suno's homepage.
- **Log in manually** using your preferred auth provider (Google, Discord, Apple, etc.).
- The terminal output will monitor your session. Once logged in, you can close the browser window (or it will auto-close when login page redirect is detected).
- Your session cookies and local storage are saved inside the local `.suno_browser_data/` folder. You only need to do this step once!

### Step 3: Run the Upload & Customize Automation
- Select your downloaded track from the dropdown.
- (Optional) Fill in a **Song Title**, **Style of Music**, and **Lyrics/Prompt**.
- Click **Upload to Suno & Configure**.
- Playwright will launch the browser using your saved session, navigate to the creation dashboard, upload the selected MP3, turn on "Custom Mode," and fill in your options automatically.
- The browser will remain open and pause for 20 seconds, allowing you to review the inputs and complete the song generation.

---

## Modifying Suno Selectors

Suno's user interface is subject to updates. If selectors change, you can easily adapt them in the automation script:
- Open [playwright-helper.js](file:///home/fpinatti/repos/music-producer/playwright-helper.js)
- Search for step markers (e.g., `// 2. Handle File Upload`, `// 3. Custom Mode Toggle`, `// 4. Fill Fields`).
- Update the selectors (e.g. `page.locator(...)`) to match the new Suno elements.

---

## Security Hardening Built-in

This application is built with security-first design patterns:
1. **CSRF Prevention**: A unique 256-bit API token is generated in memory on server startup. The frontend parses this token from the HTML body dataset and must include it in all POST request headers (`X-App-Token`). Other websites cannot spoof requests to your local server.
2. **Command Injection Prevention**: Spawns `yt-dlp` directly as a subprocess without executing inside a shell environment (`shell: false`). The user input URL is parsed using strict regex validation to isolate the 11-character video ID, reconstructing a clean canonical URL.
3. **Directory Traversal Prevention**: Downloaded tracks are stored using randomized UUID filenames (`crypto.randomUUID()`). Any file operations verify that the resolved path strictly starts with the local downloads directory sandbox boundaries.
4. **CORS Restrictions**: Express restricts origin requests to the local host and port to protect the APIs from cross-origin theft.
5. **No 0.0.0.0 Binding**: The server is explicitly bound to `127.0.0.1` (localhost) to prevent exposure to external network interfaces.
# music-producer
