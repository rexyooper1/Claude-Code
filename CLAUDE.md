# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A vanilla JavaScript task tracker web application with no build system, dependencies, or backend. Simply open `index.html` in a browser to run.

## Architecture

**Single-Class Design**: The entire application logic is encapsulated in the `TaskTracker` class (app.js:2), which follows a render-on-change pattern.

**Data Flow**:
1. User interaction triggers a method (addTask, toggleTask, deleteTask, etc.)
2. Method modifies the `this.tasks` array
3. Method calls `saveTasks()` to persist to localStorage
4. Method calls `render()` to regenerate the DOM

**State Management**:
- Primary state: `this.tasks` array (app.js:4) - loaded from localStorage on init
- Filter state: `this.currentFilter` (app.js:5) - controls which tasks are displayed
- Task object structure: `{id: timestamp, text: string, completed: boolean, createdAt: ISO date}`

**Rendering Pattern**: Full re-render approach (app.js:88-107). The `render()` method:
1. Filters tasks based on `currentFilter`
2. Generates HTML via template literals
3. Replaces `taskList` innerHTML
4. Re-attaches event listeners to new DOM elements

**Security**: User input is sanitized via `escapeHtml()` (app.js:125) before rendering to prevent XSS.

## Key Implementation Details

- **Unique IDs**: Uses `Date.now()` timestamps (app.js:36) - sufficient for single-user client-side apps
- **Event Listeners**: Re-attached on every render (app.js:97-104) rather than using event delegation
- **DOM References**: Cached in `initializeElements()` (app.js:11-18) for performance
- **Persistence**: Automatic localStorage save after every mutation; localStorage key is `'tasks'`

## File Relationships

- `index.html` defines structure and element IDs referenced in `app.js`
- `styles.css` styles classes dynamically added by `createTaskHTML()` (app.js:110)
- All three files must be in the same directory due to relative paths
- No compilation or bundling required
