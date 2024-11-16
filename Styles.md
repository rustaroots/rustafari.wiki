# `Styles` Class Documentation

The `Styles` class extends the `Dom` class, providing utility methods to apply and manage inline CSS styles on DOM elements. It simplifies common styling tasks, such as setting margins, padding, flexbox, grid layouts, and background colors, while supporting method chaining for clean and readable code.

---

## Features

- Apply inline CSS styles directly to elements.
- Show or hide elements with `display` properties.
- Flexbox and grid layout utilities.
- Center elements easily.
- Manage margins, padding, borders, and background colors.

---

## Installation

To use the `Styles` class, import it into your project:

```typescript
import { Styles } from './Styles'
```

---

## Usage

### Basic Example

Create an instance of the `Styles` class by selecting a DOM element via a CSS selector:

```typescript
const element = new Styles('#myElement')
element.css('color: blue; font-weight: bold;').show()
```

---

## API Documentation

### **Constructor**

#### `constructor(selector: string)`
Initializes a `Styles` instance for the specified DOM element.

- **Parameters**:
  - `selector`: A CSS selector string to identify the target DOM element.

- **Throws**:
  - `DOMException` if the element is not found.

**Example**:
```typescript
const element = new Styles('#myElement')
```

---

### **Methods**

#### `css(styles: string): this`
Applies inline CSS styles to the element.

- **Parameters**:
  - `styles`: A string containing CSS styles (e.g., `"color: red; font-size: 20px;"`).

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.css('color: red; font-size: 20px;')
```

---

#### `show(): this`
Displays the element by setting `display: block`.

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.show()
```

---

#### `hide(): this`
Hides the element by setting `display: none`.

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.hide()
```

---

#### `center(): this`
Centers the element both horizontally and vertically using flexbox.

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.center()
```

---

#### `flex(direction = 'row', justifyContent = 'flex-start', alignItems = 'stretch'): this`
Configures the element as a flex container with customizable alignment.

- **Parameters**:
  - `direction`: The flex direction (`row`, `column`, etc.).
  - `justifyContent`: Alignment along the main axis (`center`, `space-between`, etc.).
  - `alignItems`: Alignment along the cross axis (`center`, `flex-start`, etc.).

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.flex('column', 'center', 'center')
```

---

#### `grid(columns: string, rows?: string, gap = '0px'): this`
Configures the element as a grid container with specified columns, rows, and gap.

- **Parameters**:
  - `columns`: The grid template for columns (e.g., `"1fr 1fr"`).
  - `rows`: The grid template for rows (optional, e.g., `"auto auto"`).
  - `gap`: The gap between grid items (default is `"0px"`).

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.grid('1fr 1fr', 'auto auto', '10px')
```

---

#### `border(width: string, style: string, color: string): this`
Adds a border to the element.

- **Parameters**:
  - `width`: Border width (e.g., `"1px"`).
  - `style`: Border style (e.g., `"solid"`).
  - `color`: Border color (e.g., `"black"`).

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.border('2px', 'solid', 'blue')
```

---

#### `margin(margin: string): this`
Sets a margin around the element.

- **Parameters**:
  - `margin`: Margin size (e.g., `"10px"` or `"5px 10px"`).

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.margin('15px')
```

---

#### `padding(padding: string): this`
Sets padding inside the element.

- **Parameters**:
  - `padding`: Padding size (e.g., `"10px"` or `"5px 10px"`).

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.padding('20px')
```

---

#### `background(color: string): this`
Sets the background color of the element.

- **Parameters**:
  - `color`: Background color (e.g., `"red"` or `"#FF0000"`).

- **Returns**: The `Styles` instance for chaining.

**Example**:
```typescript
element.background('lightblue')
```

---

## Examples

### Show and Hide an Element

```typescript
const element = new Styles('#myElement')
element.hide() // Hides the element
element.show() // Displays the element
```

---

### Center an Element

```typescript
const element = new Styles('#myElement')
element.center()
```

---

### Apply Flexbox Layout

```typescript
const container = new Styles('#container')
container.flex('row', 'space-between', 'center')
```

---

### Apply Grid Layout

```typescript
const gridContainer = new Styles('#gridContainer')
gridContainer.grid('1fr 1fr', 'auto auto', '10px')
```

---

### Add Borders and Set Background

```typescript
const box = new Styles('#box')
box.border('2px', 'solid', 'blue').background('lightgray')
```

---

### Adjust Margins and Padding

```typescript
const element = new Styles('#content')
element.margin('20px').padding('15px')
```
