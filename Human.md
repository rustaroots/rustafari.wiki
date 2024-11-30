# **`Human` Class**

The `Human` class extends the `Web` class to provide advanced user interaction tracking and behavior detection. It allows developers to detect specific user behaviors like slow typing, prolonged hovering, idle time, rapid clicks, and more.

## **Constructor**

### `constructor(selector: string)`
Creates an instance of the `Human` class for a specified DOM element.

- **Parameters:**
  - `selector` *(string)*: The CSS selector to find the target element.

- **Example:**
  ```typescript
  const human = new Human("#inputField");
  ```

---

## **Methods**

### 1. `onSlowTyping`

Detects slow typing in an input field, which might indicate hesitation or uncertainty.

```typescript
onSlowTyping(callback: EventListener, delay: number = 1000): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when slow typing is detected.
  - `delay` *(number, optional)*: Time in milliseconds between key presses to consider as slow typing. Default is `1000`.

- **Example:**
  ```typescript
  const inputField = new Human("#inputField");
  inputField.onSlowTyping(() => console.log("User is typing slowly"), 1500);
  ```

---

### 2. `onProlongedHover`

Detects when a user hovers over an element for an extended period.

```typescript
onProlongedHover(callback: EventListener, duration: number = 2000): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when prolonged hovering is detected.
  - `duration` *(number, optional)*: Time in milliseconds to consider a hover as prolonged. Default is `2000`.

- **Example:**
  ```typescript
  const element = new Human("#hoverElement");
  element.onProlongedHover(() => console.log("User is hovering over the element"), 3000);
  ```

---

### 3. `onIdle`

Detects when a user becomes idle due to inactivity.

```typescript
onIdle(callback: EventListener, idleTime: number = 5000): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when the user becomes idle.
  - `idleTime` *(number, optional)*: Time in milliseconds of inactivity to consider the user as idle. Default is `5000`.

- **Example:**
  ```typescript
  const activity = new Human("#page");
  activity.onIdle(() => console.log("User is idle"), 6000);
  ```

---

### 4. `onRapidClicks`

Detects rapid, repetitive clicks within a specified time frame.

```typescript
onRapidClicks(callback: EventListener, clickThreshold: number = 3, interval: number = 500): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when rapid clicks are detected.
  - `clickThreshold` *(number, optional)*: Number of clicks to detect rapid behavior. Default is `3`.
  - `interval` *(number, optional)*: Time frame in milliseconds to track clicks. Default is `500`.

- **Example:**
  ```typescript
  const button = new Human("#button");
  button.onRapidClicks(() => console.log("Rapid clicks detected"), 3, 1000);
  ```

---

### 5. `onUserReturn`

Detects when a user returns to the page after leaving.

```typescript
onUserReturn(callback: EventListener): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when the user returns to the page.

- **Example:**
  ```typescript
  const page = new Human("#content");
  page.onUserReturn(() => console.log("User returned to the page"));
  ```

---

### 6. `onFastScroll`

Detects rapid scrolling, potentially indicating user impatience.

```typescript
onFastScroll(callback: EventListener, speedThreshold: number = 1000): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when fast scrolling is detected.
  - `speedThreshold` *(number, optional)*: Minimum scroll speed in pixels per second to trigger detection. Default is `1000`.

- **Example:**
  ```typescript
  const page = new Human("#page");
  page.onFastScroll(() => console.log("Fast scrolling detected"), 1200);
  ```

---

### 7. `onRepeatedSubmissions`

Detects repeated form submissions within a short time frame, suggesting impatience.

```typescript
onRepeatedSubmissions(callback: EventListener, threshold: number = 2, interval: number = 1000): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when repeated submissions are detected.
  - `threshold` *(number, optional)*: Number of submissions to detect impatience. Default is `2`.
  - `interval` *(number, optional)*: Time frame in milliseconds to track submissions. Default is `1000`.

- **Example:**
  ```typescript
  const form = new Human("#form");
  form.onRepeatedSubmissions(() => console.log("Multiple form submissions detected"), 2, 1500);
  ```

---

### 8. `onFormFieldHesitation`

Detects hesitation while filling out form fields by tracking idle time between focus and input.

```typescript
onFormFieldHesitation(callback: EventListener, idleThreshold: number = 2000): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when hesitation is detected.
  - `idleThreshold` *(number, optional)*: Time in milliseconds to consider hesitation. Default is `2000`.

- **Example:**
  ```typescript
  const field = new Human("#field");
  field.onFormFieldHesitation(() => console.log("User hesitated in filling out the field"), 2000);
  ```

---

### 9. `onIdleMouseLoop`

Detects if the user is moving their mouse in a circular motion.

```typescript
onIdleMouseLoop(callback: EventListener, radius: number = 50, threshold: number = 5): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when idle mouse looping is detected.
  - `radius` *(number, optional)*: Radius in pixels to consider circular motion. Default is `50`.
  - `threshold` *(number, optional)*: Number of movements within the radius to detect looping. Default is `5`.

- **Example:**
  ```typescript
  const tracker = new Human("#tracker");
  tracker.onIdleMouseLoop(() => console.log("User is idly looping the mouse"), 50, 5);
  ```

---

### 10. `onFrequentReturns`

Detects multiple user returns to the page, indicating frequent distractions.

```typescript
onFrequentReturns(callback: EventListener, returnThreshold: number = 3): this
```

- **Parameters:**
  - `callback` *(EventListener)*: Function to execute when frequent returns are detected.
  - `returnThreshold` *(number, optional)*: Number of returns to trigger detection. Default is `3`.

- **Example:**
  ```typescript
  const returnTracker = new Human("#page");
  returnTracker.onFrequentReturns(() => console.log("Frequent returns detected"), 3);
  ```

---

## **Helper Methods**

### 1. `createEvent`

Creates a custom event for specific detections.

```typescript
private createEvent(eventName: string, detail?: any): Event
```

- **Parameters:**
  - `eventName` *(string)*: The name of the event.
  - `detail` *(any, optional)*: Additional data to include in the event.

---

### 2. `debounce`

Debounces repetitive function calls to optimize performance.

```typescript
private debounce(func: (...args: any[]) => void, delay: number): (...args: any[]) => void
```

- **Parameters:**
  - `func` *(function)*: The function to debounce.
  - `delay` *(number)*: Delay in milliseconds before executing the function.

---

### **Overall Benefits**

- **Comprehensive Detection:**
  - Covers a wide range of user behaviors, including hesitation, rapid actions, and inactivity.

- **Customization:**
  - Configurable thresholds and parameters for precise detection.

- **Type Safety:**
  - Fully typed in TypeScript for robust development.

- **Ease of Use:**
  - Chainable methods and detailed events simplify integration.