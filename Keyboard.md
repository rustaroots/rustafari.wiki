# `Keyboard` Class and Constants Documentation

The `Keyboard` class extends the `Dom` class, adding utility methods for handling keyboard events. It provides an intuitive way to listen for key presses, releases, and more. Additionally, a comprehensive set of `KEYBOARD_` prefixed constants is included for easy reference to standard keyboard keys.

---

## **`Keyboard` Class**

### **Constructor**

#### `constructor(selector: string)`
Creates an instance of the `Keyboard` class, targeting the specified DOM element.

- **Parameters**:
  - `selector`: A CSS selector string to identify the target element.

- **Throws**:
  - `DOMException` if the element is not found.

**Example**:
```typescript
const keyboard = new Keyboard('#input')
```

---

### **Methods**

#### `onKeyDown(key: string, callback: EventListener): this`
Adds a `keydown` event listener for a specific key.

- **Parameters**:
  - `key`: The name of the key to listen for (e.g., `'Enter'`, `'ArrowUp'`).
  - `callback`: A function to execute when the key is pressed.

**Example**:
```typescript
keyboard.onKeyDown('Enter', () => console.log('Enter key pressed'))
```

---

#### `onKeyUp(key: string, callback: EventListener): this`
Adds a `keyup` event listener for a specific key.

- **Parameters**:
  - `key`: The name of the key to listen for (e.g., `'Escape'`, `'ArrowDown'`).
  - `callback`: A function to execute when the key is released.

**Example**:
```typescript
keyboard.onKeyUp('Escape', () => console.log('Escape key released'))
```

---

#### `onKeyPress(key: string, callback: EventListener): this`
Adds a `keypress` event listener for a specific key.  
> **Note**: `keypress` is deprecated. Use `onKeyDown` or `onKeyUp` instead.

- **Parameters**:
  - `key`: The name of the key to listen for.
  - `callback`: A function to execute when the key is pressed.

**Example**:
```typescript
keyboard.onKeyPress('a', () => console.log('Key "a" pressed'))
```

---

#### `onAnyKey(callback: EventListener): this`
Adds a listener for any keyboard event (`keydown` or `keyup`).

- **Parameters**:
  - `callback`: A function to execute when any keyboard event occurs.

**Example**:
```typescript
keyboard.onAnyKey((event) => {
    console.log(`Key ${(event as KeyboardEvent).key} triggered`)
})
```

---

## **`KEYBOARD_` Constants**

The `KEYBOARD_` prefixed constants represent standard keyboard keys. These constants are helpful for avoiding magic strings in your code and ensuring consistency.

---

### **Navigation and Control Keys**

| Constant                  | Value        |
|---------------------------|--------------|
| `KEYBOARD_ENTER`          | `'Enter'`    |
| `KEYBOARD_ESCAPE`         | `'Escape'`   |
| `KEYBOARD_SPACE`          | `' '`        |
| `KEYBOARD_ARROW_UP`       | `'ArrowUp'`  |
| `KEYBOARD_ARROW_DOWN`     | `'ArrowDown'`|
| `KEYBOARD_ARROW_LEFT`     | `'ArrowLeft'`|
| `KEYBOARD_ARROW_RIGHT`    | `'ArrowRight'`|
| `KEYBOARD_BACKSPACE`      | `'Backspace'`|
| `KEYBOARD_TAB`            | `'Tab'`      |
| `KEYBOARD_SHIFT`          | `'Shift'`    |
| `KEYBOARD_CONTROL`        | `'Control'`  |
| `KEYBOARD_ALT`            | `'Alt'`      |
| `KEYBOARD_META`           | `'Meta'`     |
| `KEYBOARD_CAPS_LOCK`      | `'CapsLock'` |
| `KEYBOARD_DELETE`         | `'Delete'`   |
| `KEYBOARD_END`            | `'End'`      |
| `KEYBOARD_HOME`           | `'Home'`     |
| `KEYBOARD_PAGE_UP`        | `'PageUp'`   |
| `KEYBOARD_PAGE_DOWN`      | `'PageDown'` |
| `KEYBOARD_INSERT`         | `'Insert'`   |

---

### **Function Keys**

| Constant        | Value   |
|-----------------|---------|
| `KEYBOARD_F1`   | `'F1'`  |
| `KEYBOARD_F2`   | `'F2'`  |
| `KEYBOARD_F3`   | `'F3'`  |
| `KEYBOARD_F4`   | `'F4'`  |
| `KEYBOARD_F5`   | `'F5'`  |
| `KEYBOARD_F6`   | `'F6'`  |
| `KEYBOARD_F7`   | `'F7'`  |
| `KEYBOARD_F8`   | `'F8'`  |
| `KEYBOARD_F9`   | `'F9'`  |
| `KEYBOARD_F10`  | `'F10'` |
| `KEYBOARD_F11`  | `'F11'` |
| `KEYBOARD_F12`  | `'F12'` |

---

### **Alphabet Keys**

| Constant      | Value |
|---------------|-------|
| `KEYBOARD_A`  | `'a'` |
| `KEYBOARD_B`  | `'b'` |
| `KEYBOARD_C`  | `'c'` |
| ...           | ...   |
| `KEYBOARD_Z`  | `'z'` |

---

### **Numeric Keys**

| Constant         | Value |
|------------------|-------|
| `KEYBOARD_ZERO`  | `'0'` |
| `KEYBOARD_ONE`   | `'1'` |
| `KEYBOARD_TWO`   | `'2'` |
| ...              | ...   |
| `KEYBOARD_NINE`  | `'9'` |

---

### **Special Characters**

| Constant                | Value   |
|-------------------------|---------|
| `KEYBOARD_SEMICOLON`    | `';'`   |
| `KEYBOARD_EQUAL`        | `'='`   |
| `KEYBOARD_COMMA`        | `','`   |
| `KEYBOARD_MINUS`        | `'-'`   |
| `KEYBOARD_PERIOD`       | `'.'`   |
| `KEYBOARD_SLASH`        | `'/'`   |
| `KEYBOARD_BACKQUOTE`    | `'`'`   |
| `KEYBOARD_BRACKET_LEFT` | `'['`   |
| `KEYBOARD_BACKSLASH`    | `'\\'`  |
| `KEYBOARD_BRACKET_RIGHT`| `']'`   |
| `KEYBOARD_QUOTE`        | `'"'`   |

---

## **Examples**

### **Listening for Arrow Keys**

```typescript
import { Keyboard, KEYBOARD_ARROW_UP, KEYBOARD_ARROW_DOWN } from './Keyboard'

const keyboard = new Keyboard('#input')
keyboard
    .onKeyDown(KEYBOARD_ARROW_UP, () => console.log('Arrow Up pressed'))
    .onKeyDown(KEYBOARD_ARROW_DOWN, () => console.log('Arrow Down pressed'))
```

---

### **Logging Any Key**

```typescript
import { Keyboard } from './Keyboard'

const keyboard = new Keyboard('#input')
keyboard.onAnyKey((event) => {
    console.log(`Key ${(event as KeyboardEvent).key} triggered`)
})
```