# Getting Started with Flyy.js

Hey there! If you're brand new, this section is your launchpad. We'll set up Flyy.js and try your first "Hello World" example. No rush – take it slow.

## Step 1: Installation (Super Easy, 1 Minute)
Flyy.js doesn't need fancy tools. Just grab it from the web or download.

### Option 1: CDN (Recommended for Quick Tests)
Add this to your HTML file's `<head>` or before `</body>`:
```html
<script src="https://cdn.jsdelivr.net/gh/flyy-js/flyy@latest/dist/flyy.js"></script>
```
Now, open the file in your browser, press F12 for DevTools, and go to the Console tab. Type `Flyy` – if it shows up, you're good!

### Option 2: Local Download
1. Go to [GitHub Repo](https://github.com/flyy-js/flyy).
2. Download `dist/flyy.js`.
3. Include: `<script src="path/to/flyy.js"></script>`.

**Pro Tip**: For projects, use a simple `index.html` with the script tag, then write JS inside `<script>` tags.

## Step 2: Your First Flyy.js Code – Hello World!
Let's create a simple Bucket (like a mini-database for one thing). This is real-life: storing user info.

Copy this into your console or HTML script:
```javascript
// Create a Bucket with initial data
const user = Flyy.bucket({ name: 'Alex', age: 25 });

// Get a value
console.log(user.get('name'));  // Outputs: 'Alex'

// Add a new key-value
user.put('city', 'New York');

// See everything
console.log(user.all());  // { name: 'Alex', age: 25, city: 'New York' }
```

What happened? We made a safe object, added to it, and viewed it – all without bugs!

**Why Useful?** In real apps, like a login form, you store user details without worrying about accidental changes.

## Common Pitfalls for Newbies
- Forgot the script tag? Flyy won't exist – check console for errors.
- Typos? JS is case-sensitive (e.g., `flyy` vs `Flyy`).
- Testing? Use console for quick experiments.

## Practice Task 1: Basic Setup
1. Create an HTML file with the CDN script.
2. In a `<script>` tag, make a Bucket for a "book" with title and pages.
3. Add an author, then log the whole thing.
4. Open in browser – see it in console? Great job! (Time: 5 mins)

Next: [Basic Concepts](Basic-Concepts.md) to learn the big picture.

---

## Basic-Concepts.md

# Basic Concepts: The Flyy.js Building Blocks

Before diving into each tool, let's understand the foundation. Flyy.js has three main "structures" that upgrade plain JS data types. We'll explain each simply, with why they're cool, and a tiny example. This is beginner level – focus on grasping the "what" before "how".

## 1. The Flyy Constructor: Your Smart Helper
Flyy is like a magic wand – it auto-creates the right structure based on what you give it.
- Input object `{}` → Bucket.
- Input array `[]` of primitives → Brigade.
- Input array of objects → Battery.

**Real-Life Example**: You're building a contact list. `new Flyy([{name: 'Bob'}])` instantly makes a Battery – no deciding!

**Simple Code**:
```javascript
const smartBucket = new Flyy({ key: 'value' });  // Auto Bucket
console.log(smartBucket.all());  // { key: 'value' }
```

**Why?** Saves time – just throw data at it!

## 2. Bucket: The Safe Single Record
Like a locked box for key-value pairs (e.g., one user's info). Safer than plain objects – no surprise mutations.

**Real-Life**: Storing app settings (theme: 'dark').
```javascript
const settings = Flyy.bucket({ theme: 'dark' });
settings.put('volume', 80);
console.log(settings.get('theme'));  // 'dark'
```

**Key Idea**: Use `.get()`, `.put()`, `.all()` for basics.

## 3. Brigade: The Smart List
Upgraded array for lists of items (e.g., shopping cart). Chain methods like filter/map without mess.

**Real-Life**: To-do list.
```javascript
const todos = Flyy.brigade(['Buy milk', 'Walk dog']);
todos.put('Call mom');  // Adds to end
console.log(todos.all());  // ['Buy milk', 'Walk dog', 'Call mom']
```

**Key Idea**: `.put()`, `.cut()`, `.filter()` make lists fun.

## 4. Battery: The Dataset Manager
A list of Buckets (e.g., many users). Combines Brigade + Bucket powers, plus auto-computed fields.

**Real-Life**: Product catalog.
```javascript
const products = Flyy.battery([{name: 'Laptop', price: 1000}]);
console.log(products.all()[0].get('name'));  // 'Laptop'
```

**Key Idea**: Great for querying groups, like "filter expensive items".

## Options: Making It Smarter
- **readOnly: true**: Locks it – can't change! (Safety for configs).
- **applyInTakeOnNewEntries: true** (Brigade): Auto-transform new adds.
- **applyDefinitionsOnNewEntries: true** (Battery): Auto-apply rules to new items.

**Example**: Read-only settings.
```javascript
const locked = Flyy.bucket({ apiKey: 'secret' }, { readOnly: true });
locked.put('new', 'val');  // Warns: Can't modify!
```

## Practice Task 2: Concepts in Action
1. Use `new Flyy()` to make a Brigade from `['apple', 'banana']`.
2. Make a Bucket from `{ color: 'red' }`.
3. Try adding to both and log `.all()`.
4. What happens if you input an array of objects? (Hint: Battery!)
(Time: 10 mins) – Builds intuition!

Next: Deep dive into [Bucket](Bucket.md).