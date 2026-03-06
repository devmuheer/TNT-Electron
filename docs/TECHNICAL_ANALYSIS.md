# TNT-Electron — Technical Analysis

## 1. Architecture Analysis

### Strengths

- **Clean separation of concerns**: Electron main process handles system-level operations (IPC, window management), React handles UI, and Python handles printer communication
- **Modular Python backend**: The `SojetClient` class provides a complete API for all Sojet printer operations, with `run_command.py` acting as a clean CLI layer on top
- **Hierarchical print data model**: The Source → Object → Message hierarchy mirrors the printer's internal model, making label composition flexible
- **State persistence**: `redux-persist` with `localStorage` ensures auth state survives page reloads
- **Cross-platform Python execution**: Fallback chain from venv → system Python → `py` launcher handles different deployment scenarios

### Areas for Improvement

- **Hardcoded authentication**: Login uses hardcoded credentials (`admin`/`admin123`) with no backend validation. This should be replaced with a proper authentication service
- **Static/mock data in views**: Dashboard, Print History, Reports, and Data Synchronization all use hardcoded mock data rather than fetching from a database or API
- **Database not connected**: Sequelize and PostgreSQL dependencies are installed but not wired into any data flow
- **No real camera integration**: Camera Data Capture and Camera Configuration are UI-only with placeholder SVG icons instead of actual camera feeds
- **Route naming confusion**: `AuthRoutes` renders when the user is NOT authenticated (login screen), while `UnAuthRoutes` renders when the user IS authenticated. The naming is inverted and confusing
- **Axios/API configuration unused**: The `axios-config.js` and `api-methods.js` files reference actions (`SystemLogout`, `ClearAllUser`, `Clearallbalancesheet`) that don't exist in the codebase, suggesting leftover boilerplate from another project
- **No error boundaries**: The React app lacks error boundary components for graceful error handling

---

## 2. Component Analysis

### Electron Main Process (`src/main/main.ts`)

| Component | Status | Notes |
|-----------|--------|-------|
| Window creation | ✅ Complete | 1024×728, preload script, icon |
| Auto-updater | ✅ Complete | GitHub release auto-update |
| Menu builder | ✅ Complete | Custom native menu |
| `run-python` IPC | ✅ Complete | Generic Python script executor with args |
| `execute-python` IPC | ✅ Complete | Specialized label printing with JSON parsing |
| `get-printer-config` IPC | ✅ Complete | Reads `printer_config.json` |
| `save-printer-config` IPC | ✅ Complete | Writes `printer_config.json` |
| Python fallback chain | ✅ Complete | venv → system python → py launcher |

### React Views

| View | Data Source | Real Functionality | Notes |
|------|-----------|-------------------|-------|
| **Login** | Hardcoded | ✅ Auth storage works | Needs real backend |
| **Dashboard** | Mock data | ❌ Static display only | QR/carton/pallet counts are hardcoded |
| **Printing Module** | Real printer | ✅ Full workflow | Generate → Preview → Print → Stop |
| **Camera Data Capture** | Mock data | ❌ No real camera | Start/pause/stop only changes SVG state |
| **Print History** | Mock data | ❌ No real records | Search/filter UI present but no backend |
| **Reports** | Mock data | ❌ Static charts | Recharts rendering works but data is fake |
| **Data Sync** | Mock data | ❌ No real sync | UI only, no server connection |
| **Camera Config** | Local state | ❌ No real device | Sliders work but don't affect any camera |

### Python Backend

| Script | Status | Purpose |
|--------|--------|---------|
| `sojet_client.py` | ✅ Production-ready | Full TCP-JSON protocol client (12 categories, 40+ methods) |
| `run_command.py` | ✅ Production-ready | CLI interface for all printer operations |
| `create_product_label.py` | ✅ Production-ready | Pharma-style label: QR + GTIN/MFG/EXP/BATCH/SN/TMDA |
| `create_product_barcode.py` | ✅ Complete | Code128 barcode or QR code with text |
| `create_product_qrcode.py` | ✅ Complete | QR code with product description |
| `create_object.py` | ✅ Complete | Simple source → object creation helper |
| `message_manager.py` | ✅ Complete | Message list/delete/modify operations |
| `print_label.py` | ✅ Complete | Bridge script called from Electron |
| `printer_monitor.py` | ✅ Complete | Printer status monitoring |

---

## 3. Data Flow Analysis

### Label Printing Data Flow (the only fully functional flow)

```
User Input (Printing Module form)
    │
    ▼
React State (formData: mfgDate, expDate, gtin, batch, serialNumber, tmdaReg)
    │
    ▼
window.electron.runPython('create_message/create_product_label.py', args)
    │
    ▼
preload.ts → ipcRenderer.invoke('run-python', scriptName, args)
    │
    ▼
main.ts → execFile(pythonExecutable, [scriptPath, ...args])
    │
    ▼
create_product_label.py
    ├── Builds GS1-format QR content string
    ├── Connects to Sojet printer (TCP 172.16.0.55:9944)
    ├── Creates sources (text + QR code data)
    ├── Creates objects (positioned on label layout)
    └── Creates message (groups objects into printable label)
    │
    ▼
stdout: "[OK] Message 'PharmaLabel_727' created (id=133)"
    │
    ▼
React parses message name → enables Print button
    │
    ▼
run_command.py print start PharmaLabel_727
    │
    ▼
sojet_client.start_print("PharmaLabel_727")
    │
    ▼
TCP → {"request_type":"post","path":"/engine/printjob","attribute":{"print_data_name":"PharmaLabel_727"}}
```

