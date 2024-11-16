# `Keyboard` Class Documentation

The `Keyboard` class extends the `Dom` class, adding functionality for handling keyboard-related events such as key presses, key releases, and more. This makes it easy to create interactive web applications that respond to keyboard input.

## **Overview**

The `Keyboard` class enhances the `Dom` class by adding methods specifically for listening to keyboard events. It simplifies detecting specific key presses or general keyboard input, providing flexibility and ease of use.

---

## **Usage**

### Importing the `Keyboard` Class

To use the `Keyboard` class, import it into your project:

```typescript
import { Keyboard } from './Keyboard'
```

---

## **Constructor**

### `constructor(selector: string)`
Initializes a `Keyboard` instance by selecting an element with the provided CSS selector.

- **Parameters**:  
  `selector`: A CSS selector string to find the element.  

- **Throws**:  
  `DOMException` if the element is not found.

**Example**:
```typescript
const keyboard = new Keyboard('#app')
```

---

## **Methods**

### **Keyboard Event Handlers**

#### `onKeyDown(key: string, callback: EventListener): this`
Attaches a `keydown` event listener for a specific key.

- **Parameters**:
  - `key`: The name of the key to listen for (e.g., `'Enter'`, `'ArrowUp'`).
  - `callback`: The function to execute when the key is pressed.

**Example**:
```typescript
const keyboard = new Keyboard('#input')
keyboard.onKeyDown('Enter', () => alert('Enter key pressed!'))
```

---

#### `onKeyUp(key: string, callback: EventListener): this`
Attaches a `keyup` event listener for a specific key.

- **Parameters**:
  - `key`: The name of the key to listen for (e.g., `'Escape'`, `'ArrowDown'`).
  - `callback`: The function to execute when the key is released.

**Example**:
```typescript
const keyboard = new Keyboard('#input')
keyboard.onKeyUp('Escape', () => alert('Escape key released!'))
```

---

#### `onKeyPress(key: string, callback: EventListener): this`
Attaches a `keypress` event listener for a specific key.  
> **Note**: The `keypress` event is deprecated in modern browsers. Prefer using `onKeyDown` or `onKeyUp`.

- **Parameters**:
  - `key`: The name of the key to listen for (e.g., `'a'`, `'1'`).
  - `callback`: The function to execute when the key is pressed.

**Example**:
```typescript
const keyboard = new Keyboard('#input')
keyboard.onKeyPress('a', () => alert('Key "a" pressed!'))
```

---

#### `onAnyKey(callback: EventListener): this`
Attaches a listener for any keyboard event (`keydown`, `keyup`).

- **Parameters**:
  - `callback`: The function to execute on any keyboard event.

**Example**:
```typescript
const keyboard = new Keyboard('#input')
keyboard.onAnyKey((event) => {
    const key = (event as KeyboardEvent).key
    console.log(`Key ${key} was pressed or released.`)
})
```

---

## **Examples**

### **Detecting Arrow Key Navigation**
This example demonstrates how to listen for arrow key presses to navigate a menu:

```typescript
const keyboard = new Keyboard('#menu')
keyboard
    .onKeyDown('ArrowUp', () => console.log('Navigating up'))
    .onKeyDown('ArrowDown', () => console.log('Navigating down'))
    .onKeyDown('Enter', () => console.log('Selecting item'))
```

---

### **Listening for Multiple Keys**
This example listens for `Shift` and `Ctrl` key combinations:

```typescript
const keyboard = new Keyboard('#app')
keyboard.onKeyDown('Shift', () => console.log('Shift pressed'))
keyboard.onKeyDown('Control', () => console.log('Control pressed'))
```

---

### **Logging All Keyboard Events**
This example logs every key press and release:

```typescript
const keyboard = new Keyboard('#input')
keyboard.onAnyKey((event) => {
    const key = (event as KeyboardEvent).key
    console.log(`${key} was triggered`)
})
```

---

## **Chaining Example**

The `Keyboard` class supports method chaining for clean and concise code.

**Example**:
```typescript
const keyboard = new Keyboard('#app')
keyboard
    .onKeyDown('Enter', () => console.log('Enter pressed'))
    .onKeyUp('Escape', () => console.log('Escape released'))
    .onAnyKey((event) => console.log(`Key ${event.key} triggered`))
```