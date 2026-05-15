# Python On-Ramp — Day 5: Production Flavor + Capstone

> Goal: cover the production-shaped concerns the cert expects you to recognize (error handling, streaming, token counting, finding the docs), then tie everything together with a small project — the **Cert Quizzer** — that doubles as a study tool.
> Parent: [[Python on-ramp (compressed)]] · [[Study Plan]]
> Previous: [[Python on-ramp - Day 4]]

---

## Why this day matters

Days 1–4 got you to the level of "you can build something." Day 5 is the gap between "it works on my machine once" and "it works in production." The cert is heavily oriented around production thinking — you don't have to be a senior backend engineer, but you do have to know what can go wrong and how Claude is built to recover from it.

The capstone exercises every concept from the on-ramp in one project. By the end of today, you'll have a working tool you can use for the rest of your cert prep.

---

## 1. Error handling — what fails, and how

API calls fail. The cert expects you to know the failure modes and the right Python pattern for handling them.

### The pattern: `try / except` around the call

```python
from anthropic import Anthropic, APIError, APIConnectionError, RateLimitError, AuthenticationError

client = Anthropic()

try:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hi"}]
    )
    print(response.content[0].text)
except AuthenticationError:
    print("API key is missing or invalid.")
except RateLimitError:
    print("Rate limit hit — back off and retry.")
except APIConnectionError:
    print("Network problem reaching the API.")
except APIError as e:
    print(f"Some other API error: {e}")
```

`try:` runs the risky code. `except SomeError:` catches a specific error type. You can have multiple `except` blocks for different errors. The most specific ones go first.

### The errors you should know by name

| Error class | When it fires | What to do |
|---|---|---|
| `AuthenticationError` | API key missing, invalid, or expired | Fix the key. Don't retry. |
| `RateLimitError` | Too many requests, or too many tokens per minute | Wait and retry (exponential backoff). |
| `APIConnectionError` | Network problem reaching Anthropic | Retry with backoff. |
| `BadRequestError` | Your request was malformed | Fix the request. Don't retry. |
| `APIStatusError` | A 4xx/5xx status code not covered above | Read `e.status_code` and decide. |
| `APIError` | Catch-all parent class | Use as the final fallback. |

**Easy to miss:** `RateLimitError` and `APIConnectionError` are the two you actually retry on. Authentication and BadRequest failures will keep failing — retrying just burns time.

### Exponential backoff — the standard retry pattern

```python
import time

for attempt in range(5):
    try:
        response = client.messages.create(...)
        break
    except (RateLimitError, APIConnectionError):
        wait = 2 ** attempt  # 1, 2, 4, 8, 16 seconds
        time.sleep(wait)
else:
    raise RuntimeError("Failed after 5 attempts.")
```

Double the wait each retry. The Anthropic SDK has built-in retries for transient errors, so you may not need this in simple scripts — but recognize the pattern when you see it.

---

## 2. Streaming responses

You met streaming briefly on Day 3. Here's the full picture.

### Why stream?

For short responses (a few sentences), there's no real benefit. For long responses (a 500-word answer), streaming lets you display tokens to the user as they arrive — the perceived latency goes from "wait 8 seconds" to "starts answering immediately."

### The pattern

```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Explain RAG in detail."}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    print()  # newline at the end

# After the stream is consumed, you can access the final message
final = stream.get_final_message()
print(final.usage)
```

A few notes:

- **`with ... as stream:`** is a Python context manager — it makes sure the connection cleans up properly. Don't worry about how it works under the hood.
- **`for text in stream.text_stream`** yields text chunks as they arrive.
- **`print(..., end="", flush=True)`** prints without adding a newline and forces the output to flush immediately. Without `flush=True`, terminal output can buffer and appear all at once.
- **`stream.get_final_message()`** gives you the same response object you'd get from `messages.create()`, accessible after the stream is done. Useful for token counts.

**Easy to miss:** streaming doesn't change the cost or the final response. It only changes when tokens arrive. Same total tokens, same total bill.

---

