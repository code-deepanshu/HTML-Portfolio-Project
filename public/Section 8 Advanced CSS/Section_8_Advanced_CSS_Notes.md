# Section 8 – Advanced CSS

## Topics covered

1. CSS Display Property
2. CSS Float and Clear
3. Responsive Website Design
4. CSS Media Queries

---

# 1. CSS Display Property

The `display` property specifies how an HTML element is displayed and how it participates in the layout of a webpage.

## 1.1 Block Elements

A block-level element:

- Starts on a new line.
- Occupies the available width of its parent by default.
- Allows `width` and `height` to be set.
- Pushes the next element onto a new line.

Examples: `div`, `p`, `h1`, `section`.

```css
.box {
    display: block;
    width: 200px;
    height: 200px;
}
```

Use `display: block` when elements should appear vertically, one below another.

## 1.2 Inline Elements

An inline element:

- Does not start on a new line.
- Takes only the space required by its content.
- Normally does not accept `width` and `height` in the way block elements do.
- Flows alongside surrounding text and inline content.

Examples: `span`, `a`, `strong`.

```css
span {
    display: inline;
}
```

Use `display: inline` when content should remain within the same line.

## 1.3 Inline-block Elements

An inline-block element:

- Does not start on a new line.
- Can sit next to other inline or inline-block elements.
- Allows `width` and `height` to be set.

```css
.box {
    display: inline-block;
    width: 200px;
    height: 200px;
}
```

Use `inline-block` when you want elements horizontally alongside one another while retaining control over their dimensions.

## 1.4 Comparing the three display values

| Property | Starts on new line? | Width and height |
|---|---|---|
| `block` | Yes | Can be set |
| `inline` | No | Do not work like block dimensions |
| `inline-block` | No | Can be set |

## 1.5 Course exercise: Arrange three squares

The course exercise uses three paragraph elements with red, green and blue backgrounds. Each has a width and height of 200px.

To arrange the squares horizontally:

```css
.red,
.green,
.blue {
    display: inline-block;
    width: 200px;
    height: 200px;
}
```

To arrange them vertically:

```css
.red,
.green,
.blue {
    display: block;
    width: 200px;
    height: 200px;
}
```

**Key point:** The exercise changes only the `display` property. The starter HTML already uses `display: block`, so its elements are vertically stacked.

---

# 2. CSS Float and Clear

The `float` property positions an element to the left or right of its containing element. Text and inline content can then flow around it.

It is commonly demonstrated by placing an image beside a paragraph so that the text wraps around the image.

## 2.1 Float left

```css
img {
    float: left;
}
```

The image moves to the left, and following text can flow around its right side.

## 2.2 Float right

```css
img {
    float: right;
}
```

The image moves to the right, and following text can flow around its left side.

## 2.3 Common float values

| Value | Behaviour |
|---|---|
| `left` | Floats the element to the left |
| `right` | Floats the element to the right |
| `none` | Default; element does not float |

## 2.4 Using float for a two-column layout

The course exercise has two content sections: CatCSS and DogCSS.

```css
div {
    display: inline-block;
    width: 40%;
}

.cat {
    float: left;
}

.dog {
    float: right;
}
```

The cat section is positioned on the left, while the dog section is positioned on the right.

## 2.5 Making text wrap around images

```css
img {
    float: left;
}
```

The image moves to the left side of its content area. The paragraph can occupy the remaining space and wrap around the image.

The course solution applies this to the images inside the CatCSS and DogCSS sections.

## 2.6 The clear property

The `clear` property controls whether an element is allowed to sit beside floated elements.

It is useful when a footer must appear below floated columns instead of trying to occupy the space beside them.

```css
footer {
    clear: both;
}
```

Common values:

| Value | Behaviour |
|---|---|
| `left` | Prevents the element from sitting beside left-floated elements |
| `right` | Prevents the element from sitting beside right-floated elements |
| `both` | Prevents the element from sitting beside either left- or right-floated elements |
| `none` | Default behaviour |

## 2.7 Complete course example

```css
.cat {
    float: left;
    width: 40%;
}

.dog {
    float: right;
    width: 40%;
}

img {
    float: left;
}

footer {
    clear: both;
    text-align: center;
}
```

**Key points:**

- `float` positions an element to the left or right.
- Text can wrap around a floated image.
- `clear: both` makes the footer start below both left- and right-floated content.
- The course exercise uses float for the two content sections and their images.

