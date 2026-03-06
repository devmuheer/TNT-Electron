# TNT-Electron — Project Overview

## What Is This Project?

**TNT (Traceability & Tracking)** is an industrial-grade desktop application for **product traceability, QR/barcode label generation, and printer control** in manufacturing environments. It is built as an Electron app with a React frontend and a Python backend that communicates with **Sojet industrial printers** via a TCP-JSON protocol.

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Desktop Shell | **Electron 35** | Cross-platform native window, IPC, auto-updates |
| Frontend | **React 19** + **TypeScript** | UI components & views |
| State Management | **Redux Toolkit** + **redux-persist** | Persisted global state (auth) |
| Routing | **React Router DOM 7** (MemoryRouter) | In-app navigation |
| Charts | **Recharts 3** | Dashboard & report visualizations |
| QR Codes | **qrcode.react** | In-app QR code preview rendering |
| Notifications | **react-hot-toast** | Toast-based user feedback |
| Build System | **Webpack 5** + **ts-loader** + **Sass** | Bundling, HMR, CSS modules |
| Backend Scripts | **Python 3** | Printer communication, label creation |
| Printer Protocol | **TCP-JSON** (custom Sojet protocol) | Direct printer control over LAN |
| Database (planned) | **Sequelize** + **PostgreSQL** | Data persistence (dependency present, not yet wired) |
| Packaging | **electron-builder** | NSIS (Windows), DMG (macOS), AppImage (Linux) |

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Electron Main Process               │
│  ┌────────────┐  ┌───────────────────────────────┐  │
│  │  main.ts   │  │  IPC Handlers:                │  │
│  │  (window,  │  │  • run-python                 │  │
│  │   menu,    │  │  • execute-python             │  │
│  │   updates) │  │  • get-printer-config         │  │
│  │            │  │  • save-printer-config        │  │
│  └────────────┘  └──────────────┬────────────────┘  │
│                                 │ child_process      │
│                                 ▼                    │
│                    ┌─────────────────────┐           │
│                    │  Python Scripts     │           │
│                    │  (print_label.py,   │           │
│                    │   run_command.py,   │           │
│                    │   sojet_client.py)  │           │
│                    └────────┬────────────┘           │
│                             │ TCP Socket             │
│                             ▼                        │
│                    ┌─────────────────────┐           │
│                    │  Sojet Printer      │           │
│                    │  172.16.0.55:9944   │           │
│                    └─────────────────────┘           │
└──────────────────────────┬──────────────────────────┘
                           │ preload.ts (contextBridge)
                           ▼
