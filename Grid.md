# **`Grid` Class Documentation**

The `Grid` class is a utility for creating and managing responsive CSS grids. It provides an object-oriented interface to define grid layouts, add items, and apply dynamic styles.

---

## **Constructor**

### `constructor(selector: string)`

Initializes the grid on a specified container element.

- **Parameters:**
  - `selector` *(string)*: A CSS selector to identify the grid container.

- **Throws:**
  - `Error` if the container element is not found.

- **Example:**
  ```typescript
  const grid = new Grid("#my-grid");
  ```

---

## **Methods**

### 1. `generateGrid`

Configures the grid layout with specified options.

```typescript
generateGrid(options: {
    columns: number;
    gap?: string;
    breakpoints?: { [key: string]: number };
}): this
```

- **Parameters:**
  - `options` *(object)*: Configuration options for the grid.
    - `columns` *(number)*: Number of columns in the grid.
    - `gap` *(string, optional)*: Gap between grid items. Default is `"1rem"`.
    - `breakpoints` *(object, optional)*: Responsive settings where keys are media query breakpoints and values are column counts.

- **Returns:**
  - The current instance of the `Grid` class for method chaining.

- **Example:**
  ```typescript
  grid.generateGrid({
      columns: 3,
      gap: "20px",
      breakpoints: {
          "768px": 2,
          "480px": 1,
      },
  });
  ```

---

### 2. `addItem`

Adds an item to the grid.

```typescript
addItem(content: string | HTMLElement, className: string = "grid-item"): this
```

- **Parameters:**
  - `content` *(string | HTMLElement)*: The content of the grid item. Can be HTML as a string or an existing DOM element.
  - `className` *(string, optional)*: Class name for the grid item. Default is `"grid-item"`.

- **Returns:**
  - The current instance of the `Grid` class for method chaining.

- **Example:**
  ```typescript
  grid.addItem("<p>Grid Item 1</p>");
  grid.addItem(document.createElement("div"), "custom-class");
  ```

---

### 3. `clearItems`

Removes all grid items from the container.

```typescript
clearItems(): this
```

- **Returns:**
  - The current instance of the `Grid` class for method chaining.

- **Example:**
  ```typescript
  grid.clearItems();
  ```

---

### 4. `setStyle`

Sets a specific style on the grid container.

```typescript
setStyle(property: string, value: string): this
```

- **Parameters:**
  - `property` *(string)*: The name of the CSS property to set.
  - `value` *(string)*: The value for the specified CSS property.

- **Returns:**
  - The current instance of the `Grid` class for method chaining.

- **Example:**
  ```typescript
  grid.setStyle("background-color", "lightblue");
  ```

---

### 5. `setColumns`

Dynamically updates the number of columns in the grid.

```typescript
setColumns(columns: number): this
```

- **Parameters:**
  - `columns` *(number)*: The number of columns to set.

- **Returns:**
  - The current instance of the `Grid` class for method chaining.

- **Example:**
  ```typescript
  grid.setColumns(4);
  ```

---

### 6. `setGap`

Sets the gap between grid items.

```typescript
setGap(gap: string): this
```

- **Parameters:**
  - `gap` *(string)*: The gap value to set (e.g., `"10px"`, `"1rem"`).

- **Returns:**
  - The current instance of the `Grid` class for method chaining.

- **Example:**
  ```typescript
  grid.setGap("15px");
  ```

---

### **Private Methods**

#### 1. `ensureUniqueClass`

Ensures the container has a unique class for applying styles. If the container does not already have a class, a unique class name is generated and applied.

```typescript
private ensureUniqueClass(): string
```

- **Returns:**
  - The unique class name as a string.

---

## **Usage Examples**

### **Basic Grid Setup**

```typescript
const grid = new Grid("#grid-container");
grid.generateGrid({ columns: 4, gap: "10px" });
grid.addItem("<p>Item 1</p>");
grid.addItem("<p>Item 2</p>");
grid.addItem("<p>Item 3</p>");
```

---

### **Responsive Grid**

```typescript
const responsiveGrid = new Grid("#responsive-grid");
responsiveGrid.generateGrid({
    columns: 3,
    gap: "20px",
    breakpoints: {
        "1024px": 2, // 2 columns for screens <= 1024px
        "768px": 1,  // 1 column for screens <= 768px
    },
});
responsiveGrid.addItem("<p>Responsive Item 1</p>");
responsiveGrid.addItem("<p>Responsive Item 2</p>");
```

---

### **Dynamic Updates**

```typescript
const dynamicGrid = new Grid("#dynamic-grid");
dynamicGrid.generateGrid({ columns: 4, gap: "10px" });

// Add new items dynamically
dynamicGrid.addItem("<p>Dynamic Item 1</p>");
dynamicGrid.addItem("<p>Dynamic Item 2</p>");

// Update grid columns
dynamicGrid.setColumns(2);

// Change gap between items
dynamicGrid.setGap("20px");

// Clear all items
dynamicGrid.clearItems();
```

---

### **Custom Styles**

```typescript
const styledGrid = new Grid("#styled-grid");
styledGrid.generateGrid({ columns: 3 });
styledGrid.setStyle("border", "1px solid black");
styledGrid.setStyle("padding", "10px");
```

---

## **Key Features**

1. **Responsive Design:**
   - Easily configure breakpoints for dynamic grid layouts.

2. **Dynamic Content:**
   - Add, update, or clear items programmatically.

3. **Custom Styling:**
   - Apply custom styles directly to the grid container.

4. **Fluent API:**
   - Chainable methods for concise and readable code.

---

Let me know if you'd like additional features or further refinements!