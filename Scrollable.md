# `Scrollable` Class Documentation

The `Scrollable` class provides utility methods for managing scroll events and detecting scroll positions on a specific DOM element. It supports infinite scrolling, edge detection, and event handling for dynamic scrolling behavior.

---

## Features

- Detects when the element is scrolled near edges (top, bottom, left, right).
- Detects the scrolling direction (up, down, left, right).
- Supports infinite scrolling callbacks.
- Allows setting specific scroll positions programmatically.
- Handles custom scroll and scroll-end events.
- Easy-to-use and extendable for modern web applications.

---

## Installation

To use the `Scrollable` class, import it into your project:

```typescript
import { Scrollable } from './Scrollable'
```

---

## Usage

### Basic Setup

Create an instance of `Scrollable` by passing a CSS selector for the target element. Optionally, you can specify an offset for edge detection (default is `500`).

```typescript
const scrollable = new Scrollable('.scroll-container', 100)
```

### Infinite Scrolling

Use the `infinite` method to handle callbacks for scrolling events:

```typescript
scrollable.infinite(
    () => console.log('Scrolled Up'),
    () => console.log('Scrolled Down'),
    () => console.log('Near Top'),
    () => console.log('Near Bottom'),
)
```

---

## API Documentation

### Constructor

#### `constructor(selector: string, offset: number = 500)`
Initializes the `Scrollable` class.

- **Parameters**:
  - `selector`: The CSS selector of the scrollable element.
  - `offset`: The margin offset for edge detection.

- **Throws**:
  - `DOMException` if the element is not found.

**Example**:
```typescript
const scrollable = new Scrollable('.scroll-container', 100)
```

---

### Methods

#### `infinite(onScrollUp: () => void, onScrollDown: () => void, onNearTop: () => void, onNearBottom: () => void): void`
Monitors scroll events and triggers callbacks for scrolling actions.

- **Parameters**:
  - `onScrollUp`: Function executed when scrolling up.
  - `onScrollDown`: Function executed when scrolling down.
  - `onNearTop`: Function executed when near the top edge.
  - `onNearBottom`: Function executed when near the bottom edge.

**Example**:
```typescript
scrollable.infinite(
    () => console.log('Scrolling up'),
    () => console.log('Scrolling down'),
    () => console.log('Near top'),
    () => console.log('Near bottom'),
)
```

---

#### `scroll(top: number, left: number = 0): this`
Scrolls the element to the specified position.

- **Parameters**:
  - `top`: The top scroll position.
  - `left`: The left scroll position (default is `0`).

- **Returns**: The `Scrollable` instance for chaining.

**Example**:
```typescript
scrollable.scroll(200, 0)
```

---

#### `getCurrentPosition(): { top: number; left: number }`
Gets the current scroll position of the element.

- **Returns**: An object containing `top` and `left` scroll positions.

**Example**:
```typescript
const position = scrollable.getCurrentPosition()
console.log('Scroll Position:', position)
```

---

### **Edge Detection**

#### `isNearTop(): boolean`
Checks if the element is near the top edge.

- **Returns**: `true` if near the top edge, otherwise `false`.

**Example**:
```typescript
if (scrollable.isNearTop()) {
    console.log('Near top edge')
}
```

#### `isNearBottom(): boolean`
Checks if the element is near the bottom edge.

- **Returns**: `true` if near the bottom edge, otherwise `false`.

**Example**:
```typescript
if (scrollable.isNearBottom()) {
    console.log('Near bottom edge')
}
```

#### `isNearLeft(): boolean`
Checks if the element is near the left edge.

- **Returns**: `true` if near the left edge, otherwise `false`.

**Example**:
```typescript
if (scrollable.isNearLeft()) {
    console.log('Near left edge')
}
```

#### `isNearRight(): boolean`
Checks if the element is near the right edge.

- **Returns**: `true` if near the right edge, otherwise `false`.

**Example**:
```typescript
if (scrollable.isNearRight()) {
    console.log('Near right edge')
}
```

---

### **Scroll Direction Detection**

#### `getIsScrollingUp(): boolean`
Checks if the element is scrolling up.

- **Returns**: `true` if scrolling up, otherwise `false`.

**Example**:
```typescript
if (scrollable.getIsScrollingUp()) {
    console.log('Scrolling up')
}
```

#### `getIsScrollingDown(): boolean`
Checks if the element is scrolling down.

- **Returns**: `true` if scrolling down, otherwise `false`.

**Example**:
```typescript
if (scrollable.getIsScrollingDown()) {
    console.log('Scrolling down')
}
```

#### `getIsScrollingLeft(): boolean`
Checks if the element is scrolling left.

- **Returns**: `true` if scrolling left, otherwise `false`.

**Example**:
```typescript
if (scrollable.getIsScrollingLeft()) {
    console.log('Scrolling left')
}
```

#### `getIsScrollingRight(): boolean`
Checks if the element is scrolling right.

- **Returns**: `true` if scrolling right, otherwise `false`.

**Example**:
```typescript
if (scrollable.getIsScrollingRight()) {
    console.log('Scrolling right')
}
```

---

### **Event Handling**

#### `onScroll(callback: EventListener): this`
Adds an event listener for the `scroll` event.

- **Parameters**:
  - `callback`: Function to execute on a scroll event.

- **Returns**: The `Scrollable` instance for chaining.

**Example**:
```typescript
scrollable.onScroll(() => console.log('Scrolling'))
```

#### `onScrollEnd(callback: EventListener): this`
Adds an event listener for the `scrollend` event.

- **Parameters**:
  - `callback`: Function to execute on a scroll-end event.

- **Returns**: The `Scrollable` instance for chaining.

**Example**:
```typescript
scrollable.onScrollEnd(() => console.log('Scroll ended'))
```

---

## Examples

### Infinite Scrolling

```typescript
const scrollable = new Scrollable('.scroll-container', 100)

scrollable.infinite(
    () => console.log('Scrolling up'),
    () => console.log('Scrolling down'),
    () => console.log('Near top'),
    () => console.log('Near bottom'),
)
```

---

### Detecting Scroll Position and Direction

```typescript
const scrollable = new Scrollable('.scroll-container')

if (scrollable.isNearTop()) console.log('Near the top edge')
if (scrollable.isNearBottom()) console.log('Near the bottom edge')
if (scrollable.getIsScrollingDown()) console.log('Scrolling down')
if (scrollable.getIsScrollingUp()) console.log('Scrolling up')
```

---

### Programmatically Scroll to a Position

```typescript
const scrollable = new Scrollable('.scroll-container')
scrollable.scroll(300, 0)
console.log(scrollable.getCurrentPosition())
```
