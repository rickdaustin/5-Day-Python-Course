# Python On-Ramp — Day 4: Tool Use and the Loop

> Goal: understand the tool-use conversation pattern from the inside. This is the heart of every "agentic" pattern in the Architect cert, and most cert questions about agents will trace back to this loop.
> Parent: [[Python on-ramp (compressed)]] · [[Study Plan]]
> Previous: [[Python on-ramp - Day 3]]

---

## Why this day matters

By itself, a language model just generates text. To do anything in the world — check a database, send an email, browse a file — it needs to call functions. That's "tool use."

Tool use is a **conversation pattern**, not a magic capability. Claude doesn't run your code. **You** run your code, and you and Claude pass messages back and forth until the task is done. Once you see the loop clearly, every agent framework on the market is just a wrapper around this same pattern.

---

## 1. The mental model in one paragraph

You give Claude a description of some tools. Claude reads the user's request and decides "I need to use a tool to answer this." Instead of replying with text, Claude replies with a structured **tool_use** message: "call `get_weather` with `{location: 'Paris'}`." Your code receives that, actually runs `get_weather("Paris")`, and sends the result back to Claude in a **tool_result** message. Claude reads the result and either uses another tool or replies to the user with text.

That whole back-and-forth is **the loop**.

---

## 2. Defining a tool

A tool definition is a dict with three keys:

```python
{
    "name": "get_weather",
    "description": "Get the current weather in a given location.",
    "input_schema": {
        "type": "object",
        "properties": {
            "location": {
                "type": "string",
                "description": "The city and state, e.g., San Francisco, CA"
            }
        },
        "required": ["location"]
    }
}
```

Three fields:

| Field | What it does |
|---|---|
| `name` | The tool's identifier. Claude will refer to it by this name. |
| `description` | What the tool does, in natural language. **This is the most important field** — Claude reads it to decide when to use the tool. |
| `input_schema` | A JSON Schema describing the tool's parameters. |

### The description does the real work

Two tools could have identical schemas but different descriptions, and Claude would pick between them based on the descriptions. Treat the description like a mini-prompt: be specific about what the tool does, when to use it, and (if relevant) when not to.

**Easy to miss:** vague descriptions cause Claude to misroute calls. "Get data" tells Claude nothing. "Look up a user's billing history by user ID. Use this when the user asks about charges, invoices, or payments — not for support tickets." is much better.

### The input_schema is JSON Schema

JSON Schema is a standard way of describing the shape of JSON data. For tool use you only need a small subset:

```python
"input_schema": {
    "type": "object",      # the input is a dict
    "properties": {         # what fields the dict has
        "location": {
            "type": "string",
            "description": "..."
        },
        "unit": {
            "type": "string",
            "enum": ["celsius", "fahrenheit"]   # only these two values allowed
        }
    },
    "required": ["location"]   # which fields are mandatory
}
```

Field types you'll see: `"string"`, `"integer"`, `"number"`, `"boolean"`, `"array"`, `"object"`. That covers 95% of tools.

---

## 3. Passing tools to Claude

You pass the tools as a list in the `tools=` parameter:

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=[
        {
            "name": "get_weather",
            "description": "Get the current weather in a given location.",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {"type": "string"}
                },
                "required": ["location"]
            }
        }
    ],
    messages=[
        {"role": "user", "content": "What's the weather in Paris?"}
    ]
)
```

You can pass one tool, ten tools, fifty tools. Claude reads them all and picks the right one (or none, if no tool fits).

---

## 4. The loop — five steps

Here's where most people get confused. **You** run the tools. Claude only tells you which tool to call and with what arguments.

```
Step 1: You send a message + tools.
Step 2: Claude responds with stop_reason="tool_use" and a tool_use block.
Step 3: You run the tool yourself, get a result.
Step 4: You send the result back as a tool_result content block.
Step 5: Claude continues (either calls another tool, or replies to the user).
```

Let's walk through each step.

### Step 1 — You send a message + tools

(Same as the example above.)

### Step 2 — Claude says "use this tool"

The response looks different from a normal text response:

```python
response.stop_reason
# "tool_use"

response.content
# [
#   TextBlock(type='text', text="I'll check the weather for you."),
#   ToolUseBlock(type='tool_use', id='toolu_abc123', name='get_weather', input={'location': 'Paris'})
# ]
```

Two key things:

1. **`stop_reason == "tool_use"`** — this is your signal that the loop is engaged.
2. **`content` has a `ToolUseBlock`** — this contains:
   - `id`: a unique ID for this tool call. You'll need this in step 4.
   - `name`: which tool Claude wants to call.
   - `input`: the arguments Claude is passing.

Note that `content` can also include a `TextBlock` (Claude often "narrates" before calling a tool). You may or may not want to show that text to the user.

### Step 3 — You actually run the tool

This is just Python. Claude doesn't run anything; you do.

```python
def get_weather(location):
    # In reality you'd call a weather API. For now:
    return f"It's 18°C and sunny in {location}."

# Find the tool_use block in the response
tool_use = next(block for block in response.content if block.type == "tool_use")

