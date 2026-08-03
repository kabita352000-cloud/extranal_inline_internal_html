# CSS Types - Inline, Internal, and External CSS

## 📌 Project Overview

This project demonstrates the three different ways to apply CSS in HTML:

- Inline CSS
- Internal CSS
- External CSS

It is a beginner-friendly project created to understand how CSS works and the differences between these three methods.

---

## 📂 Project Structure

```
project-folder/
│── inline.html
│── internal.html
│── external.html
│── style.css
└── README.md
```

---

## 📖 CSS Types

### 1. Inline CSS

- CSS is written inside the HTML element using the `style` attribute.
- It only affects that specific element.

Example:

```html
<h1 style="color: red;">Hello World</h1>
```

---

### 2. Internal CSS

- CSS is written inside the `<style>` tag in the `<head>` section.
- It styles only the current HTML page.

Example:

```html
<style>
h1{
    color: blue;
}
</style>
```

---

### 3. External CSS

- CSS is written in a separate `.css` file.
- The CSS file is connected using the `<link>` tag.
- This is the most commonly used method in real projects.

Example:

```html
<link rel="stylesheet" href="style.css">
```

---

## 🚀 How to Run

1. Download or clone the project.
2. Open the project folder.
3. Open any HTML file (`inline.html`, `internal.html`, or `external.html`) in your browser.
4. Compare how each type of CSS works.

---

## 📚 What I Learned

- How to use Inline CSS.
- How to use Internal CSS.
- How to connect an External CSS file.
- CSS Priority (Inline > Internal > External).
- Basic CSS properties like:
  - `color`
  - `background-color`
  - `font-size`
  - `id` selector
  - Element selector

---

## 🛠 Technologies Used

- HTML5
- CSS3

---

## 🎯 Purpose

This project is created for learning and practicing the three methods of applying CSS in HTML.

---

## 👨‍💻 Author

**Kabita kumari**