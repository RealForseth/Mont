# Munt App - Focus Timer

An Electron-based focus timer application for macOS with a clean, modular architecture.

## Features

- ⏱️ **Focus Timer** - Pomodoro-style timer with customizable durations
- 📊 **Session History** - Track your focus sessions
- 🎯 **Presets** - Save and reuse favorite timer configurations
- 📈 **Insights** - View your focus session statistics

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Start the App

```bash
npm start
```

## Architecture

## Project Structure

```
claire/
├── main.js                 # Main Electron process
├── preload.js             # Preload script for secure IPC
├── index.html             # Main entry point HTML
├── package.json           # NPM configuration
│
├── views/                 # View Components
│   ├── TimerInactiveView.js  # View for timer setup/inactive state
│   └── TimerActiveView.js    # View for active/running timer
│
├── js/                    # JavaScript Modules
│   ├── app.js             # Main app controller/orchestrator
│   ├── timer.js           # Timer logic and state management
│   └── utils/             # Utility functions
│       └── timeFormatter.js  # Time formatting utilities
│
└── styles/                # Stylesheets
    ├── main.css           # Base styles and layout
    ├── components.css     # Reusable component styles
    ├── timer-inactive.css # Styles for inactive timer view
    └── timer-active.css   # Styles for active timer view
```

## Architecture

The application is structured with a modular, component-based architecture:

- **Views**: Separate view components for different states (inactive/active timer)
- **Modules**: Separated concerns (timer logic, utilities, app orchestration)
- **Styles**: Organized CSS files by purpose (base, components, view-specific)
- **Clean separation**: Each file has a single responsibility

## Running the Application

```bash
# Install dependencies (if not already done)
npm install

# Start the application
npm start
```

## Features

- **Timer Inactive View**:
  - Task name input
  - Block distractions toggle
  - Circular timer display
  - Duration selection (15m, 20m, 45m, 1h, 2h)
  - Start session button

- **Timer Active View**:
  - Session title display
  - Block distractions toggle
  - Hours/Minutes timer display
  - Progress bar
  - Apps activity tracking (placeholder)
  - End session button

## Development

The app uses ES6 modules for clean code organization. Views are component-based and can be easily extended or modified independently.