## 3. Token counting and cost intuition

You saw `response.usage` on Day 3. Here it is in more depth.

```python
response.usage.input_tokens   # tokens you sent
response.usage.output_tokens  # tokens Claude returned
```

### Rough conversions

- 1 token ≈ 4 characters ≈ ¾ of a word in English
- 1,000 tokens ≈ 750 words ≈ 1.5 pages of text
- 1 million tokens ≈ a thick novel

### Why it matters

Cost and latency both scale with tokens. Output tokens are typically 4–5x the price of input tokens, model-for-model. So:

- Long system prompts (input) are cheap-ish but add up over many calls.
- Asking Claude to write a 2,000-word essay (output) is much more expensive than asking for a 100-word summary.
- `max_tokens` caps the output but not the input. Be aware of context length limits separately.

### Counting tokens before you send

You can ask the SDK to count tokens for a request without actually sending it:

```python
count = client.messages.count_tokens(
    model="claude-sonnet-4-6",
    messages=[{"role": "user", "content": "Hi"}]
)
print(count.input_tokens)
```

Useful for cost estimation before a big batch job, or for staying under context length limits.

---

## 4. Finding things in the docs

You're not going to remember every parameter, error class, and edge case. You don't need to. You need to know **where to look**.

- **Anthropic API docs:** https://docs.claude.com — the canonical reference. Search there first.
- **Python SDK source:** `pip show anthropic` tells you where it's installed. The source has type hints and docstrings — sometimes faster than the website.
- **In Python:** `help(client.messages.create)` prints the docstring with all parameters.

For the cert, you'll be tested on patterns and concepts, not exact parameter names. But knowing the docs exist and how to navigate them is part of being a competent practitioner.

---

## 5. Capstone — Cert Quizzer

Now you tie it all together. Build a small CLI that helps you study for the cert.

### What it does

1. Asks you to name a topic from the Architect cert material (e.g., "tool use", "RAG", "prompt caching").
2. Calls Claude to generate a single multiple-choice question on that topic, with an answer key and explanation, returned as structured JSON.
3. Shows you the question, takes your answer.
4. Compares your answer against the answer key and shows Claude's explanation.
5. Loops: another question on the same topic, switch topics, or quit.

### What it exercises

- Day 1: Python literacy — running a small script, reading user input.
- Day 2: JSON — parsing Claude's structured output.
- Day 3: API call — `messages.create` with a system prompt.
- Day 5: Error handling — wrapping the API call.
- Bonus (Day 4): Tool use — give Claude a `lookup_topic_outline` tool so it can fetch a topic outline before generating the question.

### Skeleton — start here, not from scratch

```python
import json
from anthropic import Anthropic, APIError

client = Anthropic()

SYSTEM = """You are a Claude Certified Architect exam tutor.
When asked to generate a question, respond ONLY with valid JSON in this exact shape:
{
  "question": "the question text",
  "options": {"A": "...", "B": "...", "C": "...", "D": "..."},
  "answer": "A",
  "explanation": "why that's the right answer and why the others aren't"
}
Do not include any text outside the JSON."""


def generate_question(topic):
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system=SYSTEM,
        messages=[
            {"role": "user", "content": f"Generate one multiple-choice question on: {topic}"}
        ]
    )
    raw = response.content[0].text
    return json.loads(raw)


def ask_question(q):
    print(f"\n{q['question']}\n")
    for letter, text in q["options"].items():
        print(f"  {letter}) {text}")
    answer = input("\nYour answer (A/B/C/D): ").strip().upper()
    correct = q["answer"]
    if answer == correct:
        print("\nCorrect.")
    else:
        print(f"\nIncorrect. The correct answer is {correct}.")
    print(f"\nExplanation: {q['explanation']}\n")


def main():
    print("Cert Quizzer — type 'quit' to exit.")
    while True:
        topic = input("\nTopic: ").strip()
        if topic.lower() in ("quit", "exit", "q"):
            break
        try:
            q = generate_question(topic)
            ask_question(q)
        except json.JSONDecodeError:
            print("Claude returned malformed JSON. Try again.")
        except APIError as e:
            print(f"API error: {e}")


if __name__ == "__main__":
    main()
```