---

# 3. Responsive Website Design

Responsive web design is an approach to building websites that adapt their layout and presentation to different screen sizes and devices.

A responsive website should remain usable on mobile phones, tablets, laptops and desktop screens.

The course introduces four methods:

1. Media Queries
2. CSS Grid
3. CSS Flexbox
4. Bootstrap Framework

## 3.1 Media Queries

Media queries apply CSS rules when specified device or viewport conditions are met.

They are useful when a layout needs different styling at different screen widths.

Example:

```css
div {
    width: 500px;
    height: 500px;
}

@media (max-width: 600px) {
    div {
        width: 200px;
        height: 200px;
    }
}
```

Behaviour:

- When the viewport is wider than 600px, the div uses 500px width and height.
- When the viewport is 600px wide or narrower, the media query applies and the div becomes 200px by 200px.

The `max-width` condition includes the specified width.

## 3.2 CSS Flexbox

Flexbox is a one-dimensional layout system. It is designed to arrange items along a row or a column.

To create a flex container:

```css
.flex-container {
    display: flex;
}
```

The direct children of the flex container become flex items.

### The flex property

The `flex` property controls how a flex item grows or shrinks relative to the available space.

Course example:

```css
.flex-container {
    display: flex;
}

.card {
    flex: 1;
}

.first {
    flex: 1;
}

.second {
    flex: 0.5;
}
```

In this example:

- Items with `flex: 1` receive the same relative share of available flexible space.
- The item with `flex: 0.5` receives half the flexible share of an item with `flex: 1`, assuming the same other sizing conditions.

The course example uses four cards: Home, Contact Us, Sign in and About us.

**Remember:** Flexbox is generally suited to arranging items in one direction at a time.

## 3.3 CSS Grid

CSS Grid is a two-dimensional layout system. It allows control over both rows and columns.

To create a grid container:

```css
.grid-container {
    display: grid;
}
```

### Defining columns

```css
grid-template-columns: 1fr 1fr;
```

This creates two equal-width columns.

`fr` means a fraction of the available space in the grid container.

For example:

```css
grid-template-columns: 1fr 1fr 1fr;
```

This creates three equal-width columns.

### Defining rows

```css
grid-template-rows: 100px 100px 100px;
```

This creates three rows, each 100px high.

### Adding gaps

```css
gap: 30px;
```

This adds spacing between grid rows and columns.

### Spanning columns

```css
.first {
    grid-column: span 2;
}
```

This makes the selected grid item span across two columns.

### Complete course example

```css
.grid-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 100px 100px 100px;
    gap: 30px;
}

.first {
    grid-column: span 2;
}
```

**Remember:** Grid is suited to layouts where both rows and columns need to be controlled.

## 3.4 Bootstrap Framework

Bootstrap is a front-end CSS framework that provides ready-made styling and layout classes.

It includes a responsive grid system, components and utility classes.

The course example imports Bootstrap 5.0.2 using a CDN stylesheet:

```html
<link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css"
    rel="stylesheet">
```

### Bootstrap container and row

```html
<div class="container">
    <div class="row">
        <div class="card col-6">Card 1</div>
        <div class="card col-2">Card 2</div>
        <div class="card col-4">Card 3</div>
    </div>
</div>
```

Explanation:

- `container` provides a responsive container for page content.
- `row` creates a row for grid columns.
- `col-6` takes 6 of the 12 grid columns.
- `col-2` takes 2 of the 12 grid columns.
- `col-4` takes 4 of the 12 grid columns.

The column values add up to 12:

`6 + 2 + 4 = 12`

**Remember:** Bootstrap provides predefined classes, so you can build common layouts without writing all the layout CSS yourself.

---

# 4. CSS Media Queries

Media queries let you apply CSS conditionally based on characteristics such as viewport width.

They are especially useful for adapting a website to mobile, tablet, laptop and desktop screens.

## 4.1 Basic syntax

```css
@media (condition) {
    selector {
        property: value;
    }
}
```

Example:

```css
@media (max-width: 600px) {
    body {
        background-color: lightgreen;
    }
}
```

The CSS inside the media query applies when the viewport width is 600px or less.

## 4.2 max-width

`max-width` sets the maximum viewport width for which the media query matches.

```css
@media (max-width: 600px) {
    body {
        background-color: lightgreen;
    }
}
```

Meaning: Apply these styles when the viewport is 600px wide or narrower.

