# Bucket Guide: Mastering Single Records

Welcome to Bucket – the easiest starting point! Buckets are for one "thing" (like a person or config). We'll go from basic methods to intermediate tricks, with real-life examples. Language is simple: Think of Bucket as a dictionary you can't accidentally scribble in.

**Learning Path**: Basics first (get/put), then checks (has/cut), then advanced (touch/take). Do tasks after each subsection.

## Basics: Creating and Viewing a Bucket
Create with `Flyy.bucket(initialObject, options)`.
- `initialObject`: Starting keys/values, e.g., `{name: 'Sam'}`.
- `options`: `{readOnly: false}` (default).

**Real-Life Example**: User profile in a chat app.
```javascript
const profile = Flyy.bucket({ name: 'Sam', online: true });
console.log(profile.all());  // { name: 'Sam', online: true }
profile.put('lastSeen', 'Now');
console.log(profile.get('name'));  // 'Sam'
```

**Why Better Than Plain Object?** Chainable: `profile.put('avatar', 'img.jpg').all()` – smooth!

**Practice Task 3: Basic Bucket**
1. Create a Bucket for a "movie" with title and year.
2. Add genre, get the title, log all.
3. Chain a put and all in one line.
(Time: 5 mins)

## Checking and Removing: Has, Cut, Erase
- `.has(key)`: True/false if key exists.
- `.cut(key)`: Remove by key.
- `.erase()`: Clear everything.

**Real-Life Example**: Cleaning user data (remove sensitive info).
```javascript
const user = Flyy.bucket({ name: 'Sam', email: 'sam@email.com', password: 'secret' });
console.log(user.has('email'));  // true
user.cut('password');
console.log(user.all());  // { name: 'Sam', email: 'sam@email.com' }
user.erase();
console.log(user.all());  // {}
```

**Intermediate Tip**: `.has(['key1', 'key2'])` checks multiple – returns true only if all exist.

**Practice Task 4: Cleaning Data**
1. Bucket with 3 keys (e.g., car: make, model, color).
2. Check if color exists, remove model, erase all.
3. Log after each step.
(Time: 7 mins)

## Updating Safely: Touch and Take
- `.touch(key, newValue)`: Update existing or add new.
- `.take(key)`: Get value AND remove it.

**Real-Life Example**: Updating inventory in a game.
```javascript
const item = Flyy.bucket({ health: 100, damage: 20 });
item.touch('health', 80);  // Update
const oldDamage = item.take('damage');  // Get and remove: 20
console.log(item.all());  // { health: 80 }
```

**Advanced Note**: Touch for multiples: `touch({key1: val1, key2: val2})`.

**Practice Task 5: Updates**
1. Bucket for "player" with score and lives.
2. Touch to reduce lives, take score, log changes.
3. Try readOnly: true and see the warning!
(Time: 8 mins)

## Read-Only Mode: Safety Net
Set `{readOnly: true}` – puts/cuts warn but don't change.

**Example**:
```javascript
const config = Flyy.bucket({ debug: false }, { readOnly: true });
config.put('log', true);  // Console: "You can't put new items... read only."
```

**Why?** Perfect for app configs that shouldn't change.

**Practice Task 6: Lock It Down**
1. Make readOnly Bucket for settings.
2. Try putting/cutting – see warnings.
3. Compare to non-readOnly.
(Time: 5 mins)

Great job on Bucket! You've covered 100%. Next: [Brigade](Brigade.md) for lists.