Save as `cert_quizzer.py`. Run with `python cert_quizzer.py`.

### Extensions to try (in order)

1. **Pretty-print** — color the correct/incorrect feedback. (`pip install rich` if you want colors.)
2. **Topic memory** — keep a list of topics you've quizzed on and surface the ones you've gotten wrong most often.
3. **Tool use** — add a tool `lookup_topic_outline(topic)` that returns a bullet-point outline (fake one in code for now). Force Claude to call it before generating the question, so questions are grounded in a consistent outline.
4. **Streaming** — switch to `messages.stream()` for the explanation so it feels more responsive.
5. **Difficulty levels** — accept "easy / medium / hard" and adjust the system prompt accordingly.

You don't have to do the extensions. The base script is enough to declare Day 5 done.

### Tell when you're done

The capstone runs without errors. You've used it on 3+ different cert topics. You understand every line of the code — not just what it does, but why it's structured that way. If any line is mysterious, that's a signal to back up and re-read the relevant day's primer.

---

## 6. What we deliberately skipped (and why it's OK)

Repeated from the on-ramp doc, for closure:

- **Classes / OOP** — SDK is mostly function calls and dicts. `client = Anthropic()` is enough class literacy.
- **Async / await** — useful in production but not load-bearing for the cert. The sync SDK works fine.
- **Type hints in depth** — read them, don't write them.
- **Decorators, comprehensions, generators** — recognize them if you see them.
- **Packaging, virtualenvs, pip beyond install** — the team's Miro VS Code material covers this if you hit friction.
- **Testing frameworks** — out of scope for the cert.

If any of those become relevant later, we come back to them. None are blocking your move to Week 2.

---

## Things easy to miss (consolidated)

1. **`AuthenticationError` and `BadRequestError` shouldn't be retried.** They'll keep failing.
2. **`RateLimitError` and `APIConnectionError` are the retry-with-backoff cases.**
3. **Streaming changes when tokens arrive, not how many.** Same cost, same total response.
4. **Output tokens are more expensive than input tokens.** Asking for long responses costs more than asking long questions.
5. **`max_tokens` caps output only.** Input is capped by the model's context window separately.
6. **JSON parsing can fail.** When asking Claude for structured output, wrap `json.loads()` in `try/except json.JSONDecodeError`.
7. **The cert tests patterns, not parameter names.** Don't memorize the SDK surface — internalize the loops and the failure modes.

---

## Quick self-check

Without looking back:

1. Name two errors you should retry on and two you shouldn't.
2. What does `flush=True` do in `print(...)` when streaming?
3. Roughly how many tokens is 750 words of English?
4. Why might `json.loads(response.content[0].text)` fail even when Claude "follows instructions"?
5. What's the difference between `max_tokens` and the model's context window?

(Answers: retry on `RateLimitError`, `APIConnectionError`; don't retry on `AuthenticationError`, `BadRequestError` · forces stdout to flush immediately instead of buffering · about 1,000 · models occasionally include preamble like "Here's the JSON:" before the JSON, breaking the parser; constrain the system prompt and handle JSONDecodeError · `max_tokens` caps response output; context window is the total input+output budget per call, model-specific)

---

## What to do next

You're done with the Python on-ramp. By now you should be able to:

- Read Python without flinching (Day 1)
- Walk a JSON response and pull out what you need (Day 2)
- Call the Anthropic API end to end and read every part of the response (Day 3)
- Run a tool-use loop from scratch (Day 4)
- Handle errors, recognize streaming, reason about cost, and ship a small project (Day 5)

That's enough Python for the Architect cert. Don't keep grinding Python — move to [[Week 2 - Prompt engineering]] and start applying the API to prompt techniques. Concepts will land harder when you can experiment with them directly.

If specific Python questions come up later, ask them in context. The on-ramp doesn't have to be exhaustive; it has to be enough.
