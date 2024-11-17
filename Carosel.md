# Carousel Class Documentation

## Overview

The `Carousel` class is a lightweight and customizable TypeScript implementation for creating interactive carousels. It supports both manual navigation (via controls) and automatic scrolling with a configurable interval.

---

## Features

- **Automatic Scrolling**: Automatically transitions slides after a set interval.
- **Manual Navigation**: Previous and next buttons for user control.
- **Responsive Design**: Works with flexbox layout, ensuring a responsive carousel.
- **Customizable**: Easily adapt styles and behavior to match your needs.
- **Jump to Slide**: Directly navigate to a specific slide programmatically.
- **Pause Auto-Scroll**: Stop the automatic scrolling when needed.

---

## Installation

To use this class in your project, add the TypeScript file containing the `Carousel` class to your project, or copy the implementation directly.

---

## Example Usage

### HTML Structure

```html
<div id="carousel-container">
    <div class="slide">Slide 1</div>
    <div class="slide">Slide 2</div>
    <div class="slide">Slide 3</div>
</div>
```

### CSS (Basic Styling)

```css
#carousel-container {
    width: 100%;
    height: 300px;
    background: #ddd;
    position: relative;
}

.slide {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: lightgray;
    font-size: 24px;
    color: #333;
    text-align: center;
}
```

### TypeScript Code

```typescript
document.addEventListener("DOMContentLoaded", () => {
    // Initialize a carousel with 5-second auto-scroll
    const myCarousel = new Carousel("#carousel-container", 5000);

    // Stop auto-scroll after 10 seconds
    setTimeout(() => {
        myCarousel.stopAutoScroll();
    }, 10000);

    // Jump to the third slide after 15 seconds
    setTimeout(() => {
        myCarousel.goToSlide(2);
    }, 15000);
});
```

---

## API Documentation

### Constructor

#### `new Carousel(containerSelector: string, autoScrollInterval: number = 3000)`

**Parameters**:
- `containerSelector` (string): A CSS selector for the carousel container.
- `autoScrollInterval` (number, optional): Time (in milliseconds) between automatic slide transitions. Default is `3000` (3 seconds).

**Example**:
```typescript
const myCarousel = new Carousel("#carousel-container", 5000);
```

---

### Public Methods

#### `stopAutoScroll(): void`

Stops the automatic scrolling of slides.

**Example**:
```typescript
myCarousel.stopAutoScroll();
```

---

#### `goToSlide(index: number): void`

Navigates to a specific slide based on its index (0-based).

**Parameters**:
- `index` (number): The index of the slide to navigate to.

**Example**:
```typescript
myCarousel.goToSlide(2); // Navigates to the third slide
```

---

### Private Methods (for Internal Use)

#### `initCarousel(): void`

Initializes the carousel by applying styles, creating navigation controls, and starting the auto-scroll functionality.

---

#### `createControls(): void`

Creates and appends the previous and next buttons to the carousel container.

---

#### `updateSlides(): void`

Updates the position of each slide relative to the current index.

---

#### `showPreviousSlide(): void`

Navigates to the previous slide in the carousel.

---

#### `showNextSlide(): void`

Navigates to the next slide in the carousel.

---

#### `startAutoScroll(): void`

Starts the automatic scrolling of slides based on the specified interval.

---

## Advanced Usage

### Custom Styles for Slides and Buttons

The buttons and slides are styled using basic CSS in the examples. To customize the appearance, modify the styles in your CSS file.

**Example**:

```css
button {
    border-radius: 50%;
    background-color: rgba(0, 0, 0, 0.5);
    color: white;
    font-size: 20px;
    padding: 10px;
}

.slide {
    background-size: cover;
    background-position: center;
}
```

---

### Jump to a Slide on User Action

You can bind the `goToSlide` method to external events, such as a button click.

**Example**:

```typescript
document.querySelector("#go-to-second-slide").addEventListener("click", () => {
    myCarousel.goToSlide(1);
});
```

---

## Limitations

- This implementation does not include pagination indicators (dots) by default but can be added as an enhancement.
- Gesture controls (e.g., swipe) are not supported out of the box but can be added for touch-enabled devices.

---

## Future Enhancements (Suggestions)

- **Pagination Dots**: Add indicators for the current slide.
- **Swipe Support**: Enable touch gestures for navigation.
- **Dynamic Slides**: Support adding/removing slides dynamically.
- **Lazy Loading**: Load images only when they are about to be displayed.

---

## License

This implementation is provided under the AGPL-3.0 License.

---

## Author

Developed as part of the **Rustafari** ecosystem for lightweight, modular, and reusable components.

--- 

### Feedback and Contributions

If you find issues or have suggestions for improvement, feel free to share them! 😊