### Authentication Data Flow

```
Login form → hardcoded check → localStorage.setItem('authenticatedUser', JSON.stringify(userData))
    │
    ▼
routes.js → localStorage.getItem('authenticatedUser')
    │
    ├── null → AuthRoutes (Login page)
    └── valid → UnAuthRoutes (Main app with sidebar)
    │
    ▼
Logout → localStorage.removeItem('authenticatedUser') → window.location.reload()
```

---

## 4. Printer Protocol Analysis

The Sojet printer communicates via **TCP-JSON** on port **9944**. Messages are newline-terminated (`\r\n`).

### Protocol Structure

- **Request Types**: `get`, `post`, `put`, `delete`
- **Paths**: RESTful-style (e.g., `/engine/printjob`, `/data/source`, `/system/printer`)
- **Hash**: Timestamp-based ID for post requests (`int(time.time() * 1000) % 10000000`)

### Content Hierarchy

```
Source (content definition)
  └── type: text, image, barcode, date, counter, schedule
  └── attributes: content, limit, exported (edit toggle)
        │
        ▼
Object (layout positioning)
  └── type: text, barcode, image, qrcode
  └── style: position, size, font
  └── source_list: [{id, type}]
        │
        ▼
Message (printable composition)
  └── object_list: [{id, type}]
  └── print_prefs: margin settings per printhead
```

### Key Operations

| Operation | Path | Method |
|-----------|------|--------|
| Start print | `/engine/printjob` | POST |
| Stop print | `/engine/printjob` | DELETE |
| Get status | `/engine/real` | GET |
| Create source | `/data/source` | POST |
| Create object | `/data/object` | POST |
| Create message | `/data/data` | POST |
| List messages | `/data/list` | GET |
| System heartbeat | `/info/heart_beat` | GET |

---

## 5. Dependencies Analysis

### Production Dependencies

| Package | Version | Usage | Status |
|---------|---------|-------|--------|
| `react` | ^19.0.0 | UI framework | ✅ Active |
| `react-dom` | ^19.0.0 | DOM rendering | ✅ Active |
| `react-router-dom` | ^7.3.0 | Client-side routing | ✅ Active |
| `@reduxjs/toolkit` | ^2.11.2 | State management | ✅ Active |
| `react-redux` | ^9.2.0 | React-Redux bindings | ✅ Active |
| `redux-persist` | ^6.0.0 | State persistence | ✅ Active |
| `recharts` | ^3.7.0 | Charts & visualizations | ✅ Active |
| `qrcode.react` | ^4.2.0 | QR code rendering | ✅ Active |
| `react-hot-toast` | ^2.6.0 | Toast notifications | ✅ Active |
| `electron-log` | ^5.3.2 | Logging | ✅ Active |
| `electron-updater` | ^6.3.9 | Auto-updates | ✅ Active |
| `sequelize` | ^6.37.7 | ORM | ⚠️ Installed but unused |
| `pg` | ^8.18.0 | PostgreSQL driver | ⚠️ Installed but unused |
| `pg-hstore` | ^2.3.4 | PostgreSQL hstore | ⚠️ Installed but unused |

### Python Dependencies (`requirements.txt`)

```
Pillow>=10.0.0
qrcode>=7.4.2
```

Used for QR code image generation in the Python scripts.

---

## 6. Security Considerations

| Issue | Severity | Details |
|-------|----------|---------|
| Hardcoded credentials | 🔴 High | `admin`/`admin123` in `login.jsx` |
| No encryption | 🔴 High | Printer communication is plaintext TCP |
| localStorage auth | 🟡 Medium | Auth token in `localStorage` is XSS-vulnerable |
| No RBAC | 🟡 Medium | Single user role, no access control |
| Python execution | 🟡 Medium | Renderer can execute arbitrary Python scripts via IPC |
| Demo credentials in UI | 🟠 Low | Demo login card shown on login page |

---

## 7. Recommendations

### Short-term (Quick Wins)

1. **Fix route naming**: Rename `AuthRoutes` → `UnauthenticatedRoutes` and `UnAuthRoutes` → `AuthenticatedRoutes`
2. **Remove unused dependencies**: Remove `sequelize`, `pg`, `pg-hstore` if not planned for use, or implement the database layer
3. **Clean up axios config**: Remove references to non-existent Redux actions in `axios-config.js`
4. **Add React error boundaries**: Wrap the main app and individual views with error boundaries

### Medium-term (Feature Completion)

5. **Implement database layer**: Wire up Sequelize/PostgreSQL for print history, product records, and sync data
6. **Add real authentication**: Replace hardcoded login with a proper auth backend (local SQLite or remote API)
7. **Connect camera**: Integrate a webcam or industrial camera API for real detection functionality
8. **Implement data synchronization**: Build the actual server sync mechanism
9. **Populate dashboard with real data**: Pull from the database instead of mock data

### Long-term (Production Readiness)

10. **Add proper role-based access control (RBAC)**
11. **Encrypt printer communication** or at least validate responses
12. **Add comprehensive testing**: Unit tests for React components, integration tests for IPC, E2E tests
13. **Implement audit logging**: Track all print operations, config changes, and user actions
14. **Add offline-first support**: Queue print jobs when printer is unavailable
