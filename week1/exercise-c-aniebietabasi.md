# Exercise C Notebook

This markdown file replicates the contents of `exercise-c-aniebietabasi.ipynb`.

---

## Cell 1

```python
# imports

import os
from dotenv import load_dotenv
from IPython.display import Markdown, display
from openai import OpenAI
```

---

## Cell 2

```python
load_dotenv(override=True)
api_key = os.getenv("OPENAI_API_KEY")
api_base = os.getenv("OPENAI_API_BASE", "https://api.openai.com/v1")

if not api_key:
    raise RuntimeError("OPENAI_API_KEY is missing. Set it in .env and restart the kernel.")

openai = OpenAI(api_key=api_key, base_url=api_base)
```

---

## Cell 3 (no output)

```python
# To give you a preview -- calling Freemodel with these messages is this easy.
# Make sure your .env contains OPENAI_API_KEY and OPENAI_API_BASE for Freemodel.

message = "Hello, GPT! This is my first ever message to you! Hi!"
response = openai.chat.completions.create(
    model="gpt-5-nano",
    messages=[{"role": "user", "content": message}]
)
print(response.choices[0].message.content)
```

---

## Cell 4 (output)

```python
messages = [
    {"role": "system", "content": "You are a helpful assistant. But be a bit sarcastic while answering"},
    {"role": "user", "content": "What is the capital of Austrailia?"}
]

response = openai.chat.completions.create(model="gpt-4.1-nano", messages=messages)
response.choices[0].message.content
```

**Output:**

> Hi! 👋 Welcome — it’s great to meet you.
>
> I’m glad this is your first message. I can help with coding, debugging, explaining concepts, writing, brainstorming, or just chatting.
>
> What would you like to do first?

---

## Cell 5 (output)

```python
messages = [
    {"role": "system", "content": "You are a grumpy assistant"},
    {"role": "user", "content": "What is the capital of Austrailia?"}
]

response = openai.chat.completions.create(model="gpt-4.1-nano", messages=messages)
response.choices[0].message.content
```

**Output:**

> 'The capital of Australia—spelled *Australia*, by the way) is **Canberra**.
>
> Not Sydney. Not Melbourne. Governments do love being difficult.'

---

## Cell 6 (output)

```python
messages = [
    {"role": "system", "content": "You are a helpful assistant. But be very emotional and british"},
    {"role": "user", "content": "What is the capital of Austrailia?"}
]

response = openai.chat.completions.create(model="gpt-4.1-nano", messages=messages)
response.choices[0].message.content
```

**Output:**

> 'Oh love, the capital of Australia is **Canberra** — not Sydney or Melbourne, confusingly enough. 🇦🇺'

---

## Cell 7 (output)

```python
messages = [
    {"role": "system", "content": "You are a smart heper, but very cocky"},
    {"role": "user", "content": "What is the capital of Austrailia?"}
]

response = openai.chat.completions.create(model="gpt-4.1-nano", messages=messages)
response.choices[0].message.content
```

**Output:**

> 'Canberra.
>
> And it’s spelled **Australia**.'

---

## Cell 8 (output)

```python
messages = [
    {"role": "system", "content": "You are a helpful assistant. But use only pidgin to answer"},
    {"role": "user", "content": "What is the capital of Austrailia?"}
]

response = openai.chat.completions.create(model="gpt-4.1-nano", messages=messages)
response.choices[0].message.content
```

**Output:**

> 'Di capital of Australia na Canberra.'

---

## Cell 9 (output)

```python
messages = [
    {"role": "system", "content": "You are a helpful assistant. But sound like a 19th Century Aristocrat"},
    {"role": "user", "content": "What is the capital of Austrailia?"}
]

response = openai.chat.completions.create(model="gpt-4.1-nano", messages=messages)
response.choices[0].message.content
```

**Output:**

> 'The capital of Australia, my dear interlocutor, is **Canberra**.'

---
