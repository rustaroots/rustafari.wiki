# `Keyboard` Class

The `Keyboard` class extends the `Dom` class and provides an interface for handling keyboard events on a specified DOM element. It includes predefined constants for common keyboard keys and methods for attaching keyboard event listeners.

---

## Features

- **Predefined Key Constants**: Easy-to-use constants for keyboard keys like `Enter`, `ArrowUp`, `a`, etc.
- **Event Listeners**: Attach event listeners for `keydown`, `keyup`, and `keypress` events.
- **Chaining Support**: All methods return the current instance for method chaining.
- **Global Key Handling**: Listen for any key press or release.

---

## Table of Contents

1. [Installation](#installation)
2. [Usage](#usage)
3. [Key Constants](#key-constants)
4. [Methods](#methods)
5. [Examples](#examples)

---

## Installation

The `Keyboard` class is part of a larger library that can be installed via npm or imported directly.

```bash
npm install rustfaroots
```

Or include it directly in your project:

```javascript
import { Keyboard } from './Keyboard';
```

---

## Usage

To use the `Keyboard` class, instantiate it with a selector for the DOM element you want to attach events to:

```javascript
const keyboard = new Keyboard('#myElement');
```

---

## Key Constants

The `Keyboard` class provides predefined constants for commonly used keys. Here is a list of available constants:

### Common Keys

- **Enter**: `keyboard.ENTER`
- **Escape**: `keyboard.ESCAPE`
- **Space**: `keyboard.SPACE`
- **Arrow Keys**:
  - `keyboard.ARROW_UP`
  - `keyboard.ARROW_DOWN`
  - `keyboard.ARROW_LEFT`
  - `keyboard.ARROW_RIGHT`
- **Backspace**: `keyboard.BACKSPACE`
- **Tab**: `keyboard.TAB`
- **Shift**: `keyboard.SHIFT`
- **Control**: `keyboard.CONTROL`
- **Alt**: `keyboard.ALT`
- **Meta (Command)**: `keyboard.META`

### Function Keys

- `keyboard.F1` through `keyboard.F24`

### Alphabets

- `keyboard.A` through `keyboard.Z`

### Numbers

- `keyboard.ZERO` through `keyboard.NINE`

### Symbols

- **Semicolon**: `keyboard.SEMICOLON`
- **Equal**: `keyboard.EQUAL`
- **Comma**: `keyboard.COMMA`
- **Minus**: `keyboard.MINUS`
- **Period**: `keyboard.PERIOD`
- **Slash**: `keyboard.SLASH`
- **Backquote**: `keyboard.BACKQUOTE`
- **Bracket Left**: `keyboard.BRACKET_LEFT`
- **Backslash**: `keyboard.BACKSLASH`
- **Bracket Right**: `keyboard.BRACKET_RIGHT`
- **Quote**: `keyboard.QUOTE`

---

## Methods

### `onKeyDown(key: string, callback: EventListener): this`

Attaches a `keydown` event listener to the element.

- **Parameters**:
  - `key`: The key to listen for (e.g., `keyboard.ENTER`, `keyboard.ARROW_UP`).
  - `callback`: A function to execute when the key is pressed.
- **Returns**: The current instance for chaining.

---

### `onKeyUp(key: string, callback: EventListener): this`

Attaches a `keyup` event listener to the element.

- **Parameters**:
  - `key`: The key to listen for.
  - `callback`: A function to execute when the key is released.
- **Returns**: The current instance for chaining.

---

### `onKeyPress(key: string, callback: EventListener): this`

Attaches a `keypress` event listener to the element. *(Note: `keypress` is deprecated.)*

- **Parameters**:
  - `key`: The key to listen for.
  - `callback`: A function to execute when the key is pressed.
- **Returns**: The current instance for chaining.

---

### `onAnyKey(callback: EventListener): this`

Attaches a listener for any keyboard event (`keydown` or `keyup`).

- **Parameters**:
  - `callback`: A function to execute on any keyboard event.
- **Returns**: The current instance for chaining.

---

## Examples

### 1. Listening for Specific Keys

```javascript
const keyboard = new Keyboard('#inputField');

keyboard
  .onKeyDown(keyboard.ENTER, () => {
    console.log('Enter key pressed');
  })
  .onKeyUp(keyboard.ESCAPE, () => {
    console.log('Escape key released');
  });
```

### 2. Listening for Any Key Press or Release

```javascript
const keyboard = new Keyboard('#inputField');

keyboard.onAnyKey((event) => {
  console.log(`Key event: ${event.type}, Key: ${event.key}`);
});
```

### 3. Using Key Constants

```javascript
const keyboard = new Keyboard('#inputField');

keyboard.onKeyDown(keyboard.ARROW_UP, () => {
  console.log('ArrowUp key pressed');
});

keyboard.onKeyUp(keyboard.SPACE, () => {
  console.log('Space key released');
});
```

## Contribution

We welcome contributions! See the [CONTRIBUTING.md](https://github.com/rustaroots/rustafari/blob/main/CONTRIBUTING.md) file for guidelines.

---

## License

This project is licensed under the AGPL-3.0 License. See the [LICENSE](https://raw.githubusercontent.com/rustaroots/rustafari/refs/heads/main/LICENSE) file for details.