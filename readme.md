img<img src="image/dom.png" height="100%" width="100%" title="Self Learing image"/>
# 📝 Notes App (JavaScript DOM Project)

A simple Notes App built using **Vanilla JavaScript**, where users can:

* ➕ Add notes
* 🎨 Get random note styles
* ❌ Delete notes (double-click)
* 🔢 See total notes count

---

## 🚀 Features

* Dynamic note creation using JavaScript
* Random styling for each note
* Double-click to delete notes with confirmation
* Live note counter update

---

## 📂 Project Structure

```
project/
│── index.html
│── style.css
│── script.js
```

---

## 📌 JavaScript Concepts Used

### 1. DOM Selection

```js
const btnAddNote = document.querySelector(".add-note");
const notesContainer = document.querySelector(".notes-container");
const notesCountLabel = document.querySelector(".note-count");
```

✔ Used to select HTML elements
✔ `querySelector()` selects the first matching element

---

### 2. Creating Elements Dynamically

```js
const note = document.createElement("div");
const title = document.createElement("input");
const body = document.createElement("textarea");
```

✔ `createElement()` creates new HTML elements
✔ Used for dynamic UI generation

---

### 3. Adding Classes

```js
note.classList.add("note", getRandomNoteStyle());
```

✔ `classList.add()` adds CSS classes
✔ Allows styling elements dynamically

---

### 4. Setting Attributes

```js
title.setAttribute("type", "text");
title.setAttribute("placeholder", "Enter Note Title...");
```

✔ `setAttribute()` assigns HTML attributes
✔ Useful for input fields and accessibility

---

### 5. Appending Elements

```js
note.appendChild(title);
note.appendChild(body);
```

✔ `appendChild()` inserts elements inside another element

---

### 6. Functions

#### Create Note Function

```js
function createNoteElement() { ... }
```

✔ Encapsulates note creation logic
✔ Returns a complete note element

---

### 7. Random Value Generation

```js
const randomStyle = styles[Math.floor(Math.random() * styles.length)];
```

✔ `Math.random()` → generates random number
✔ `Math.floor()` → rounds down
✔ Used to pick random styles

---

### 8. Template Literals

```js
return `note-style-${randomStyle}`;
```

✔ Backticks `` ` ` `` allow embedding variables
✔ `${}` is used for dynamic values

---

### 9. Event Listeners

```js
btnAddNote.addEventListener("click", () => { ... });
```

✔ Listens for user interactions
✔ Executes function when event occurs

---

### 10. Arrow Functions

```js
() => { ... }
```

✔ Shorter syntax for functions
✔ Common in modern JavaScript

---

### 11. Accessing Child Elements

```js
notesContainer.children.length
```

✔ Counts number of notes
✔ `.children` returns child elements

---

### 12. Updating Text Content

```js
notesCountLabel.textContent = `${notesCount} notes`;
```

✔ Updates UI dynamically

---

### 13. Conditional (Ternary Operator)

```js
notesCount != 1 ? "s" : ""
```

✔ Short if-else
✔ Used for plural text

---

### 14. Double Click Event

```js
note.addEventListener("dblclick", () => { ... });
```

✔ Detects double-click
✔ Used for deleting notes

---

### 15. Confirm Dialog

```js
const removeNote = confirm("Are you sure?");
```

✔ Shows browser confirmation popup
✔ Returns `true` or `false`

---

### 16. Removing Elements

```js
note.remove();
```

✔ Deletes element from DOM

---

## ⚠️ Bug Fix

Incorrect placeholders in original code:

```js
title.setAttribute("placeholder", "Enter Note Body ...");
body.setAttribute("placeholder", "Enter Note Tite ...");
```

✅ Fixed:

```js
title.setAttribute("placeholder", "Enter Note Title...");
body.setAttribute("placeholder", "Enter Note Body...");
```

---

## 🧠 Learning Summary

This project helps you understand:

* DOM Manipulation
* Event Handling
* Dynamic UI creation
* JavaScript functions & logic
* User interaction handling

---

## 📸 Demo Idea

You can add a screenshot or GIF here for GitHub preview.

---

## 📦 How to Use

1. Clone the repository

```
git clone https://github.com/your-username/notes-app.git
```

2. Open `index.html` in your browser

---

## ⭐ Future Improvements

* Save notes using LocalStorage
* Add edit functionality
* Add colors picker
* Drag & drop notes

---

## 👨‍💻 Author

Mushahedur 

### Link : 

```
https://mushahadur.github.io/JavaScript-DOM

```


