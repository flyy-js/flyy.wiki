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