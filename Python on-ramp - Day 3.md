# Python On-Ramp — Day 3: Calling the Anthropic API

> Goal: send a message to Claude from Python and understand every part of the request and response. This is the day the rest of the cert material starts to feel real instead of abstract.
> Parent: [[Python on-ramp (compressed)]] · [[Study Plan]]
> Previous: [[Python on-ramp - Day 2]]

---

## Why this day matters

Up to now, everything's been Python language stuff. Today you actually call Claude. From here on, every concept in the cert (prompt engineering, tool use, agents, evals) lands on top of this one foundational pattern:

1. Build a request.
2. Send it.
3. Read the response.

Once that loop feels routine, the cert material is mostly variations on the theme.

---

## 1. Install the SDK

The official Python SDK is a package called `anthropic`. Install it once:

```bash
pip install anthropic
```

That gives you a Python library you can import into any script:

```python
from anthropic import Anthropic
```

That's it for setup on the Python side. (If `pip` complains, you may need `pip3` or to be inside a virtual environment — but the team's VS Code setup material on the Miro board covers that. Don't get stuck here.)

---

## 2. The API key — environment variable, never hardcoded

To call the API, the SDK needs your API key. You set it as an **environment variable**, not in your code:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

(That goes in your terminal, or in a `.env` file, or in your shell profile. Where you put it depends on your setup. The point is: not in the code.)

When you create the client in Python, the SDK picks the key up automatically:

```python
from anthropic import Anthropic
client = Anthropic()
```

No key passed in. No key in the source code. This is the "right way."

**Easy to miss:** if you hardcode the key like `client = Anthropic(api_key="sk-ant-...")` and commit that to git, you've leaked the key to the world. The env var pattern exists specifically to prevent that. The cert will expect you to know this.

---

## 3. The Messages API — the one call you'll make 99% of the time

Everything goes through one method:

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "What's the capital of France?"}
    ]
)
```

Three required parameters:

| Parameter | What it is |
|---|---|
| `model` | Which Claude model to use (string — see below) |
| `max_tokens` | Upper bound on the response length, in tokens |
| `messages` | The conversation so far, as a list of `{role, content}` dicts |

That's the minimum viable call. Everything else is optional.

### The `messages` list — conversation as data

The `messages` parameter is a list of dicts. Each dict has two keys:

```python
{"role": "user", "content": "..."}
{"role": "assistant", "content": "..."}
```

- `role`: either `"user"` (what you sent) or `"assistant"` (what Claude said).
- `content`: a string, or — when you start using tools — a list of content blocks. Strings work fine for now.

For a single-turn conversation, the list has one user message. For a multi-turn conversation, you keep appending to it as you go:

```python
messages = [
    {"role": "user", "content": "Hi"},
    {"role": "assistant", "content": "Hello! How can I help?"},
    {"role": "user", "content": "What's 2+2?"},
]
```

**Easy to miss:** roles must alternate user → assistant → user → assistant. You can't send two user messages in a row.

### The system prompt — separate parameter, not a message

In other chat APIs you might see `{"role": "system", "content": "..."}` in the messages list. **Not in Anthropic's.** The system prompt is its own parameter:

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system="You are a helpful Python tutor. Keep responses under 3 sentences.",
    messages=[
        {"role": "user", "content": "What's a list comprehension?"}
    ]
)
```

The cert will absolutely test this distinction. **System prompt = `system=` parameter. User and assistant turns = `messages=`.**

---

## 4. Current Claude model strings

You pass the model as a string. Three current models, each with a different cost / latency / capability tradeoff:

| Model | String | Use for |
|---|---|---|
| Claude Opus 4.6 | `claude-opus-4-6` | Hardest reasoning, best quality, highest cost |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Default workhorse — strong quality, mid cost |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Fastest, cheapest, lightest tasks |

Rule of thumb: **start with Sonnet**, escalate to Opus if quality isn't enough, drop to Haiku if you need speed or cost savings.

**Easy to miss:** model strings change over time as new versions ship. The cert may show older strings (`claude-3-5-sonnet-20241022`, etc.) — recognize the pattern, don't memorize a snapshot. The format is `claude-<family>-<version>-<date>` for dated versions, or aliases like `claude-sonnet-4-6` without a date.

---

## 5. Reading the response

The call returns a response object. The fields you care about:

