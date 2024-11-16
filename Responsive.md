# Responsive Class Documentation

The `Responsive` class enhances the responsiveness of web applications by allowing dynamic adjustments of styles, visibility, padding, margin, and classes based on screen size. It also provides breakpoints and methods to handle screen size changes effectively.

---

## Features

- Dynamic style adjustments based on screen size.
- Breakpoint-based visibility controls.
- Customizable breakpoints.
- Debounced resize event handling.
- Apply padding, margin, and class changes dynamically.
- Easy to use and integrate with web applications.

---

## Installation

Include the `Responsive` class in your project by importing it:

```typescript
import { Responsive } from './Responsive'
```

---

## Usage

### Basic Setup

The `Responsive` class allows you to define callbacks for different screen breakpoints (`xs`, `lg`, `xl`, `xxl`).

```typescript
const responsive = new Responsive()
responsive.on(
    () => console.log('Extra-small screen'),
    () => console.log('Large screen'),
    () => console.log('Extra-large screen'),
    () => console.log('Extra-extra-large screen'),
)
```

### Setting Custom Breakpoints

You can customize the breakpoints to match your application's requirements.

```typescript
responsive.setBreakpoints({ xs: 0, lg: 600, xl: 900, xxl: 1200 })
```

### Adjusting Debounce Delay

To change the delay for the resize event debounce, use the `setDebounceDelay` method.

```typescript
responsive.setDebounceDelay(300)
```

---

## Methods

### **Responsive Behavior**

#### `on(xs: () => void, lg: () => void, xl: () => void, xxl: () => void): void`
Defines callbacks for each breakpoint.

- **Parameters**:
  - `xs`: Callback for the extra-small breakpoint.
  - `lg`: Callback for the large breakpoint.
  - `xl`: Callback for the extra-large breakpoint.
  - `xxl`: Callback for the extra-extra-large breakpoint.

**Example**:
```typescript
responsive.on(
    () => console.log('Extra-small screen'),
    () => console.log('Large screen'),
    () => console.log('Extra-large screen'),
    () => console.log('Extra-extra-large screen'),
)
```

#### `off(): void`
Removes the resize event listener and disables responsive behavior.

**Example**:
```typescript
responsive.off()
```

---

### **Dynamic Adjustments**

#### `setVisibility(element: HTMLElement, showOnBreakpoints: ('xs' | 'lg' | 'xl' | 'xxl')[]): void`
Shows or hides an element based on breakpoints.

- **Parameters**:
  - `element`: The HTML element to adjust visibility for.
  - `showOnBreakpoints`: Array of breakpoints where the element should be visible.

**Example**:
```typescript
const element = document.getElementById('myElement')
responsive.setVisibility(element!, ['xs', 'lg'])
```

#### `applyResponsiveClasses(element: HTMLElement, classes: { xs?: string; lg?: string; xl?: string; xxl?: string }): void`
Applies responsive class changes dynamically.

- **Parameters**:
  - `element`: The target HTML element.
  - `classes`: Object containing class names for each breakpoint.

**Example**:
```typescript
const element = document.getElementById('myElement')
responsive.applyResponsiveClasses(element!, {
    xs: 'mobile-class',
    lg: 'tablet-class',
    xl: 'desktop-class',
    xxl: 'large-desktop-class',
})
```

#### `applyResponsivePadding(element: HTMLElement, padding: { xs?: string; lg?: string; xl?: string; xxl?: string }): void`
Applies padding based on breakpoints.

- **Parameters**:
  - `element`: The HTML element to adjust padding for.
  - `padding`: Object containing padding values for each breakpoint.

**Example**:
```typescript
const element = document.getElementById('myElement')
responsive.applyResponsivePadding(element!, {
    xs: '5px',
    lg: '10px',
    xl: '15px',
    xxl: '20px',
})
```

#### `applyResponsiveMargin(element: HTMLElement, margin: { xs?: string; lg?: string; xl?: string; xxl?: string }): void`
Applies margin based on breakpoints.

- **Parameters**:
  - `element`: The HTML element to adjust margin for.
  - `margin`: Object containing margin values for each breakpoint.

**Example**:
```typescript
const element = document.getElementById('myElement')
responsive.applyResponsiveMargin(element!, {
    xs: '5px',
    lg: '10px',
    xl: '15px',
    xxl: '20px',
})
```

---

### **Utilities**

#### `setBreakpoints(breakpoints: { xs?: number; lg?: number; xl?: number; xxl?: number }): this`
Customizes breakpoints for the responsive behavior.

- **Parameters**:
  - `breakpoints`: Object with new values for each breakpoint.

**Example**:
```typescript
responsive.setBreakpoints({ xs: 0, lg: 600, xl: 900, xxl: 1200 })
```

#### `setDebounceDelay(delay: number): this`
Adjusts the debounce delay for the resize event.

- **Parameters**:
  - `delay`: Time in milliseconds.

**Example**:
```typescript
responsive.setDebounceDelay(300)
```

#### `getCurrentBreakpoint(): 'xs' | 'lg' | 'xl' | 'xxl'`
Returns the current breakpoint based on the screen width.

**Example**:
```typescript
const currentBreakpoint = responsive.getCurrentBreakpoint()
console.log('Current breakpoint:', currentBreakpoint)
```

---

## Examples

### Visibility Adjustment

```typescript
const element = document.getElementById('header')
responsive.setVisibility(element!, ['lg', 'xl'])
```

---

### Applying Responsive Classes

```typescript
const element = document.getElementById('content')
responsive.applyResponsiveClasses(element!, {
    xs: 'mobile-class',
    lg: 'tablet-class',
    xl: 'desktop-class',
    xxl: 'large-desktop-class',
})
```

---

### Adjusting Padding Dynamically

```typescript
const element = document.getElementById('box')
responsive.applyResponsivePadding(element!, {
    xs: '5px',
    lg: '10px',
    xl: '15px',
    xxl: '20px',
})
```

---

### Removing Responsive Behavior

```typescript
responsive.off()
```

---

### Current Breakpoint Detection

```typescript
console.log('Current breakpoint:', responsive.getCurrentBreakpoint())
```
