# Python On-Ramp — Day 1: Python Literacy

> Read first, write second. The goal today is to look at a Python snippet and know what it does — not to write it from scratch.
> Parent: [[Python on-ramp (compressed)]] · [[Study Plan]]

---

## How to read Python (the rules of the road)

Before any specific feature, three rules that make Python look weird if you've used other languages:

1. **Whitespace matters.** Python uses indentation (4 spaces, by convention) to group code, where other languages use `{ }` or `begin/end`. The indented lines under an `if`, `for`, or `def` are "inside" that block. Mess up the indentation and the program changes meaning.
2. **No semicolons.** One statement per line. End of line = end of statement.
3. **Case-sensitive.** `name`, `Name`, and `NAME` are three different variables. `True` and `False` are capitalized; `true` won't work.

That's it. Once you internalize indentation = grouping, Python reads almost like pseudocode.

---

## 1. Variables and basic types

You don't declare types — you just assign. Python figures out the type from the value.

```python
name = "Rick"        # str  (text, in quotes)
age = 42             # int  (whole number)
rate = 0.85          # float (decimal number)
is_admin = True      # bool (True or False, capitalized)
nothing = None       # None (Python's "nothing"/"null")
```

The five types above are the ones you'll see most. Quick notes:

- `str` can use single `'...'` or double `"..."` quotes — pick one and stay consistent.
- `True` / `False` are the only Python booleans. (Not `true` / `false` — that's other languages.)
- `None` is Python's null. It shows up a lot when something is missing or hasn't been set yet.

**Easy to miss:** `=` is assignment. `==` is comparison. `x = 5` sets x to 5; `x == 5` asks whether x equals 5 (returns `True` or `False`).

---

## 2. Lists, dicts, tuples — pick the right container

These are the three containers you'll see constantly. Each has a job.

### Lists `[]` — ordered, mutable, indexed by number

```python
fruits = ["apple", "banana", "cherry"]
fruits[0]           # "apple"  (zero-indexed!)
fruits[-1]          # "cherry" (negative = from the end)
len(fruits)         # 3
fruits.append("date")   # adds to the end
```

Use a list when **order matters** and you want to access items by position.

### Dicts `{}` — key/value pairs, lookup by key

```python
user = {"name": "Rick", "role": "consultant", "city": "NYC"}
user["name"]        # "Rick"
user["role"]        # "consultant"
user.get("email")   # None  (key doesn't exist; .get returns None instead of crashing)
user.get("email", "n/a")  # "n/a"  (with a default)
```

Use a dict when you have **named fields**. Almost every API response you'll touch is a dict (or a list of dicts).

**Easy to miss:** `user["email"]` crashes if the key doesn't exist (`KeyError`). `user.get("email")` returns `None` instead. Use `.get()` when you're not sure the key is there.

### Tuples `()` — like lists but immutable

```python
point = (10, 20)
point[0]            # 10
# point[0] = 5     # ERROR — tuples can't be changed
```

Tuples come up less often than lists and dicts. You'll mostly see them when a function returns "multiple values" — they're really one tuple under the hood:

```python
def get_coords():
    return 10, 20      # returns a tuple

x, y = get_coords()    # unpacks into two variables
```

---

## 3. Indexing and iteration

### Indexing a list

```python
items = ["a", "b", "c", "d"]
items[0]    # "a"
items[2]    # "c"
items[-1]   # "d"  (last item)
items[1:3]  # ["b", "c"]  (slice: from index 1 up to but not including 3)
```

### Iterating with `for`

```python
for fruit in fruits:
    print(fruit)
```

Reads exactly like English: "for each fruit in fruits, print it."

When you need the index too, use `enumerate`:

```python
for i, fruit in enumerate(fruits):
    print(i, fruit)
# 0 apple
# 1 banana
# 2 cherry
```

### Iterating over a dict

```python
for key, value in user.items():
    print(f"{key}: {value}")
# name: Rick
# role: consultant
# city: NYC
```

`.items()` gives you both the key and the value on each loop pass.

**Easy to miss:** if you just write `for x in some_dict:`, `x` will be the key, not the value. That's a common surprise.

---

## 4. Functions

```python
def greet(name):
    return f"Hello, {name}!"

greet("Rick")       # "Hello, Rick!"
```

`def` defines a function. `return` sends a value back. If there's no `return`, the function returns `None`.

### Default values

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

greet("Rick")                       # "Hello, Rick!"
greet("Rick", greeting="Howdy")     # "Howdy, Rick!"
```

`greeting="Hello"` makes that argument optional with a default.

### Positional vs. keyword arguments

You can pass arguments two ways:

```python
greet("Rick", "Howdy")              # positional — order matters
greet("Rick", greeting="Howdy")     # keyword — order doesn't matter
```

The Anthropic SDK uses **keyword arguments heavily** — you'll see calls like `client.messages.create(model=..., max_tokens=..., messages=...)`. The `model=`, `max_tokens=`, `messages=` are keyword arguments. The order doesn't matter; the names do.

---

## 5. Control flow

### `if / elif / else`

```python
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"
```

`elif` = "else if." Conditions are checked top to bottom; the first one that's `True` runs and the rest are skipped.

### `for` loop (covered above)

### `while` loop

```python
count = 0
while count < 5:
    print(count)
    count += 1
```

Keeps running as long as the condition is `True`. `count += 1` is shorthand for `count = count + 1`.

**Easy to miss:** if you forget to update the variable inside the loop (`count += 1`), you get an infinite loop. `while` is less common than `for` in everyday Python.

---

## 6. Imports

```python
import json                  # whole module
json.dumps({"a": 1})

from datetime import datetime  # one thing from a module
now = datetime.now()
```

You'll see both forms. `import x` brings in the whole module and you use `x.thing`. `from x import y` brings in just `y` and you can use it directly.

The Anthropic SDK uses the second form:

```python
from anthropic import Anthropic
client = Anthropic()
```

---

## 7. f-strings (formatted strings)

```python
name = "Rick"
age = 42
print(f"{name} is {age} years old")
# Rick is 42 years old
```

Put `f` in front of a string, and anything inside `{}` gets evaluated as Python. Way cleaner than concatenating with `+`.

You can put expressions inside, not just variables:

```python
print(f"Next year you'll be {age + 1}")
# Next year you'll be 43
```

---

## Things easy to miss (consolidated)

These are the small Python gotchas that snag people. Worth re-reading before you do the drill.

1. **Indentation is meaningful.** 4 spaces, consistent. Mixing tabs and spaces will break things.
2. **`=` vs `==`.** Assignment vs. comparison.
3. **Zero-indexed.** `list[0]` is the first item.
4. **`True` / `False` / `None` are capitalized.**
5. **`d["key"]` crashes on missing keys; `d.get("key")` returns `None`.** Use `.get()` when you're unsure.
6. **Iterating a dict gives you keys by default.** Use `.items()` for key + value.
7. **f-strings need the `f` prefix.** Without it, `"hello {name}"` is just the literal text.
8. **Keyword arguments (`name=value`) are how the Anthropic SDK takes parameters.** Get comfortable reading them.

---

## What to do next

Once you've worked through this — read it once, maybe a second time for the gotchas — come back and tell me you're ready. We'll do the 10-snippet drill. The whole point of the drill is to confirm you can read Python cold, which is the actual Day 1 goal.

No need to write any Python yet. That starts Day 3 when we call the API.

After the drill, move to [[Python on-ramp - Day 2]] — dicts, JSON, and walking API-shaped data.