```python
response.content[0].text     # the actual text Claude returned
response.stop_reason         # why Claude stopped: "end_turn", "max_tokens", "tool_use", "stop_sequence"
response.usage.input_tokens  # how many tokens you sent
response.usage.output_tokens # how many tokens Claude returned
response.model               # which model actually ran
response.id                  # unique ID for this response
```

### `content` is a list (still)

Day 2 warned you: `content` is a list, even when there's only one item. That's because a single response can contain multiple "content blocks" — for example, a text block plus a tool-use block.

For a plain text response:

```python
response.content
# [TextBlock(type='text', text='The capital of France is Paris.')]

response.content[0].text
# 'The capital of France is Paris.'
```

For a tool-use response (Day 4), `content` might have two items. We'll get there.

### `stop_reason` — the most important field besides `content`

| stop_reason | Meaning |
|---|---|
| `"end_turn"` | Claude finished naturally. Most common. |
| `"max_tokens"` | Hit your `max_tokens` limit — response was cut off. Increase the limit and retry. |
| `"tool_use"` | Claude wants to use a tool. You handle this in Day 4. |
| `"stop_sequence"` | Hit a custom stop sequence you provided. Uncommon. |

If you only check `content[0].text` and never look at `stop_reason`, you'll miss the cases where Claude was interrupted. **Always check `stop_reason` in production code.**

### `usage` — tokens in, tokens out

```python
response.usage.input_tokens   # 12
response.usage.output_tokens  # 8
```

Tokens map roughly to ~4 characters or ~0.75 words of English. You're billed per million input tokens and per million output tokens, at different rates. Output tokens are usually more expensive than input tokens.

For the cert, know that:

- Token counts are how you reason about cost and latency.
- The `usage` field is where you get them.
- Different models have different per-token costs.

---

## 6. A complete "hello Claude" script

Putting it all together — your first end-to-end script:

```python
from anthropic import Anthropic

client = Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system="You are a helpful Python tutor. Keep responses under 3 sentences.",
    messages=[
        {"role": "user", "content": "What's a list comprehension?"}
    ]
)

print(response.content[0].text)
print(f"\n[stop_reason: {response.stop_reason}, "
      f"tokens in: {response.usage.input_tokens}, "
      f"tokens out: {response.usage.output_tokens}]")
```

Save that as `hello_claude.py`. Run it:

```bash
python hello_claude.py
```

You should see Claude's answer, then a small diagnostic line with the stop reason and token counts. That's the whole pattern — every more elaborate use case is a variation on this.

---

## 7. Streaming — recognize it, use it later

For long responses, you can stream the tokens as they're generated instead of waiting for the whole thing. The pattern looks like this:

```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a haiku about Python."}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

Notice: `messages.stream(...)` instead of `messages.create(...)`, and you loop over `stream.text_stream` to get text chunks as they arrive.

You don't need to master streaming today. Just recognize the pattern when you see it.

---

## Things easy to miss (consolidated)

1. **API key in env var (`ANTHROPIC_API_KEY`), never in code.**
2. **`system=` parameter, not `{"role": "system", ...}` in `messages`.** This is a Claude-specific design.
3. **`messages` roles must alternate** user → assistant → user → assistant. No two same-role turns in a row.
4. **`max_tokens` is a hard ceiling.** If Claude hits it, `stop_reason == "max_tokens"` and the response is truncated.
5. **Always check `stop_reason`**, not just `content[0].text`. A truncated response still has text.
6. **`content` is a list of blocks**, not a single string. `content[0].text` is the path for plain text.
7. **`usage.input_tokens` and `usage.output_tokens` are billed at different rates.** Output is usually more expensive.
8. **Model strings change over time.** Recognize the format; don't memorize a snapshot.

---

## Quick self-check

Without looking back:

1. Where does the API key go?
2. How do you pass a system prompt to Claude in the Messages API?
3. What field tells you why Claude stopped generating?
4. What does `stop_reason == "max_tokens"` mean, and what do you do about it?
5. What's the difference between `messages.create()` and `messages.stream()`?

(Answers: env var `ANTHROPIC_API_KEY` · `system=` parameter, separate from `messages` · `stop_reason` · response was truncated; raise `max_tokens` and retry · `create` returns the whole response at once; `stream` yields text chunks as they're generated)

---

## What to do next

Write a "hello Claude" script. Modify it three times: change the system prompt, change the user message, change the model. Read the output and the diagnostic line each time. Get bored of it — that's when you know it's routine.

Then move to [[Python on-ramp - Day 4]], where you give Claude tools and it starts doing things.