## 4.3 min-width

`min-width` sets the minimum viewport width for which the media query matches.

```css
@media (min-width: 600px) {
    body {
        background-color: lightblue;
    }
}
```

Meaning: Apply these styles when the viewport is 600px wide or wider.

## 4.4 Combining min-width and max-width

Use `and` to define a range.

```css
@media (min-width: 319px) and (max-width: 480px) {
    body {
        background-color: lightsalmon;
    }
}
```

This rule applies when the viewport width is between 319px and 480px, including both limits.

## 4.5 Course breakpoint exercise

The course exercise uses these viewport ranges and background colours:

| Device category | Width range | Background colour |
|---|---:|---|
| Mobile devices | 319px–480px | `lightsalmon` |
| iPads and tablets | 481px–1200px | `powderblue` |
| Laptops | 1201px–1600px | `limegreen` |
| Desktops | 1601px and above | `seagreen` |

### Complete solution

```css
body {
    background-color: aquamarine;
}

@media (min-width: 319px) and (max-width: 480px) {
    body {
        background-color: lightsalmon;
    }
}

@media (min-width: 481px) and (max-width: 1200px) {
    body {
        background-color: powderblue;
    }
}

@media (min-width: 1201px) and (max-width: 1600px) {
    body {
        background-color: limegreen;
    }
}

@media (min-width: 1601px) {
    body {
        background-color: seagreen;
    }
}
```

The base `body` rule supplies the background colour when none of the listed media-query ranges match.

## 4.6 Viewport meta tag

The course HTML examples use this meta tag:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Purpose:

- `width=device-width` makes the layout viewport match the device's screen width.
- `initial-scale=1.0` sets the initial zoom level to 100%.

This is important for responsive layouts to behave as intended on mobile devices.

---

# 5. Important Differences – Quick Revision

## Display vs Float

| Display | Float |
|---|---|
| Controls how an element participates in layout | Moves an element to the left or right |
| Examples: `block`, `inline`, `inline-block` | Examples: `left`, `right`, `none` |
| Can control whether elements begin on a new line | Allows surrounding text to wrap around a floated element |

## Flexbox vs Grid

| Flexbox | Grid |
|---|---|
| One-dimensional layout | Two-dimensional layout |
| Works along a row or column | Controls rows and columns |
| Uses `display: flex` | Uses `display: grid` |
| Useful for arranging items in one direction | Useful for structured row-and-column layouts |

## min-width vs max-width

| Condition | Meaning |
|---|---|
| `min-width: 600px` | Viewport is at least 600px wide |
| `max-width: 600px` | Viewport is at most 600px wide |

## Float vs Clear

| Property | Purpose |
|---|---|
| `float` | Positions an element to the left or right |
| `clear` | Prevents an element from sitting beside floats on the specified side |

---

# 6. Practical Revision Questions

Try answering these without looking at the notes.

1. What does the CSS `display` property control?
2. What is the difference between `block`, `inline` and `inline-block`?
3. Which display value would you use to place three 200px squares horizontally while retaining their dimensions?
4. What does `float: left` do?
5. How can text be made to wrap around an image?
6. Why is `clear: both` used on a footer?
7. What is responsive web design?
8. What are the four responsive design methods introduced in this section?
9. What does `display: flex` do to an element's direct children?
10. What is the difference between Flexbox and Grid?
11. What does `1fr` represent in CSS Grid?
12. What does `grid-column: span 2` do?
13. In Bootstrap's 12-column grid, what portion of a row does `col-6` occupy?
14. What is the purpose of a media query?
15. What is the difference between `min-width` and `max-width`?
16. What does the viewport meta tag do?

---

# 7. Final Summary

- `display: block` places elements on separate lines.
- `display: inline` keeps elements within the inline text flow.
- `display: inline-block` allows elements to sit horizontally while retaining width and height.
- `float` positions content to the left or right and allows text to wrap around it.
- `clear: both` moves an element below both left- and right-floated elements.
- Responsive design adapts a website to different screen sizes.
- Media queries apply CSS based on conditions such as viewport width.
- Flexbox is a one-dimensional layout system.
- Grid is a two-dimensional layout system.
- Bootstrap provides predefined classes and a 12-column grid system.
- `min-width` defines a lower viewport-width limit; `max-width` defines an upper limit.
- The viewport meta tag helps mobile browsers use the device's actual screen width.

**End of Section 8 – Advanced CSS**
