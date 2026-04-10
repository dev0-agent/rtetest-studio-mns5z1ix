# RteTest Studio

> The developer-centric platform for validating and debugging real-time event streams.

## Overview

RteTest Studio is a powerful, client-side application designed to simplify the debugging and validation of real-time event streams (like WebSockets). In distributed systems, ensuring that event payloads are correctly formatted, timely, and reliable is a significant challenge. Developers often rely on terminal output or generic network tabs, which lack domain-specific insights.

This application solves that problem by providing a dedicated studio environment entirely in the browser. Users can connect to any WebSocket endpoint, capture incoming events in memory, and analyze them in real-time. It features a live telemetry dashboard, an interactive event inspector, built-in latency analysis, and on-the-fly JSON schema enforcement.

## Features

*   🔌 **Universal Connection Manager**: Connect to any WebSocket URL and monitor connection health.
*   📊 **Live Telemetry**: Track event rates, total counts, and error frequencies in real-time.
*   📋 **Event Log Viewer**: Inspect incoming events with sorting, filtering, and pause/resume capabilities.
*   🔍 **Payload Inspector**: Deep-dive into complex JSON event data with an interactive tree viewer.
*   ✅ **Schema Enforcement**: Define JSON schemas to automatically flag malformed incoming events.
*   ⏱️ **Latency Analysis**: Measure the delay between event generation and client receipt.
*   💾 **Local Persistence**: Save connection URLs and custom schemas across sessions using local storage.

## Tech Stack

*   **Framework**: React 18
*   **Build Tool**: Vite
*   **Styling**: Tailwind CSS
*   **UI Components**: shadcn/ui
*   **State Management**: React Context / Hooks
*   **Architecture**: Client-side Single Page Application (SPA)

## Getting Started

### Prerequisites

*   Node.js (v18 or higher)
*   npm or pnpm

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/yourusername/rtetest-studio.git
    cd rtetest-studio
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Start the development server:
    ```bash
    npm run dev
    ```

4.  Open your browser and navigate to `http://localhost:5173`.

## Documentation

*   [TASKLIST.md](./TASKLIST.md) - Detailed breakdown of project tasks and phases.
*   [LEARNINGS.md](./LEARNINGS.md) - Developer notes, challenges, and solutions encountered during the build.
*   [.dev0/RULES.md](./.dev0/RULES.md) - AI agent rules and coding standards for this repository.

## License

MIT License