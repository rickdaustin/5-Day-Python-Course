# Python On-Ramp — Day 2: Dicts, JSON, and API-Shaped Data

> Goal: be handed any JSON blob and pull out what you need without flinching. Every Anthropic API response is a nested dict — this is the most load-bearing day of the on-ramp.
> Parent: [[Python on-ramp (compressed)]] · [[Study Plan]]
> Previous: [[Python on-ramp - Day 1]]

---

## Why this day matters

When you call the Anthropic API, you get back a Python object that's basically a deeply nested dict. To do anything useful with the response, you have to walk through it:

```python
response.content[0].text
```

That tiny line is "go into the `content` attribute, grab the first item in that list, grab its `text` field." If that line reads naturally to you by end of day, you're done.

---

## 1. Dict access — three patterns

You met dicts on Day 1. Today, get fluent with the three ways to pull a value out.

```python
user = {"name": "Rick", "role": "consultant"}
```

### Pattern A: bracket access — `d["key"]`

```python
user["name"]        # "Rick"
user["email"]       # CRASHES — KeyError: 'email'
```

Use this when you're certain the key exists. If it doesn't, your program crashes with a `KeyError`.

### Pattern B: `.get()` — safe access, returns `None` if missing

```python
user.get("name")    # "Rick"
user.get("email")   # None  (no crash)
```

Use this when the key might not be there. Way nicer than wrapping bracket access in `try/except`.

### Pattern C: `.get()` with a default

```python
user.get("email", "no email")   # "no email"
user.get("role", "guest")       # "consultant"  (key exists, default ignored)
```

Use this when you want a fallback value. Reads naturally: "get email, or 'no email' if it's not there."

**Easy to miss:** `d.get("key")` returning `None` looks like success but means "key wasn't there." If you then try `None["something"]`, you get a `TypeError: 'NoneType' object is not subscriptable`. When chaining accesses, defaults matter.

---

## 2. Nested dicts — the API response shape

API responses are dicts inside dicts inside lists inside dicts. This looks scary until you realize you just walk it one step at a time.

Here's a realistic Anthropic API response, simplified:

```python
response = {
    "id": "msg_abc123",
    "model": "claude-sonnet-4-6",
    "role": "assistant",
    "content": [
        {
            "type": "text",
            "text": "The capital of France is Paris."
        }
    ],
    "stop_reason": "end_turn",
    "usage": {
        "input_tokens": 12,
        "output_tokens": 8
    }
}
```

To get the actual text Claude returned:

```python
response["content"][0]["text"]
```

Let's break that down:

1. `response["content"]` → the list: `[{"type": "text", "text": "..."}]`
2. `response["content"][0]` → the first (and only) item: `{"type": "text", "text": "..."}`
3. `response["content"][0]["text"]` → `"The capital of France is Paris."`

You're not memorizing this. You're learning to **read it left to right** as a path: "from response, take content, take the first item, take text."

Other things you can grab from this same response:

```python
response["stop_reason"]                  # "end_turn"
response["usage"]["input_tokens"]        # 12
response["usage"]["output_tokens"]       # 8
response["model"]                        # "claude-sonnet-4-6"
```

**Easy to miss:** `content` is a **list**, not a dict. Even when there's only one item in it, you still need `[0]` to grab it. This trips everyone up at least once.

---

## 3. Lists of dicts — the "items" shape

Lots of API data is shaped like "a list of objects." For example, a list of messages in a conversation:

```python
messages = [
    {"role": "user", "content": "Hi"},
    {"role": "assistant", "content": "Hello!"},
    {"role": "user", "content": "How are you?"},
]
```

To iterate:

```python
for msg in messages:
    print(f"{msg['role']}: {msg['content']}")
# user: Hi
# assistant: Hello!
# user: How are you?
```

Notice the quotes: outside the f-string uses `"..."`, inside the `{}` uses `'...'`. Mixing them avoids a syntax error.

To get just the user messages:

```python
user_messages = []
for msg in messages:
    if msg["role"] == "user":
        user_messages.append(msg["content"])
# user_messages == ["Hi", "How are you?"]
```

This pattern — "loop, filter, append" — comes up constantly. Internalize it.

---

## 4. JSON: strings ↔ Python objects

JSON is a text format. Python dicts and lists are objects. You convert between them with the `json` module.

