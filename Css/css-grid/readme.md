# CSS Grid - Quick Revision Notes

## What is CSS Grid?

CSS Grid is a layout system used to arrange items in rows and columns.

It is perfect for:

- Page layouts
- Dashboards
- Galleries
- Cards Layouts
- Complex Responsive Designs

To enable Grid:

```css
.container {
    display: grid;
}
```

The parent becomes a Grid Container and its children become Grid Items.

---

# Grid Terminology

## Grid Lines

The horizontal and vertical lines that create the grid.

```txt
|   |   |   |
|---|---|---|
|   |   |   |
```

---

## Grid Cell

A single box inside the grid.

```txt
+-----+
| Cell|
+-----+
```

---

## Grid Track

The space between two grid lines.

Think of it as a row or column.

---

## Grid Area

Multiple cells combined into one larger area.

Example:

```txt
+---------+
| Header  |
+---------+
| Content |
+---------+
```

---

# grid-template-columns

Defines how many columns the grid should have.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}
```

Result:

```txt
| Box1 | Box2 | Box3 |
```

Three columns.

---

# grid-template-rows

Defines row heights.

```css
.container {
    grid-template-rows: 100px 100px;
}
```

Creates two rows.

---

# The fr Unit

fr = Fraction

Used to divide available space.

Example:

```css
grid-template-columns: 1fr 1fr 1fr;
```

Result:

```txt
| 33% | 33% | 33% |
```

---

Example:

```css
grid-template-columns: 1fr 2fr 1fr;
```

Result:

```txt
|25%|50%|25%|
```

Middle column gets more space.

---

# Gap

Adds spacing between grid items.

```css
gap: 20px;
```

Example:

```css
.container {
    display: grid;
    gap: 20px;
}
```

---

# repeat()

Used to avoid writing the same value multiple times.

Instead of:

```css
grid-template-columns: 1fr 1fr 1fr 1fr;
```

Use:

```css
grid-template-columns: repeat(4, 1fr);
```

Much cleaner.

---

# minmax()

Sets minimum and maximum size.

Example:

```css
grid-template-columns: minmax(100px, 1fr);
```

Meaning:

- Minimum width = 100px
- Maximum width = flexible (1fr)

Useful for responsive layouts.

---

# Grid Item Placement

## grid-column

Controls column position.

```css
.item {
    grid-column: 1 / 3;
}
```

Meaning:

Start at column line 1

End at column line 3

Item spans 2 columns.

---

## grid-row

Controls row position.

```css
.item {
    grid-row: 1 / 3;
}
```

Item spans 2 rows.

---

# Grid Template Areas

Used to create layouts visually.

Example:

```css
.container {
    grid-template-areas:
        "nav nav"
        "sidebar content"
        "footer footer";
}
```

Assign areas:

```css
.nav {
    grid-area: nav;
}

.sidebar {
    grid-area: sidebar;
}

.content {
    grid-area: content;
}

.footer {
    grid-area: footer;
}
```

Visual Layout:

```txt
+----------------+
|      NAV       |
+--------+-------+
|SIDEBAR |CONTENT|
+--------+-------+
|   FOOTER       |
+----------------+
```

---

# Alignment Properties

## justify-items

Aligns items horizontally inside their cells.

```css
justify-items: center;
```

---

## align-items

Aligns items vertically inside their cells.

```css
align-items: center;
```

---

## justify-content

Aligns the entire grid horizontally.

```css
justify-content: center;
```

---

## align-content

Aligns the entire grid vertically.

```css
align-content: center;
```

---

# Most Useful Grid Layout

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

Creates:

```txt
| Card | Card | Card |
| Card | Card | Card |
```

Very common for card layouts.

---

# Grid vs Flexbox

## Flexbox

Best for:

- Navbar
- Buttons
- Single row
- Single column

Think:

```txt
1 Direction
```

---

## Grid

Best for:

- Full page layouts
- Galleries
- Dashboards
- Multiple rows and columns

Think:

```txt
Rows + Columns Together
```

---

# Quick Revision

✅ display:grid → Enable Grid

✅ grid-template-columns → Create columns

✅ grid-template-rows → Create rows

✅ fr → Fraction of available space

✅ gap → Space between items

✅ repeat() → Repeat values

✅ minmax() → Min + Max size

✅ grid-column → Column placement

✅ grid-row → Row placement

✅ justify-items → Horizontal alignment inside cell

✅ align-items → Vertical alignment inside cell

✅ grid-template-areas → Visual page layouts

---

# One-Line Definition

CSS Grid is a two-dimensional layout system used to arrange items in rows and columns efficiently.