┌─────────────────────────────────────────────────────┐
│              Electron Renderer Process               │
│  ┌──────────────────────────────────────────────┐   │
│  │  React App (App.tsx)                         │   │
│  │  ├── Redux Store (redux-persist)             │   │
│  │  ├── Toaster (react-hot-toast)               │   │
│  │  └── Routes                                  │   │
│  │      ├── AuthRoutes → Login                  │   │
│  │      └── UnAuthRoutes (after login)          │   │
│  │          ├── Dashboard                       │   │
│  │          ├── Camera Data Capture             │   │
│  │          ├── Printing Module                 │   │
│  │          ├── Print History                   │   │
│  │          ├── Reports                         │   │
│  │          ├── Data Synchronization            │   │
│  │          └── Camera Configuration            │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
tnt/
├── src/
│   ├── main/                          # Electron main process
│   │   ├── main.ts                    # App entry, IPC handlers, window creation
│   │   ├── preload.ts                 # Context bridge (exposes electron API)
│   │   ├── menu.ts                    # Native menu builder
│   │   └── util.ts                    # HTML path resolver
│   ├── renderer/                      # React frontend
│   │   ├── App.tsx                    # Root component (Provider, Toaster, Routes)
│   │   ├── index.tsx                  # ReactDOM entry
│   │   ├── Views/                     # Page-level components
│   │   │   ├── dashboard/             # Production monitoring dashboard
│   │   │   ├── printing-module/       # QR code generation & print control
│   │   │   ├── camera-data-capture/   # Live camera feed & detection
│   │   │   ├── print-history/         # Print job records & filtering
│   │   │   ├── reports/               # Analytics charts & export
│   │   │   ├── data-synchronization/  # Server sync management
│   │   │   ├── camera-configuration/  # Camera device settings
│   │   │   └── login/                 # Authentication page
│   │   ├── redux/                     # State management
│   │   │   ├── store.js              # Redux store + persistor
│   │   │   ├── reducer/reducer.js    # Root reducer (persisted)
│   │   │   └── actions/              # Action creators
│   │   ├── routes/                    # Routing configuration
│   │   │   ├── routes.js             # Auth gate (checks localStorage)
│   │   │   ├── AuthRoutes/           # Login-only route
│   │   │   └── UnAuthRoutes/         # Main app layout + sidebar + all routes
│   │   └── libraries-configuration/   # Axios setup & API method constants
│   └── __tests__/                     # Jest test files
├── python/                            # Python printer backend
│   ├── create_message/                # Core printer communication scripts
│   │   ├── sojet_client.py           # TCP-JSON protocol client
│   │   ├── run_command.py            # CLI for all printer actions
│   │   ├── create_product_label.py   # Pharma-style label generator
│   │   ├── create_product_barcode.py # Barcode label generator
│   │   ├── create_product_qrcode.py  # QR code label generator
│   │   ├── printer_monitor.py        # Printer status monitor
│   │   └── ...                       # Other helper scripts
│   ├── print_label.py                # Bridge script (called from Electron)
│   ├── message_manager.py            # Message CRUD operations
│   └── COMMANDS.md                   # Full CLI command reference
├── assets/                            # App icons & build resources
├── .erb/                              # Electron React Boilerplate configs
├── package.json                       # Dependencies & scripts
├── tsconfig.json                      # TypeScript configuration
└── CHANGELOG.md                       # Version history
```

---

## Application Pages

| # | Page | Route | Description |
|---|------|-------|-------------|
| 1 | **Login** | `/` (auth) | Hardcoded credential login (`admin`/`admin123`), stores user in `localStorage` |
| 2 | **Dashboard** | `/` (main) | Real-time stats (QR count, carton count, pallet count), quality bar chart, product records table with Good/Bad status |
| 3 | **Camera Data Capture** | `/camera-capture` | Live camera feed with start/pause/stop/recalibrate controls, QR detection with confidence scoring, detection logs |
| 4 | **Printing Module** | `/printing-module` | Label data entry (MFG date, EXP date, GTIN, Batch, Serial, TMDA), QR code preview via `qrcode.react`, generate → print → stop workflow |
| 5 | **Print History** | `/print-history` | Searchable/filterable table of past print jobs with status badges (Printed/Failed/Pending) |
| 6 | **Reports** | `/reports` | Production over time (line chart), quality metrics (bar chart), carton & pallet trends, period summary with export options |
| 7 | **Data Synchronization** | `/sync` | Server connection status, manual/auto sync controls, sync history table, sync settings |
| 8 | **Camera Configuration** | `/config` | Camera device/resolution/FPS selection, sensitivity/brightness/contrast sliders, calibration preview |

---

## Key Workflows

### Label Generation & Printing Flow

1. User fills in label data on the **Printing Module** page (GTIN, MFG, EXP, Batch, Serial Number)
2. Click **Generate QR Code** → renderer calls `window.electron.runPython('create_message/create_product_label.py', args)`
3. Electron main process spawns a Python child process via `execFile`
4. Python script connects to the Sojet printer via TCP socket and creates:
   - **Sources** (text content, QR code data)
   - **Objects** (layout/positioning of sources)
   - **Message** (grouping of objects into a printable label)
5. Returns the message name (e.g., `PharmaLabel_727`) to the renderer
6. User clicks **Start Printing** → `run_command.py print start <message_name>` sends print job to the printer
7. User can click **Stop Printing** → `run_command.py print stop`

### Authentication Flow

1. User enters credentials on the Login page
2. Hardcoded check: `admin` / `admin123`
3. On success, user data is saved to `localStorage.authenticatedUser`
4. `routes.js` reads `localStorage` → toggles between `AuthRoutes` (login) and `UnAuthRoutes` (main app)
5. Logout clears `localStorage` and reloads the page

---

## Communication Bridge (Electron ↔ Python)

The `preload.ts` exposes four methods to the renderer via `contextBridge`:

| Method | IPC Channel | Purpose |
|--------|------------|---------|
| `runPython(scriptName, args)` | `run-python` | Execute any Python script with arguments |
| `executePython(action, data)` | `execute-python` | Run `print_label.py` with action + JSON data |
| `getPrinterConfig()` | `get-printer-config` | Read `printer_config.json` |
| `savePrinterConfig(config)` | `save-printer-config` | Write `printer_config.json` |

All Python execution uses `child_process.execFile` with fallback to the `py` launcher on Windows if the primary Python executable fails.

---

## NPM Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start in development mode (HMR) |
| `npm run build` | Build main + renderer for production |
| `npm run package` | Package app for distribution |
| `npm run lint` | Run ESLint |
| `npm test` | Run Jest tests |