# Run the tool with the arguments Claude provided
result = get_weather(**tool_use.input)
# "It's 18°C and sunny in Paris."
```

The `**tool_use.input` unpacks the dict `{"location": "Paris"}` into keyword arguments, so it's equivalent to `get_weather(location="Paris")`.

### Step 4 — Send the result back

This is the step people skip. You don't just call the API again with the user's original message — you send the **whole conversation so far**, including Claude's tool_use turn and your tool_result turn:

```python
response2 = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=[...],  # same tools as before
    messages=[
        {"role": "user", "content": "What's the weather in Paris?"},
        {"role": "assistant", "content": response.content},  # Claude's tool_use turn
        {"role": "user", "content": [
            {
                "type": "tool_result",
                "tool_use_id": tool_use.id,      # match by ID to step 2's tool_use block
                "content": result                 # the string your tool returned
            }
        ]}
    ]
)
```

Three things to notice:

1. **The assistant turn is `response.content`** — the whole list of content blocks Claude returned in step 2. You're echoing it back as part of the conversation history.
2. **The new user turn has `"content"` as a list of blocks**, not a string. One block: `tool_result`.
3. **`tool_use_id` matches the `id` from step 2's `ToolUseBlock`.** This is how Claude knows which tool call this result is for. Critical when there are multiple tool calls in flight.

### Step 5 — Claude replies

Now Claude has the tool result and can respond:

```python
response2.stop_reason
# "end_turn"

response2.content[0].text
# "The weather in Paris is currently 18°C and sunny."
```

If Claude needed another tool, `stop_reason` would be `"tool_use"` again and you'd repeat steps 2–4. **This is why it's a loop:** you keep going until `stop_reason == "end_turn"`.

---

## 5. The loop in code — skeleton you'll see everywhere

```python
messages = [{"role": "user", "content": "What's the weather in Paris?"}]

while True:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        tools=TOOLS,
        messages=messages,
    )

    # Always append Claude's turn to the history
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason == "end_turn":
        # Done. Pull out the final text.
        final_text = next(b.text for b in response.content if b.type == "text")
        print(final_text)
        break

    if response.stop_reason == "tool_use":
        # Run each tool_use block and collect results
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                result = run_tool(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": str(result),
                })
        # Send all the results back as one user turn
        messages.append({"role": "user", "content": tool_results})
        continue

    # Any other stop_reason — bail.
    print(f"Unexpected stop_reason: {response.stop_reason}")
    break
```

Read that until it stops looking foreign. Every agent loop you'll ever build is a variation on this. The cert will absolutely test that you understand the alternation: user → assistant (tool_use) → user (tool_result) → assistant (text).

---

## 6. What goes wrong when you skip a step

The cert loves to test this. Common breakage:

| Skipped step | What happens |
|---|---|
| Don't append the assistant turn to `messages` | Next call fails — the tool_use block has no matching context. |
| Don't include `tool_use_id` in the tool_result | API error — Claude can't associate the result with the call. |
| Send the tool_result as a string instead of a content block | API error — tool_results must be structured. |
| Call Claude again with the original messages, dropping the tool_use turn | Claude re-asks for the tool. Infinite loop. |
| Use the wrong `tool_use_id` | Claude reasons over the wrong result. Subtle, expensive bug. |

The pattern to internalize: **conversation history is the state.** Every turn — yours, Claude's, tool results — has to be in the `messages` list. Nothing is implicit.

---

## 7. Handling tool errors

Tools fail. The network breaks, the database is down, the API returns garbage. You tell Claude about errors using the `is_error` flag on the tool_result:

```python
{
    "type": "tool_result",
    "tool_use_id": tool_use.id,
    "content": "Error: weather API returned 503. Try again later.",
    "is_error": True
}
```

Claude reads `is_error: True` and decides what to do — retry with different arguments, try a different tool, tell the user the request failed. Don't catch the error and pretend success; Claude can recover gracefully if you tell it the truth.

---

## 8. Parallel tool use — Claude can call several at once

Claude sometimes wants to call multiple tools in a single turn. Then `content` has multiple `ToolUseBlock`s:

```python
response.content
# [
#   ToolUseBlock(id='toolu_1', name='get_weather', input={'location': 'Paris'}),
#   ToolUseBlock(id='toolu_2', name='get_weather', input={'location': 'London'}),
# ]
```

You run all of them and send back all results in one user turn, each result keyed to its own `tool_use_id`. The skeleton in section 5 already handles this (the `for block in response.content` loop).

---

## Things easy to miss (consolidated)

1. **Claude doesn't run tools — you do.** Tool use is a conversation, not magic.
2. **`stop_reason == "tool_use"` is the signal** that the loop is engaged. Always check it.
3. **`tool_use_id` is how results map back to calls.** Without it, the API errors out.
4. **Append the assistant turn (with the tool_use block) to `messages` before the next call.** Skipping this is the #1 beginner mistake.
5. **Tool_result content goes on a user turn** (`"role": "user"`), as a **list of content blocks**, not a string.
6. **Loop until `stop_reason == "end_turn"`.** Multiple tool calls are normal.
7. **Report tool errors with `is_error: True`** — don't fake success.
8. **The description field on a tool is a mini-prompt.** Vague description, bad tool routing.
9. **Tool inputs come back as a Python dict** (already parsed from JSON). You don't `json.loads()` them.
10. **Multiple tool calls in one turn happen** — handle the `for block in content` case from day one.

---

## Quick self-check

Without looking back:

1. Sketch the five steps of the tool-use loop.
2. Whose code actually executes `get_weather()` — yours or Claude's?
3. What `stop_reason` value tells you Claude wants to use a tool?
4. How does a tool_result get associated with the right tool_use?
5. Why do you append Claude's tool_use turn to `messages` before sending the result?

(Answers: send msg+tools → Claude responds with tool_use → you run tool → send tool_result → Claude continues · yours · `"tool_use"` · via `tool_use_id` matching the original tool_use block's `id` · because the conversation history is the state, and Claude needs to see its own previous turn to make sense of the result)

---

## What to do next

If the loop still feels abstract, write a tiny tool yourself. `get_current_time` (returns a string from `datetime.now()`) is the canonical first tool. Send "What time is it?" to Claude with that tool defined and walk it through the whole loop. The first time you successfully complete the loop, this all clicks.

Then move to [[Python on-ramp - Day 5]] for production-shaped concerns and the capstone.
