# CSS Media Queries - Quick Revision Notes

## What are Media Queries?

Media Queries are used to make websites **responsive**.

They allow your website to change its layout and styles based on:

- Screen size
- Device type
- Screen orientation (Portrait/Landscape)

Without media queries, a website may look good on a laptop but break on mobile devices.

---

# Basic Syntax

```css
@media (max-width: 768px) {
    body {
        background-color: lightblue;
    }
}
```

### Meaning:
If the screen width is **768px or less**, apply the styles inside the media query.

---

# Common Media Types

| Media Type | Description |
|------------|-------------|
| all | All devices (default) |
| screen | Computers, laptops, mobiles, tablets |
| print | Used when printing a webpage |
| speech | Screen readers and speech devices |

Example:

```css
@media screen {
    body {
        color: black;
    }
}
```

---

# Breakpoints

Breakpoints are screen widths where the layout changes.

Example:

```css
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
}
```

### Meaning:
When the screen becomes smaller than 768px, items move from row layout to column layout.

---

# max-width

Applies styles when screen width is **less than or equal to** a specific value.

```css
@media (max-width: 600px) {
    body {
        background: yellow;
    }
}
```

### Meaning:
Apply styles on smaller screens.

---

# min-width

Applies styles when screen width is **greater than or equal to** a specific value.

```css
@media (min-width: 768px) {
    body {
        background: lightgreen;
    }
}
```

### Meaning:
Apply styles on larger screens.

---

# Responsive Design Strategy

A common approach:

### Mobile

```css
@media (max-width: 600px)
```

### Tablet

```css
@media (min-width: 601px) and (max-width: 992px)
```

### Desktop

```css
@media (min-width: 993px)
```

---

# Orientation Media Query

Used to detect screen orientation.

## Portrait Mode

```css
@media (orientation: portrait) {
    body {
        background: pink;
    }
}
```

### Meaning:
Apply styles when height is greater than width.

---

## Landscape Mode

```css
@media (orientation: landscape) {
    body {
        background: lightblue;
    }
}
```

### Meaning:
Apply styles when width is greater than height.

---

# Real Example

Desktop Layout:

```css
.container {
    display: flex;
}
```

Mobile Layout:

```css
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
}
```

### Result:

Desktop:
```
Item 1 | Item 2 | Item 3
```

Mobile:
```
Item 1
Item 2
Item 3
```

---

# Frameworks

Frameworks like:

- Bootstrap
- Tailwind CSS

already use media queries internally, but understanding them is still important.

---

# Quick Revision

✅ Media Queries make websites responsive.

✅ `max-width` → Apply styles on smaller screens.

✅ `min-width` → Apply styles on larger screens.

✅ Breakpoints define where layout changes.

✅ `orientation: portrait` → Vertical screen.

✅ `orientation: landscape` → Horizontal screen.

✅ Common use case: Change Flexbox row to column on mobile.

---

# One-Line Definition

**Media Queries allow CSS to apply different styles based on screen size, device type, and screen orientation, making websites responsive.**