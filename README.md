SPLICE

======



OVERVIEW

--------

Splice is a desktop-first video editor designed so AI agents can drive it over MCP (Model Context Protocol). It combines CapCut-style ease of use with Premiere and VEGAS depth, local AI tools, and 156 MCP tools. Everything runs on your own computer.



KEY FEATURES

------------

- Desktop-first multi-track timeline video editing

- AI-agent-drivable editing workflow (156 MCP tools for import, cut, title, color, keyframes, sound, voice, previews, design checks, and exports)

- Local AI tooling including Hugging Face Transformers, Kokoro TTS (kokoro-js), Whisper, and WebGPU/ONNX Runtime support

- Browser and desktop media rendering via WebCodecs, WebGL2, and MediaBunny (AAC/MP3 encoders)

- GIF export (gifenc)

- Project chooser screen with Create project, canvas presets (16:9, 9:16, 1:1, 4:5, 21:9), search, grid/list views, export selected, recently deleted trash/restore, and Download Desktop App button

- Interchange support (FCPXML / OTIO)

- Optional extended desktop media format support via FFmpeg and ffprobe on PATH

- Built-in Node.js CommonJS static/SPA server (server.cjs) for serving the built web frontend



DEPENDENCIES (openframe-application/package.json)

-------------------------------------------------

Runtime dependencies:

- @huggingface/transformers (^4.3.1)

- @mediabunny/aac-encoder (1.61.6)

- @mediabunny/mp3-encoder (1.61.6)

- @tauri-apps/api (^2.12.3)

- @tauri-apps/plugin-dialog (^2.8.2)

- gifenc (^1.0.3)

- kokoro-js (^1.2.1)

- lucide-react (^1.56.0)

- mediabunny (1.61.6)

- react (^19.3.0)

- react-dom (^19.3.0)



Dev dependencies:

- @tauri-apps/cli (^2.12.2)

- @types/react (^19)

- @types/react-dom (^19)

- @vitejs/plugin-react (^6.1.2)

- typescript (^7.0.2)

- vite (^8.3.4)

- vitest (^5.0.4)



Rust / Tauri crates (src-tauri/Cargo.toml):

- tauri (v2)

- tauri-plugin-dialog (v2)

- tauri-build (v2, build-dependency)

- serde (v1, derive)

- serde_json (v1)

- sha2 (0.10)

- Windows targets: webview2-com (0.39), windows-core (0.62), windows-sys (0.61)

- Unix targets: libc (0.2)



SYSTEM PREREQUISITES

--------------------

1. Node.js and npm

2. Rust toolchain (required for desktop Tauri builds)

3. Tauri v2 OS-specific build prerequisites

4. Optional (recommended for desktop): FFmpeg and ffprobe on PATH



COMMANDS TO INSTALL, BUILD, AND START

-------------------------------------

From inside splice-main/openframe-application/:



1. Install dependencies:

   npm ci



2. Start the web frontend dev server (port 1420):

   npm run dev



3. Build the web frontend into ./dist:

   npm run build



4. Serve the built web frontend with Node server.cjs (default http://127.0.0.1:3000):

   npm start

   (or directly: node server.cjs)

   Optional environment variables:

   - PORT=8080 (change port)

   - HOST=0.0.0.0 (bind all interfaces)

   - ENABLE_COOP_COEP=1 (enable Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy: credentialless)

   - VITE_DESKTOP_DOWNLOAD_URL=https://your-site.com/splice-installer (set at build time before "npm run build" to point the Download Desktop App button to your installer URL)



5. Run the full desktop app (Tauri v2 + Rust + React):

   npm run tauri dev



6. Build the desktop installer/binary:

   npm run tauri build



7. Run unit tests:

   npm test



NOTE ON NODE SERVER.CJS

-----------------------

server.cjs serves the built React/TypeScript web frontend from ./dist using built-in Node.js modules (zero extra packages required). Full desktop features (local Rust commands, desktop MCP stdio bridge, and native FFmpeg/ffprobe hooks) require running via "npm run tauri dev" or a packaged desktop build from "npm run tauri build".



LICENSE

-------

GPL-3.0-only (see LICENSE file in the repository root).

