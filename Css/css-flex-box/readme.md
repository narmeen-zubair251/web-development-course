# CSS Flexbox - Quick Revision Notes

## What is Flexbox?

Flexbox is a CSS layout system used to arrange items easily in rows or columns.

To use Flexbox:

```css
.container {
    display: flex;
}
```

The parent becomes a **Flex Container** and its children become **Flex Items**.

---

# Main Axis vs Cross Axis

Understanding these axes is very important.

### Default Flex Direction

```css
flex-direction: row;
```

Main Axis → Horizontal (Left to Right)

Cross Axis → Vertical (Top to Bottom)

```txt
Main Axis  →
[Item1] [Item2] [Item3]

      ↓
Cross Axis
```

---

### Column Direction

```css
flex-direction: column;
```

Main Axis → Vertical

Cross Axis → Horizontal

```txt
Item1
Item2
Item3

↓ Main Axis
```

---

# justify-content

Used to align items along the **Main Axis**.

```css
justify-content: center;
```

### Common Values

```css
justify-content: flex-start;
justify-content: center;
justify-content: flex-end;
justify-content: space-between;
justify-content: space-around;
```

### Example

```css
.container {
    display: flex;
    justify-content: center;
}
```

Moves all items to the center of the main axis.

---

# align-items

Used to align items along the **Cross Axis**.

```css
align-items: center;
```

### Common Values

```css
align-items: flex-start;
align-items: center;
align-items: flex-end;
```

### Example

```css
.container {
    display: flex;
    align-items: center;
}
```

Centers items on the cross axis.

---

# Flex Wrap

By default, flex items try to stay on one line.

```css
flex-wrap: wrap;
```

Allows items to move to the next line when there is not enough space.

### Example

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

---

# Align Content

Used only when multiple rows or columns exist.

It aligns the rows themselves inside the container.

```css
align-content: center;
```

---

# Flex Flow

Shorthand for:

```css
flex-direction
flex-wrap
```

Example:

```css
flex-flow: row wrap;
```

Same as:

```css
flex-direction: row;
flex-wrap: wrap;
```

---

# Gap

Used to create spacing between flex items.

```css
gap: 20px;
```

### Example

```css
.container {
    display: flex;
    gap: 20px;
}
```

---

# Order

Changes the visual order of items.

Default value:

```css
order: 0;
```

Example:

```css
.item1 {
    order: 2;
}

.item2 {
    order: 1;
}
```

Result:

```txt
Item2
Item1
```

Even if Item1 comes first in HTML.

---

# Flex Grow

Controls how much an item should grow.

```css
flex-grow: 1;
```

Example:

```css
.item {
    flex-grow: 1;
}
```

The item expands to fill available space.

---

# Flex Shrink

Controls how much an item can shrink when space becomes smaller.

```css
flex-shrink: 1;
```

Prevent shrinking:

```css
flex-shrink: 0;
```

---

# Align Self

Used on a specific flex item.

Overrides the parent's align-items value.

Example:

```css
.item {
    align-self: center;
}
```

Only this item will be centered.

---

# Container Properties vs Item Properties

## Flex Container Properties

Applied on the parent:

```css
display: flex;
flex-direction;
justify-content;
align-items;
flex-wrap;
align-content;
gap;
flex-flow;
```

---

## Flex Item Properties

Applied on individual children:

```css
order;
flex-grow;
flex-shrink;
align-self;
```

---

# Most Important Properties

For 70–90% of layouts, these three properties are enough:

```css
display: flex;
justify-content: center;
align-items: center;
```

These are used constantly in:

- Navbars
- Cards
- Forms
- Buttons
- Landing Pages
- Dashboards

---

# Quick Revision

✅ display:flex → Enables Flexbox

✅ Main Axis → Controlled by flex-direction

✅ justify-content → Aligns on Main Axis

✅ align-items → Aligns on Cross Axis

✅ flex-wrap → Moves items to next line

✅ gap → Adds spacing between items

✅ order → Changes visual order

✅ flex-grow → Makes item expand

✅ flex-shrink → Makes item shrink

✅ align-self → Aligns one specific item

---

# One-Line Definition

**Flexbox is a CSS layout system used to align, distribute, and organize items efficiently in rows or columns.**