Here’s a detailed `DOM.md` file documenting the `Dom` utility class with examples and explanations for each method.

---

# `Dom` Class Documentation

The `Dom` class is a utility for common DOM manipulations, enabling cleaner and more concise interactions with HTML elements. It provides a wide array of methods for event handling, element manipulation, and styling, while supporting method chaining for improved developer experience.

## **Usage**

To use the `Dom` class, create an instance by passing a CSS selector to the constructor. Once instantiated, the class provides methods to manipulate the selected element.

```typescript
import { Dom } from './Dom'

const dom = new Dom('#my-element')
```

---

## **Constructor**

### `constructor(selector: string)`
Creates a new `Dom` instance by selecting the element matching the provided selector.

- **Parameters**:  
  `selector`: A CSS selector string to find the element.  

- **Throws**:  
  `DOMException` if the element is not found.

**Example**:
```typescript
const dom = new Dom('#app')
```

---

## **Methods**

### **Event Handling**

#### `on(event: string, callback: EventListener): this`
Adds an event listener to the element.

**Example**:
```typescript
dom.on('click', () => alert('Clicked!'))
```

#### `click(): this`
Triggers a click event on the element.

**Example**:
```typescript
dom.click()
```

---

### **Element Manipulation**

#### `remove(): this`
Removes the element from the DOM.

**Example**:
```typescript
dom.remove()
```

#### `append(child: HTMLElement): this`
Appends a child element to the current element.

**Example**:
```typescript
const child = document.createElement('div')
dom.append(child)
```

#### `appendElement(tag: string): this`
Creates and appends a new child element.

**Example**:
```typescript
dom.appendElement('span')
```

#### `insertBefore(newNode: HTMLElement, referenceNode: HTMLElement): this`
Inserts a new element before a reference element.

**Example**:
```typescript
const newNode = document.createElement('div')
const referenceNode = document.querySelector('.child')
dom.insertBefore(newNode, referenceNode)
```

#### `removeChild(child: HTMLElement): this`
Removes a child element.

**Example**:
```typescript
const child = document.querySelector('.child')
dom.removeChild(child)
```

#### `replaceChild(newChild: HTMLElement, oldChild: HTMLElement): this`
Replaces a child element with a new element.

**Example**:
```typescript
const newChild = document.createElement('span')
const oldChild = document.querySelector('.child')
dom.replaceChild(newChild, oldChild)
```

---

### **Content Manipulation**

#### `setText(text: string): this`
Sets the text content of the element.

**Example**:
```typescript
dom.setText('Hello, World!')
```

#### `getText(): string`
Gets the text content of the element.

**Example**:
```typescript
const text = dom.getText()
console.log(text)
```

#### `setHTML(html: string): this`
Sets the inner HTML of the element.

**Example**:
```typescript
dom.setHTML('<strong>Bold Text</strong>')
```

#### `getHTML(): string`
Gets the inner HTML of the element.

**Example**:
```typescript
const html = dom.getHTML()
console.log(html)
```

#### `empty(): this`
Removes all children from the element.

**Example**:
```typescript
dom.empty()
```

---

### **Attribute Manipulation**

#### `setAttr(name: string, value: string): this`
Sets an attribute on the element.

**Example**:
```typescript
dom.setAttr('data-id', '123')
```

#### `getAttr(name: string): string | null`
Gets the value of an attribute.

**Example**:
```typescript
const value = dom.getAttr('data-id')
console.log(value)
```

---

### **CSS Class Manipulation**

#### `addClass(className: string): this`
Adds a CSS class to the element.

**Example**:
```typescript
dom.addClass('highlight')
```

#### `removeClass(className: string): this`
Removes a CSS class from the element.

**Example**:
```typescript
dom.removeClass('highlight')
```

#### `toggleClass(className: string): this`
Toggles a CSS class on the element.

**Example**:
```typescript
dom.toggleClass('hidden')
```

#### `hasClass(className: string): boolean`
Checks if the element has a specific class.

**Example**:
```typescript
const hasClass = dom.hasClass('visible')
console.log(hasClass)
```

---

### **CSS Style Manipulation**

#### `setStyle(property: string, value: string): this`
Sets a CSS property on the element.

**Example**:
```typescript
dom.setStyle('color', 'red')
```

#### `getStyle(property: string): string`
Gets the value of a CSS property.

**Example**:
```typescript
const color = dom.getStyle('color')
console.log(color)
```

---

### **Traversal**

#### `parent(): HTMLElement | null`
Gets the parent element.

**Example**:
```typescript
const parent = dom.parent()
console.log(parent)
```

#### `next(): HTMLElement | null`
Gets the next sibling element.

**Example**:
```typescript
const next = dom.next()
console.log(next)
```

#### `previous(): HTMLElement | null`
Gets the previous sibling element.

**Example**:
```typescript
const previous = dom.previous()
console.log(previous)
```

#### `children(): HTMLElement[]`
Gets all child elements.

**Example**:
```typescript
const children = dom.children()
console.log(children)
```

---

### **Search**

#### `find(selector: string): HTMLElement | null`
Finds the first descendant matching the selector.

**Example**:
```typescript
const child = dom.find('.child')
console.log(child)
```

#### `findAll(selector: string): HTMLElement[]`
Finds all descendants matching the selector.

**Example**:
```typescript
const children = dom.findAll('.child')
console.log(children)
```

---

### **Cloning**

#### `clone(deep: boolean = true): HTMLElement`
Clones the element.

**Example**:
```typescript
const clone = dom.clone()
document.body.appendChild(clone)
```

---

## **Chaining Example**

The `Dom` class supports method chaining, enabling multiple operations in a single statement.

```typescript
new Dom('#container')
  .setText('Hello')
  .setStyle('color', 'blue')
  .addClass('greeting')
  .appendElement('p')
  .setHTML('<em>Welcome to the Dom class!</em>')
```

This chain of methods will:
1. Set the text of `#container` to "Hello".
2. Change its text color to blue.
3. Add the `greeting` CSS class.
4. Append a new `<p>` element.
5. Set the inner HTML of the appended `<p>` to emphasize text.

---

## **Conclusion**

The `Dom` class is a powerful tool for simplifying DOM manipulations. Its extensive method set and chaining capabilities make it suitable for building dynamic, interactive web applications with ease.