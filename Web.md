# `Web` Class Documentation

The `Web` class extends the functionality of the `Dom` utility class, making it even more versatile for interacting with the DOM. It also introduces a shorthand function `$` for simpler and more intuitive element selection and manipulation.

## **Overview**

The `Web` class inherits all methods from the `Dom` class, making it a drop-in enhancement to the already powerful `Dom` utility. The `$` function simplifies creating instances of the `Web` class.

---

## **Usage**

### Importing the `Web` Class and `$` Function

To use the `Web` class or `$` function, import them into your project:

```typescript
import { Web, $ } from './Web'
```

---

## **Constructor**

### `constructor(selector: string)`
Initializes a `Web` instance by selecting an element with the provided CSS selector.

- **Parameters**:  
  `selector`: A CSS selector string to find the element.  

- **Throws**:  
  `DOMException` if the element is not found.

**Example**:
```typescript
const web = new Web('#app')
```

---

## **Shorthand Function**

### `$(selector: string): Web`
Creates a new instance of the `Web` class using a shorthand syntax.

- **Parameters**:  
  `selector`: A CSS selector string to find the element.  

- **Returns**:  
  A `Web` instance representing the selected element.

**Example**:
```typescript
const web = $('#app')
```

---

## **Features**

The `Web` class inherits all methods from the `Dom` class, allowing for seamless DOM manipulations. Here’s a summary of available methods:

### **Event Handling**
- `on(event: string, callback: EventListener): this`
- `click(): this`

### **Element Manipulation**
- `remove(): this`
- `append(child: HTMLElement): this`
- `appendElement(tag: string): this`
- `insertBefore(newNode: HTMLElement, referenceNode: HTMLElement): this`
- `removeChild(child: HTMLElement): this`
- `replaceChild(newChild: HTMLElement, oldChild: HTMLElement): this`

### **Content Manipulation**
- `setText(text: string): this`
- `getText(): string`
- `setHTML(html: string): this`
- `getHTML(): string`
- `empty(): this`

### **Attribute Manipulation**
- `setAttr(name: string, value: string): this`
- `getAttr(name: string): string | null`

### **CSS Class Manipulation**
- `addClass(className: string): this`
- `removeClass(className: string): this`
- `toggleClass(className: string): this`
- `hasClass(className: string): boolean`

### **CSS Style Manipulation**
- `setStyle(property: string, value: string): this`
- `getStyle(property: string): string`

### **Traversal**
- `parent(): HTMLElement | null`
- `next(): HTMLElement | null`
- `previous(): HTMLElement | null`
- `children(): HTMLElement[]`

### **Search**
- `find(selector: string): HTMLElement | null`
- `findAll(selector: string): HTMLElement[]`

### **Cloning**
- `clone(deep: boolean = true): HTMLElement`

---

## **Examples**

### **Basic Example**

Using the `Web` class:
```typescript
const web = new Web('#app')
web.setText('Hello, World!').addClass('active')
```

Using the `$` shorthand function:
```typescript
$('#app').setText('Hello, World!').addClass('active')
```

### **Chaining**

The `Web` class supports method chaining for concise and readable code:
```typescript
$('#container')
  .setHTML('<h1>Welcome</h1>')
  .addClass('header')
  .setStyle('color', 'blue')
  .appendElement('p')
  .setText('This is a paragraph.')
```

---

## **Shorthand Function Use Case**

The `$` function allows for a more intuitive syntax, similar to jQuery, while retaining the power and simplicity of the `Dom` and `Web` classes.

**Example**:
```typescript
$('#list')
  .appendElement('li')
  .setText('New List Item')
  .parent()
  ?.addClass('updated-list')
```
