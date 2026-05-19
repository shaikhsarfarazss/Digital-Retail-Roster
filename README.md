# 📋 Daily Roster — Pro
> **Intelligent, Serverless Retail Operations Dashboard**

Daily Roster — Pro is a high-performance, single-page retail scheduling and operations dashboard. Built with vanilla web technologies, it features an interactive scheduling canvas, instant template selectors, automated scheduling logic, and a pixel-perfect image export and sharing engine optimized for team communication on mobile devices (e.g., WhatsApp).

---

## ⚡ Core Capabilities & Features

### 📸 High-Definition Export Pipeline (Layout Preservation)
* **Double-Pass Rendering**: Powered by a custom `html2canvas-pro` implementation that overrides mobile viewport scaling. During capture, the app dynamically locks the viewport into a desktop-class viewport width, ensuring a highly polished, multi-column print-ready image.
* **Auto-Purging CSS**: During capture, interactive controls, buttons, toolbars, managers, and browser-specific widgets are cleanly filtered out to produce a pristine, professional staff schedule image.

### 📲 Cross-Platform WhatsApp Sharing Fallback
* **Web Share API Integration**: Checks browser and platform capabilities to share the generated roster PNG directly using native share sheets.
* **Smart Share Dialog**: If the native sharing API is not supported (e.g., desktop browsers), the application gracefully presents a sleek, modern desktop fallback modal. This modal displays a real-time thumbnail preview of the roster along with one-click buttons to download the image or copy sharing text.

### 🎭 Shift & Remark Template Selectors
* **Contextual Popups**: Clicking a Shift or Remark cell instantly reveals a floating template selector displaying customizable options (e.g., `8:00`, `9:00`, `WEEK OFF`, `LEAVE`, `ABSENT`).
* **Interactive Highlights**: Automatically applies distinct styling to cells depending on their shift status (green for Week Offs, soft green for P.Offs, soft red for Leaves, darker red for Absents, and neutral grey for blank rows).
* **Trn (Training) Toggle**: Quick checkbox switches to instantly update training statuses on the fly.

### 👥 Multi-Section Staff Classification
Organize your staff effortlessly across four custom-tailored sections:
* **✨ Cashiers**: Active roster with live occupancy and attendance metrics.
* **📦 Packers**: Dedicated packing and inventory support grid.
* **🌟 Weekenders**: Part-time and weekend staff tracking.
* **🎓 Training Staff**: Specialized section for onboarding and mentoring team members.

### ⚙️ Automated Week Off Manager
* **Configurable Settings**: A dedicated setup panel lets you assign specific weekly rest days per employee.
* **Live Highlighting**: The roster automatically calculates and highlights employee off-days based on the active date input, dynamically painting cells in their respective status colors.

### 💾 Robust Persistence & History
* **Local Storage Integration**: Saves state seamlessly in real-time on `visibilitychange`, `pagehide`, and `beforeunload` events, completely preventing data loss.
* **Undo & Redo Engine**: Includes a robust state-management stack tracking up to 50 actions to instantly undo or redo manual adjustments.

---

## 🎮 Global Keyboard Shortcuts & Gestures

Enhance your productivity by utilizing native spreadsheet-style navigation and shortcuts:

| Shortcut / Gesture | Action Description |
|:---|:---|
| <kbd>Tab</kbd> | Move cursor to the next editable cell |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | Move cursor to the previous editable cell |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> | Fluidly navigate cells in all four directions |
| <kbd>Enter</kbd> | Submit edits and advance focus to the next row |
| <kbd>Esc</kbd> | Hide active popup templates / Exit cell edit mode |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undo the last action |
| <kbd>Ctrl</kbd> + <kbd>Y</kbd> | Redo the next action |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> | Copy selected cell contents |
| <kbd>Ctrl</kbd> + <kbd>V</kbd> | Paste copied contents into target cells |
| **Long-Press** | Toggle multi-select cells for bulk shift actions |
| **Drag & Drop** | Grab the left-side handle of any row to reorder staff |

---

## 🛠️ Technology Stack & Libraries

To achieve extreme speed, a ultra-small footprint, and high reliability, this project is built completely serverless:
* **HTML5**: Structured semantic markup incorporating `aria-*` tags for modern accessibility standard compliance.
* **CSS3 (Vanilla)**: Features cohesive HSL-based colors, premium glassmorphism, responsive grid sheets, and custom print layouts.
* **Modern Javascript (ES6+)**: Core business logic utilizing high-performance rendering routines.
* **[SortableJS](https://github.com/SortableJS/Sortable)**: Provides smooth, touch-friendly, and lightweight drag-and-drop row reordering.
* **[html2canvas-pro](https://github.com/niklasvh/html2canvas)**: Renders high-fidelity, high-definition canvases of the interactive DOM for sharing.

---

## 🚀 Getting Started

Since **Daily Roster — Pro** is a fully compiled serverless application, running it locally is incredibly simple:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/shaikhsarfarazss/Digital-Retail-Roster.git
   cd Digital-Retail-Roster
   ```

2. **Run the Application**:
   * Double-click `Digital_Retail_Roster.html` to run it directly inside any web browser, OR
   * Serve it locally using a simple HTTP server:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (npx)
     npx serve
     ```

3. **Open in Browser**:
   Navigate to `http://localhost:8000` (or the port specified by your local server).

---

## 🔒 Security & Privacy

* **100% Client-Side**: All scheduling, database management, local persistence, and image calculations happen locally inside your web browser. No roster information or staff names are ever uploaded to external servers.
