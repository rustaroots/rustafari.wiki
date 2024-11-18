### `Grid` Class Documentation

The `Grid` class is a TypeScript utility for dynamically creating and managing responsive CSS grids. This class simplifies grid generation, styling, and item management, making it ideal for building structured layouts.

---

### Features

1. **Dynamic Grid Generation**: Create a grid with customizable columns and spacing.
2. **Responsive Breakpoints**: Adjust the number of columns based on screen size.
3. **Dynamic Item Addition**: Add content to the grid programmatically.
4. **Fluent API**: Chainable methods for cleaner code.

---

### Constructor

#### `constructor(selector: string)`

Initializes the `Grid` class by selecting a container element.

- **Parameters**:
  - `selector`: A string representing a CSS selector for the grid container.
- **Throws**: If the container element is not found, an error is thrown.

**Example**:

```typescript
const grid = new Grid('#grid-container');
```

---

### Methods

#### `generateGrid(options: { columns: number; gap?: string; breakpoints?: { [key: string]: number }; }): this`

Generates a CSS grid inside the container element with optional responsive breakpoints.

- **Parameters**:
  - `options`: An object containing:
    - `columns`: (required) Number of columns for the grid.
    - `gap`: (optional) Spacing between grid items. Default is `'1rem'`.
    - `breakpoints`: (optional) An object specifying the number of columns at different screen widths. Keys are breakpoint widths (e.g., `"768px"`) and values are the number of columns.
- **Returns**: The instance of the `Grid` class (for chaining).

**Example**:

```typescript
grid.generateGrid({
  columns: 4,
  gap: '1rem',
  breakpoints: {
    '1200px': 3,
    '768px': 2,
    '480px': 1,
  },
});
```

---

#### `addItem(content: string | HTMLElement): this`

Adds an item to the grid container.

- **Parameters**:
  - `content`: The content to be added, either as a string (inner HTML) or as an `HTMLElement`.
- **Returns**: The instance of the `Grid` class (for chaining).

**Example**:

```typescript
grid.addItem('Grid Item 1');
grid.addItem(document.createElement('button'));
```

---

### Example Usage

```typescript
// Create a Grid instance
const grid = new Grid('#grid-container');

// Generate a responsive grid with 4 columns
grid.generateGrid({
  columns: 4,
  gap: '1rem',
  breakpoints: {
    '1200px': 3, // 3 columns for screens <= 1200px
    '768px': 2,  // 2 columns for screens <= 768px
    '480px': 1,  // 1 column for screens <= 480px
  },
});

// Add items to the grid
grid.addItem('Item 1');
grid.addItem('Item 2');
grid.addItem('Item 3');
grid.addItem('Item 4');
```

---

### HTML Template

Ensure the container element exists in your HTML file:

```html
<div id="grid-container" class="grid-container"></div>
```

---

### Generated CSS Example

For a grid with 4 columns and responsive breakpoints, the following CSS will be dynamically generated:

```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}

@media (max-width: 1200px) {
  .grid-container {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .grid-container {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .grid-container {
    grid-template-columns: repeat(1, 1fr);
  }
}
```

---

### Fluent API Example

The chainable methods make the API usage cleaner:

```typescript
const grid = new Grid('#grid-container')
  .generateGrid({
    columns: 3,
    gap: '10px',
    breakpoints: {
      '1024px': 2,
      '600px': 1,
    },
  })
  .addItem('Item 1')
  .addItem('Item 2')
  .addItem('Item 3');
```

---

### Browser Support

- **Modern Browsers**: Fully supported.
- **Older Browsers**: Ensure support for CSS Grid and Media Queries.

---

### Use Cases

1. **Photo Galleries**: Display images in a responsive grid.
2. **Dashboard Layouts**: Create flexible and dynamic admin interfaces.
3. **Product Listings**: Build e-commerce product grids.

With this `Grid` class, you can efficiently build responsive layouts while maintaining clean and modular code.