```python
import json

# Python object → JSON string
data = {"model": "claude-sonnet-4-6", "tokens": 1024}
text = json.dumps(data)
print(text)
# {"model": "claude-sonnet-4-6", "tokens": 1024}
print(type(text).__name__)
# str

# JSON string → Python object
text = '{"name": "Rick", "role": "consultant"}'
data = json.loads(text)
print(data["name"])
# Rick
```

Two functions to memorize:

| Function | Direction | Mnemonic |
|---|---|---|
| `json.dumps(obj)` | object → string | **d**ump**s** = "dump **s**tring" |
| `json.loads(s)` | string → object | **load s**tring |

**Easy to miss:** there are also `json.dump()` and `json.load()` (no `s`). Those work with **files**, not strings. The `s` versions work with strings. You'll almost always want the `s` versions.

### When does this come up?

- Reading API responses that arrive as JSON strings (the SDK usually parses them for you, but tool-use inputs are JSON strings you parse yourself).
- Writing tool inputs/outputs — tool schemas are JSON.
- Logging — `json.dumps(obj, indent=2)` gives you a pretty-printed string for debugging.

```python
print(json.dumps(response, indent=2))
# {
#   "id": "msg_abc123",
#   "model": "claude-sonnet-4-6",
#   ...
# }
```

That `indent=2` trick will save you many times.

---

## 5. Walking a JSON structure when you don't know its shape

Real talk: sometimes you get a response back and you don't know the shape. Don't read 200 lines of docs. Just print it.

```python
print(json.dumps(response, indent=2))
```

Or, step by step:

```python
print(type(response))           # <class 'dict'>
print(response.keys())          # dict_keys(['id', 'model', 'content', ...])
print(type(response["content"])) # <class 'list'>
print(len(response["content"]))  # 1
print(response["content"][0])    # {'type': 'text', 'text': '...'}
```

This "interrogate the object" workflow is how you learn the shape of anything new. The exam doesn't test it, but it's the most useful real-world skill from this day.

---

## 6. SDK objects vs. dicts (a small gotcha)

When the Anthropic SDK returns a response, it's technically not a plain dict — it's a typed object. But it behaves a lot like one. You access fields with **attribute notation** (a dot), not brackets:

```python
# Plain dict (e.g., a dict you built yourself)
response["content"][0]["text"]

# SDK response object
response.content[0].text
```

Same path, different punctuation. The SDK uses `.` because the response is a typed object; a hand-built dict uses `[" "]`. You'll see both. Both are walking the same shape.

If you ever want to convert the SDK response to a plain dict, use `.model_dump()` (it's a Pydantic object under the hood):

```python
response_dict = response.model_dump()
response_dict["content"][0]["text"]
```

Don't worry about Pydantic — just know `.model_dump()` exists if you ever need a plain dict.

---

## Things easy to miss (consolidated)

1. **`d["key"]` crashes on missing keys.** Use `.get()` when you're not certain.
2. **`response["content"]` is a list — use `[0]` to get the first item.** Even if there's only one.
3. **`json.dumps` ↔ object to string; `json.loads` ↔ string to object.** The `s` means "string."
4. **`json.dumps(obj, indent=2)` is your friend** when you don't know the shape of something.
5. **SDK uses `.` (attribute); plain dicts use `[" "]` (bracket).** Same path, different punctuation.
6. **Mixing quote types inside f-strings** — outside `"..."`, inside `'...'`. Or vice versa.

---

## Quick self-check

You're done with Day 2 if you can answer these without running code:

1. Given `r = {"items": [{"id": 1}, {"id": 2}]}`, how do you get the id of the second item?
2. What's the difference between `d["x"]` and `d.get("x")`?
3. Which `json` function turns a Python dict into a string?
4. If `response.content[0].text` works on an SDK object, what's the equivalent on a plain dict?

(Answers: `r["items"][1]["id"]` · the first crashes if `x` is missing, the second returns `None` · `json.dumps()` · `response["content"][0]["text"]`)

---

## What to do next

If those four answers came easily, you're ready for Day 3 — actually calling the API. If any of them felt shaky, re-read the relevant section above.

Ask me to "drill me on Day 2" if you want a set of 10 read-and-predict snippets like Day 1's, focused on dicts and JSON. Otherwise, move on to [[Python on-ramp - Day 3]].
