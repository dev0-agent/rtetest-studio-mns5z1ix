# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Implement App Layout and Navigation Structure**
  Clean up the boilerplate and create the main application layout. Implement a responsive shell with a top Header (containing the app title and global status), a Sidebar for navigation/settings, and a Main Content area. Create placeholder views for 'Dashboard', 'Event Log', and 'Schema Settings'.

- [ ] ⏳ **Create LocalStorage Utility and Global State**
  Implement a robust utility for interacting with `localStorage` to save and load user settings safely. Create a React Context (or Zustand store) to manage global application state, including saved WebSocket URLs, active schema definitions, and UI preferences (like dark mode).

## Phase 2

- [ ] ⏳ **Build Connection Manager Component**
  Create a UI component in the Header or Sidebar that allows users to input a WebSocket URL. Include 'Connect' and 'Disconnect' buttons, and a visual status indicator (Disconnected, Connecting, Connected, Error). Hook this up to the global state to save the last used URL.

- [ ] ⏳ **Implement WebSocket Custom Hook**
  Develop a `useWebSocket` custom hook that manages the actual WebSocket connection. It should handle connecting, disconnecting, receiving messages, and capturing connection errors. Implement a rolling buffer for incoming messages (e.g., max 1000 items) to prevent memory bloat. Expose the connection status and the message buffer to the rest of the app.

## Phase 3

- [ ] ⏳ **Develop Live Telemetry Dashboard**
  Create the 'Dashboard' view. Implement metric cards that calculate and display real-time statistics based on the WebSocket hook's data: Total Events Received, Current Events Per Second (EPS), Uptime, and Error Count. Ensure the EPS metric updates smoothly.

- [ ] ⏳ **Build Event Log Viewer**
  Create the 'Event Log' view. Implement a virtualized or paginated table/list that displays incoming events in real-time. Columns should include Timestamp, Event Type (if extractable from payload), and a truncated preview of the JSON payload. Include a 'Pause/Resume' button to freeze the log for inspection without dropping background events.

- [ ] ⏳ **Implement Interactive Payload Inspector**
  Enhance the Event Log Viewer so that clicking on a specific event opens a detailed inspector panel (side sheet or modal). This inspector should display the full, formatted JSON payload of the event, allowing users to expand/collapse nested objects and copy the payload to their clipboard.

## Phase 4

- [ ] ⏳ **Develop Schema Configuration UI**
  Create the 'Schema Settings' view. Provide a text area (preferably with basic syntax highlighting or just a monospace font) where users can paste a JSON Schema. Add validation to ensure the input is valid JSON before saving it to `localStorage` via the utility created in Phase 1.

- [ ] ⏳ **Integrate Real-time Schema Validation**
  Update the WebSocket hook or event processing pipeline to validate incoming JSON payloads against the active schema defined in Task 8. If an event fails validation, mark it with an 'Invalid' flag and store the validation error message. Update the Event Log and Inspector to visually highlight invalid events and display the specific schema errors.

- [ ] ⏳ **Implement Latency Analysis Metrics**
  Add a latency calculation feature. If incoming events contain a timestamp field (allow users to configure the key name, e.g., `createdAt`), calculate the difference between that timestamp and `Date.now()` upon receipt. Display the average latency and a simple sparkline/chart on the Telemetry Dashboard.

## Phase 5

- [ ] ⏳ **Add Event Filtering and Search**
  Add a search bar and filter controls to the Event Log Viewer. Allow users to filter events by status (Valid/Invalid), search for specific keys/values within the JSON payloads, and filter by event type. Ensure filtering is performant even with a full buffer of 1000 events.

- [ ] ⏳ **Implement Export Functionality**
  Add an 'Export' button to the Event Log Viewer. When clicked, it should take the currently captured events (respecting active filters), serialize them into a JSON array, and trigger a file download (`events-export.json`) to the user's local machine.

---

_Last updated by dev0 automation_
