# Human Class Documentation

The `Human` class extends the `Web` class, offering advanced event detection to analyze user behavior, including typing speed, scrolling patterns, and user interactions with elements. It is designed to identify potential user intentions, such as hesitation, urgency, or disengagement, enabling the creation of adaptive and responsive web interfaces.

---

## Features

- Detects user behaviors such as slow typing, rapid clicks, and prolonged hovering.
- Identifies patterns like fast scrolling, frequent page returns, and idle states.
- Monitors advanced interactions, such as circular mouse movements and repeated form submissions.
- Provides customizable thresholds and delays for all detection methods.

---

## Installation

To use the `Human` class, import it into your project:

```typescript
import { Human } from './Human'
```

---

## Usage

### Basic Example

Create an instance of the `Human` class by selecting a DOM element via a CSS selector:

```typescript
const inputField = new Human('#inputField')
inputField.onSlowTyping(() => console.log('User is typing slowly'), 1500)
```

---

## API Documentation

### **Constructor**

#### `constructor(selector: string)`
Initializes a `Human` instance for the specified DOM element.

- **Parameters**:
  - `selector`: A CSS selector string to identify the target DOM element.

- **Throws**:
  - `DOMException` if the element is not found.

**Example**:
```typescript
const element = new Human('#myElement')
```

---

### **Methods**

#### `onSlowTyping(callback: EventListener, delay: number = 1000): this`
Detects slow typing in an input field.

- **Parameters**:
  - `callback`: Function to execute when slow typing is detected.
  - `delay`: Time in milliseconds between key presses to detect slow typing (default is `1000ms`).

**Example**:
```typescript
const inputField = new Human('#inputField')
inputField.onSlowTyping(() => console.log('User is typing slowly'), 1500)
```

---

#### `onProlongedHover(callback: EventListener, duration: number = 2000): this`
Detects prolonged hovering over an element.

- **Parameters**:
  - `callback`: Function to execute when prolonged hovering is detected.
  - `duration`: Time in milliseconds to consider a hover as prolonged (default is `2000ms`).

**Example**:
```typescript
const element = new Human('#hoverElement')
element.onProlongedHover(() => console.log('User is hovering over element'), 3000)
```

---

#### `onIdle(callback: EventListener, idleTime: number = 5000): this`
Detects when a user is inactive for a specified duration.

- **Parameters**:
  - `callback`: Function to execute when the user becomes idle.
  - `idleTime`: Time in milliseconds of inactivity to consider the user as idle (default is `5000ms`).

**Example**:
```typescript
const userActivity = new Human('#activityElement')
userActivity.onIdle(() => console.log('User is idle'), 6000)
```

---

#### `onRapidClicks(callback: EventListener, clickThreshold: number = 3, interval: number = 500): this`
Detects rapid, repetitive clicks.

- **Parameters**:
  - `callback`: Function to execute when rapid clicks are detected.
  - `clickThreshold`: Number of clicks within the interval to trigger detection (default is `3`).
  - `interval`: Time in milliseconds to track the click sequence (default is `500ms`).

**Example**:
```typescript
const button = new Human('#button')
button.onRapidClicks(() => console.log('User clicked rapidly'), 3, 500)
```

---

#### `onUserReturn(callback: EventListener): this`
Detects when a user returns to the page after leaving.

- **Parameters**:
  - `callback`: Function to execute when the user returns to the page.

**Example**:
```typescript
const page = new Human('#pageElement')
page.onUserReturn(() => console.log('User returned to the page'))
```

---

#### `onFastScroll(callback: EventListener, speedThreshold: number = 1000): this`
Detects rapid scrolling.

- **Parameters**:
  - `callback`: Function to execute when fast scrolling is detected.
  - `speedThreshold`: Minimum scroll speed in pixels per second to trigger detection (default is `1000`).

**Example**:
```typescript
const scrollTracker = new Human('#scrollElement')
scrollTracker.onFastScroll(() => console.log('User is scrolling quickly'), 1200)
```

---

#### `onRepeatedSubmissions(callback: EventListener, threshold: number = 2, interval: number = 1000): this`
Detects repeated form submissions.

- **Parameters**:
  - `callback`: Function to execute when repeated submissions are detected.
  - `threshold`: Number of submissions within the interval to trigger detection (default is `2`).
  - `interval`: Time frame in milliseconds to track submissions (default is `1000ms`).

**Example**:
```typescript
const form = new Human('#form')
form.onRepeatedSubmissions(() => console.log('Form submitted multiple times'), 2, 1500)
```

---

#### `onFormFieldHesitation(callback: EventListener, idleThreshold: number = 2000): this`
Detects hesitation while filling out form fields.

- **Parameters**:
  - `callback`: Function to execute when hesitation is detected.
  - `idleThreshold`: Time in milliseconds to consider as hesitation (default is `2000ms`).

**Example**:
```typescript
const formField = new Human('#formField')
formField.onFormFieldHesitation(() => console.log('User hesitated in filling out the form'), 2000)
```

---

#### `onIdleMouseLoop(callback: EventListener, radius: number = 50, threshold: number = 5): this`
Detects if the user is moving their mouse in a circular motion.

- **Parameters**:
  - `callback`: Function to execute when idle mouse looping is detected.
  - `radius`: Radius to consider for circular motion (default is `50px`).
  - `threshold`: Number of movements within the radius to trigger detection (default is `5`).

**Example**:
```typescript
const mouseTracker = new Human('#element')
mouseTracker.onIdleMouseLoop(() => console.log('User is idly looping the mouse'), 50, 5)
```

---

#### `onFrequentReturns(callback: EventListener, returnThreshold: number = 3): this`
Detects multiple user returns to the page, indicating frequent distractions.

- **Parameters**:
  - `callback`: Function to execute when multiple returns are detected.
  - `returnThreshold`: Number of returns to trigger detection (default is `3`).

**Example**:
```typescript
const userReturnTracker = new Human('#element')
userReturnTracker.onFrequentReturns(() => console.log('User returned multiple times'), 3)
```

---

## Examples

### Detect Slow Typing

```typescript
const inputField = new Human('#inputField')
inputField.onSlowTyping(() => console.log('User is typing slowly'), 2000)
```

### Detect Prolonged Hovering

```typescript
const hoverElement = new Human('#hoverElement')
hoverElement.onProlongedHover(() => console.log('User is hovering'), 3000)
```

### Detect Rapid Clicks

```typescript
const button = new Human('#button')
button.onRapidClicks(() => console.log('User clicked rapidly'), 5, 1000)
```

### Detect User Inactivity

```typescript
const activityTracker = new Human('#activityElement')
activityTracker.onIdle(() => console.log('User is inactive'), 8000)
```
